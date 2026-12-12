# Monitor GKE infrastructure with Grafana, Mimir and OpenTelemetry

Use this guide to answer two questions about a Google Kubernetes Engine (GKE) cluster. How much CPU and memory are nodes using? Are the workloads scheduled on them healthy?

The OpenTelemetry (OTel) Collector gathers both kinds of metrics. Grafana Mimir stores them for 30 days and Grafana displays them in the [GKE metrics dashboard](dashboards/gke-mimir-metrics-overview.json). No standalone Prometheus server is required.

## Architecture

```mermaid
flowchart LR
  subgraph GKE["GKE cluster"]
    K[Kubelet on each node] -->|Resource usage| N[OTel Collector DaemonSet]
    A[Kubernetes API] -->|Object state| S[kube-state-metrics]
    S -->|Scrape every 30s| C[OTel Collector Deployment]
    N -->|OTLP over HTTP| M[Mimir gateway and backend]
    C -->|OTLP over HTTP| M
    G[Grafana] -->|PromQL| M
  end
  M <-->|Workload Identity| B[(Google Cloud Storage)]
```

| Source | Collector configuration | Grafana job label |
| --- | --- | --- |
| Kubelet statistics on each eligible node | [DaemonSet](helm-values/otel-nodes.yaml) | `gke-kubelet` with the node name in `instance` |
| Pod phases, replicas, resource requests and volume claims | [Single replica](helm-values/otel-cluster.yaml) | `kube-state-metrics` |

One replica scrapes cluster state so each node does not send a duplicate copy. These metrics-only releases are for a fresh installation. The [combined Collector configuration](helm-values/otel-collector.yaml) also handles application telemetry, Loki and Tempo. Running both setups together can duplicate metrics.

## Before you start

- Use Bash from the repository root with authenticated `gcloud`, `kubectl` and Helm 4. Keep the same shell open throughout.
- Use a GKE cluster with Workload Identity Federation enabled, nodes that support the GKE metadata server, a default StorageClass and capacity for distributed Mimir.
- You need permission to install cluster roles, create buckets and grant bucket IAM roles. GKE compute, disks and Cloud Storage incur charges.
- The [Mimir values](helm-values/mimir.yaml) disable multitenancy. Keep the gateway private and restrict access to trusted workloads.

## 1. Connect to GKE

Replace the first three values. Use the cluster zone for `LOCATION` on a zonal cluster. Choose a globally unique bucket prefix and keep the namespace as shown because the Collector values use it in service DNS names.

```bash
PROJECT="your-project-id"
CLUSTER="your-cluster"
LOCATION="us-central1"
REGION="us-central1"
NS=observability
BUCKET_PREFIX="${PROJECT}-${CLUSTER}"

gcloud container clusters get-credentials "$CLUSTER" --location "$LOCATION" --project "$PROJECT"
CTX=$(kubectl config current-context)
echo "$CTX"
```

Confirm the context points to the intended cluster before creating resources.

```bash
kubectl --context "$CTX" --request-timeout=10s get --raw=/version

kubectl --context "$CTX" create namespace "$NS" --dry-run=client -o yaml |
  kubectl --context "$CTX" apply -f -

kubectl --context "$CTX" -n "$NS" create serviceaccount mimir --dry-run=client -o yaml |
  kubectl --context "$CTX" apply -f -
```

## 2. Configure Google Cloud Storage

Mimir uses separate buckets for metric blocks, recording and alerting rules, and Alertmanager state. Skip creation for buckets you already own.

```bash
for suffix in blocks ruler alertmanager; do
  gcloud storage buckets create "gs://${BUCKET_PREFIX}-mimir-${suffix}" \
    --project "$PROJECT" \
    --location "$REGION" \
    --uniform-bucket-level-access \
    --public-access-prevention
done
```

Grant the Kubernetes service account access to objects in these three buckets.

```bash
PROJECT_NUMBER=$(gcloud projects describe "$PROJECT" --format='value(projectNumber)')
MIMIR_PRINCIPAL="principal://iam.googleapis.com/projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/${PROJECT}.svc.id.goog/subject/ns/${NS}/sa/mimir"

for suffix in blocks ruler alertmanager; do
  gcloud storage buckets add-iam-policy-binding "gs://${BUCKET_PREFIX}-mimir-${suffix}" \
    --member="$MIMIR_PRINCIPAL" \
    --role=roles/storage.objectUser
done
```

## 3. Install Mimir

Download the chart once so the preview and installation use the same classic architecture preset. The commands select chart versions from the refreshed Helm repositories. Record the versions with `helm list -n "$NS"` before repeating this setup elsewhere.

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update grafana

MIMIR_VERSION=$(helm search repo grafana/mimir-distributed |
  awk '$1 == "grafana/mimir-distributed" {print $2; exit}')
CHART_DIR=$(mktemp -d)

helm pull grafana/mimir-distributed \
  --version "${MIMIR_VERSION:?Mimir chart version unavailable}" \
  --untar --untardir "$CHART_DIR"

install_mimir() {
  helm upgrade --install mimir "$CHART_DIR/mimir-distributed" \
    --kube-context "$CTX" --namespace "$NS" \
    -f "$CHART_DIR/mimir-distributed/classic-architecture.yaml" \
    -f helm-values/mimir.yaml \
    --set-string "mimir.structuredConfig.blocks_storage.gcs.bucket_name=${BUCKET_PREFIX}-mimir-blocks" \
    --set-string "mimir.structuredConfig.ruler_storage.gcs.bucket_name=${BUCKET_PREFIX}-mimir-ruler" \
    --set-string "mimir.structuredConfig.alertmanager_storage.gcs.bucket_name=${BUCKET_PREFIX}-mimir-alertmanager" \
    "$@"
}

