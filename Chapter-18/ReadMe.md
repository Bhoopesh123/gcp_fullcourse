# Monitor GKE logs with Grafana and Loki

The OpenTelemetry (OTel) Collector gathers logs from Google Kubernetes Engine (GKE). Loki stores log chunks and their index in Google Cloud Storage (GCS). In Grafana Explore, you can search those logs with LogQL.

## How logs flow

```mermaid
flowchart LR
  subgraph GKE
    Pods["Container stdout and stderr"] --> Files["Pod logs on each node"]
    Files -->|filelog| Collector["OTel Collector DaemonSet"]
    Apps["Instrumented apps"] -->|OTLP HTTP on 4318| Collector
    Collector -->|POST /otlp/v1/logs| Gateway["Loki gateway"]
    Gateway --> Distributor --> Ingesters
    Grafana["Grafana Explore"] -->|LogQL| Gateway
    Gateway --> Frontend["Query frontend"] --> Queriers
    Queriers -->|Read recent logs| Ingesters
  end
  subgraph GCS
    Storage["Chunks and TSDB index"]
  end
  Ingesters -->|Flush| Storage
  Queriers -->|Read stored logs| Storage
```

The [Collector configuration](helm-values/otel-collector.yaml) provides two ingestion paths.

| Pipeline | Source | Behavior |
| --- | --- | --- |
| `logs` | Container logs under `/var/log/pods` | Reads new lines, skips the Collector’s own logs and adds the node name. |
| `logs/apps` | Application logs sent to `http://otel-collector.observability.svc.cluster.local:4318/v1/logs` | Receives OTLP over HTTP and batches records for Loki. |

Sending the same event through both paths can produce duplicate results.

## Prerequisites

- A GKE cluster with Workload Identity Federation for GKE enabled and read-only access to node pod logs for the Collector.
- Authenticated `gcloud`, `kubectl` and Helm clients with permission to manage buckets, bucket IAM and cluster resources.
- Grafana with access to the cluster’s internal services.

Run the commands from the repository root in one Bash session. Replace the example context, project, region and bucket prefix. Bucket names must be globally unique. Keep the `observability` namespace unless you also update the service addresses and log exclusion in the Collector values.

## 1. Select the cluster and create storage

```bash
CTX=gke_scalkit_us-central1_gke-observability
PROJECT=scalkit
REGION=us-central1
NS=observability
BUCKET_PREFIX=logsdg
LOKI_CHUNKS="${BUCKET_PREFIX}-loki-chunks"
LOKI_RULER="${BUCKET_PREFIX}-loki-ruler"

kubectl --context "$CTX" get nodes
```

Skip this loop for buckets you already created.

```bash
for bucket in "$LOKI_CHUNKS" "$LOKI_RULER"; do
  gcloud storage buckets create "gs://${bucket}" \
    --project "$PROJECT" \
    --location "$REGION" \
    --default-storage-class STANDARD \
    --uniform-bucket-level-access
done
```

## 2. Grant Loki access to both buckets

The `loki` Kubernetes service account uses the chunks bucket for logs and the index. The ruler bucket is reserved for Loki rules.

```bash
PROJECT_NUMBER="$(gcloud projects describe "$PROJECT" \
  --format='value(projectNumber)')"

LOKI_PRINCIPAL="principal://iam.googleapis.com/projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/${PROJECT}.svc.id.goog/subject/ns/${NS}/sa/loki"

for bucket in "$LOKI_CHUNKS" "$LOKI_RULER"; do
  gcloud storage buckets add-iam-policy-binding "gs://${bucket}" \
    --member "$LOKI_PRINCIPAL" \
    --role roles/storage.objectUser
done
```

## 3. Deploy distributed Loki

The [Loki values](helm-values/loki.yaml) configure three ingesters, a replication factor of three and a single-tenant ClusterIP gateway. Keep the gateway private. Helm overrides below supply the actual bucket names because Helm does not expand shell variables inside values files.

```bash
helm repo add grafana-community https://grafana-community.github.io/helm-charts
helm repo update grafana-community

LOKI_CHART_VERSION=21.6.4

helm upgrade --install loki grafana-community/loki \
  --kube-context "$CTX" \
  --namespace "$NS" --create-namespace \
  --version "$LOKI_CHART_VERSION" \
  -f helm-values/loki.yaml \
  --set-string "loki.storage.bucketNames.chunks=$LOKI_CHUNKS" \
  --set-string "loki.storage.bucketNames.ruler=$LOKI_RULER" \
  --wait --timeout 15m

kubectl --context "$CTX" -n "$NS" get pods,svc,pvc \
  -l app.kubernetes.io/instance=loki
```

## 4. Deploy the OpenTelemetry Collector

This example selects the latest stable chart in the refreshed repository. For repeatable deployments, pin the version you tested. The shared values also configure metrics and traces for Mimir and Tempo.

```bash
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo update open-telemetry
OTEL_COLLECTOR_VERSION=$(helm search repo open-telemetry/opentelemetry-collector | awk 'NR == 2 {print $2}')

helm upgrade --install otel-collector open-telemetry/opentelemetry-collector \
  --kube-context "$CTX" --namespace "$NS" \
  --version "$OTEL_COLLECTOR_VERSION" \
  -f helm-values/otel-collector.yaml \
  --wait --timeout 5m

kubectl --context "$CTX" -n "$NS" rollout status daemonset/otel-collector
```

## 5. Connect Grafana and verify ingestion

1. In Grafana, open **Connections → Data sources → Add data source** and select **Loki**.
2. Enter `http://loki-gateway.observability.svc.cluster.local` and select **Save & test**. The Collector uses the separate `/otlp` ingestion path.
3. Generate a fresh log line after the Collector is ready.

```bash
kubectl --context "$CTX" -n "$NS" run loki-smoke --image=busybox:1.36 \
  --restart=Never -- sh -c 'sleep 15 && echo gke-loki-smoke && sleep 30'
```

4. In **Explore**, select Loki and the last 15 minutes. After the pod prints its message, run this LogQL query.

```logql
{k8s_namespace_name="observability"} |= "gke-loki-smoke"
```

5. Confirm the message appears, then remove the test pod.

```bash
kubectl --context "$CTX" -n "$NS" delete pod loki-smoke
```

After ingesters flush chunks, verify that objects appear in GCS. Recent logs can be searchable before the first flush.

```bash
gcloud storage ls --recursive "gs://${LOKI_CHUNKS}" | head
```

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Grafana cannot connect | Verify the gateway service is running and Grafana can resolve its cluster DNS name. |
| The test message is missing | Check the pod output before cleanup. Verify the Collector is running on the same node and inspect its logs for export errors. Use Grafana’s label browser to confirm the namespace label. |
| Loki reports GCS access denied | Compare the project number, namespace and service account in the IAM principal with the deployed workload. Check both bucket bindings. |