install_mimir --dry-run=server --hide-secret &&
  install_mimir --wait --timeout 20m

helm status mimir --kube-context "$CTX" --namespace "$NS"
kubectl --context "$CTX" -n "$NS" get pods,svc,pvc \
  -l app.kubernetes.io/instance=mimir
kubectl -n "$NS" get svc mimir-gateway
```

Check that pods are ready, claims are bound and the gateway exposes port 80. If the service name or port differs, adjust both Collector exporters and the Grafana URL below.

## 4. Collect node and workload metrics

Install kube-state-metrics first. Its service name must match the scrape target in the cluster Collector.

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo update open-telemetry
helm repo update prometheus-community
helm upgrade --install kube-state-metrics prometheus-community/kube-state-metrics \
  -n "$NS" --set fullnameOverride=kube-state-metrics --wait --timeout 10m

OTEL_COLLECTOR_VERSION=$(helm search repo open-telemetry/opentelemetry-collector |
  awk '$1 == "open-telemetry/opentelemetry-collector" {print $2; exit}')
for release in otel-nodes otel-cluster; do
  helm upgrade --install "$release" open-telemetry/opentelemetry-collector \
    -n "$NS" --version "${OTEL_COLLECTOR_VERSION:?Missing Collector chart}" \
    -f "helm-values/$release.yaml" --wait --timeout 10m || break
done

kubectl -n "$NS" get daemonset/otel-nodes deployment/otel-cluster deployment/kube-state-metrics
```

The DaemonSet ready count should match its desired count. Both Deployments should have one available replica.

## 5. Connect Grafana to Mimir

```bash
helm repo add grafana-community https://grafana-community.github.io/helm-charts
helm repo update grafana-community

helm upgrade --install grafana grafana-community/grafana \
  --kube-context "$CTX" \
  --namespace observability \
  --create-namespace \
  --version 14.7.0 \
  --wait --timeout 20m

kubectl -n "$NS" get secret grafana -o jsonpath='{.data.admin-password}' | base64 --decode
echo
kubectl -n "$NS" port-forward svc/grafana 3000:80
```

Keep the port-forward running. Open [Grafana](http://localhost:3000) and sign in as `admin` with the printed password.

1. Under **Connections → Data sources**, add a **Prometheus** data source named **Mimir**.
2. Enter `http://mimir-gateway.observability.svc.cluster.local/prometheus` and select **Save & test**. Grafana resolves this internal address from inside GKE.
3. In **Explore**, select **Mimir** and run the query below after a few scrape intervals.

```promql
count by (job) ({job=~"gke-kubelet|kube-state-metrics"})
```

Expect two results. Each value counts active time series. To count reporting nodes, run

```promql
count(count by (instance) ({job="gke-kubelet", instance!=""}))
```

4. Under **Dashboards → New → Import**, upload [gke-mimir-metrics-overview.json](dashboards/gke-mimir-metrics-overview.json), map the Prometheus input to **Mimir** and select **Import**. Start with the last 15 minutes and all namespaces.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No node metrics | Run `kubectl -n observability logs daemonset/otel-nodes --tail=80` and check kubelet access and permissions. |
| No workload metrics | Check `kubectl -n observability get endpointslices -l kubernetes.io/service-name=kube-state-metrics` for a backend on port 8080. |
| Both jobs missing | Check Collector logs for export failures. The OTLP HTTP exporter uses the gateway base path `/otlp`. Grafana queries `/prometheus`. |
| Mimir reports storage permission errors | Verify the project number, namespace, service account and bucket bindings from step 2. Newly ingested samples can appear in Grafana before Mimir uploads its first block. |

For the wider logging and tracing setup, see the [GKE deployment plan](GKE-LGTM-PLAN.md).

## Update an existing combined Collector installation

Use this section if you already run the `otel-collector` Helm release with [otel-collector.yaml](helm-values/otel-collector.yaml). Skip it if you installed `otel-nodes` and `otel-cluster` in step 4. The combined configuration also exports logs to Loki and traces to Tempo, and each DaemonSet pod scrapes the same kube-state-metrics endpoint.

Install or upgrade kube-state-metrics from the OCI registry and verify its Deployment and Service.

```bash
helm upgrade --install kube-state-metrics \
  oci://ghcr.io/prometheus-community/charts/kube-state-metrics \
  --namespace observability \
  --wait --timeout 5m

kubectl -n observability get deployment,svc kube-state-metrics
```

With the OpenTelemetry Helm repository and `OTEL_COLLECTOR_VERSION` set as in step 4, upgrade the existing Collector.

```bash
helm upgrade otel-collector open-telemetry/opentelemetry-collector \
  --namespace observability \
  --version "$OTEL_COLLECTOR_VERSION" \
  -f helm-values/otel-collector.yaml \
  --wait --timeout 5m
```

## Additional Grafana dashboards

In Grafana, go to **Dashboards → New → Import**, enter one ID at a time and select **Load**. Choose **Mimir** when prompted for a Prometheus data source, then select **Import**.

- [Dashboard 25091](https://grafana.com/grafana/dashboards/25091/)
- [Dashboard 21742](https://grafana.com/grafana/dashboards/21742/)
- [Dashboard 22523](https://grafana.com/grafana/dashboards/22523/)

If a panel is empty, compare its PromQL metric names and labels with the series available in **Explore**. Community dashboards may expect additional metrics or different job labels.
