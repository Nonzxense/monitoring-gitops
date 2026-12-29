# Kubernetes log collection

The `alloy` Argo CD Application manages the Alloy DaemonSet (Helm release `alloy-gitops`), Stakater Reloader, the OpenTelemetry Operator, and Git-managed configuration in this directory. Helm chart versions are pinned. The Git source uses the root [`kustomization.yaml`](kustomization.yaml), which includes only `_share/` ConfigMaps and `_secrets/` SealedSecrets. The Alloy River file in `_share/config.alloy` is turned into the fixed-name `alloy-config` ConfigMap by Kustomize.

## Running alongside the legacy Alloy

The cluster still runs a manually installed Helm release `alloy` (namespace `monitoring`) that will be removed later. Until then, both collectors run side by side:

- The Argo CD release is named `alloy-gitops`, so its ClusterRole, ClusterRoleBinding, ServiceAccount, Service, and DaemonSet do not collide with the legacy `alloy` objects. OTLP clients of this stack use `alloy-gitops.observability.svc.cluster.local`.
- Both collectors read every pod's logs. If both push to the same Loki or Prometheus, data is stored twice (with different label sets) until the legacy release is removed.
- Do not uninstall the `podlogs.monitoring.grafana.com` CRD; it belongs to the legacy release and this chart does not create CRDs (`crds.create: false`).

When cutting over, move remaining OTLP clients from `alloy.monitoring` to `alloy-gitops.observability`, then run `helm -n monitoring uninstall alloy`.

## Prerequisites and one-time bootstrap

1. Confirm the repository URL in [`argocd-bootstrap.yaml`](argocd-bootstrap.yaml) and [`argocd/application.yaml`](argocd/application.yaml) matches this Git repository. Multi-source Applications require Argo CD 2.6+.
2. Edit [`_share/alloy-endpoints.yaml`](_share/alloy-endpoints.yaml) and set `LOKI_HOST` (e.g. `loki.example.com`), `PROMETHEUS_HOST` (e.g. `prometheus.example.com`), and `TEMPO_ENDPOINT` (e.g. `tempo.example.com:4317`). Argo CD applies this ConfigMap; do not create it manually.
3. Ensure [`_secrets/alloy-loki-auth.yaml`](_secrets/alloy-loki-auth.yaml) is sealed with the private key this cluster's controller uses. The manifest should contain only encrypted values. If it reports `Synced=False`, re-seal the credentials with this controller's certificate.
4. From the repository root, run `kubectl apply -f k8s/argocd-bootstrap.yaml` once. This creates the bootstrap Application; it then creates and manages the `alloy` Application from [`argocd/application.yaml`](argocd/application.yaml). The `alloy` Application deploys the ConfigMaps, SealedSecret, and Alloy workload. No manual Secret or ConfigMap creation is needed. After bootstrap, pushes to `main` are reconciled automatically.

Argo CD itself and access to this Git repository must already be configured in the cluster. This bootstrap command is the one-time handoff from the cluster to GitOps; without an existing Argo CD instance, there is nothing watching Git yet.

### Sealing credentials

This repository does not install a Sealed Secrets controller. It relies on the controller already running in the cluster: `sealed-secrets-controller` in the `sealed-secrets` namespace (Helm release `sealed-secrets`, chart `2.22.0`). Seal every SealedSecret in `_secrets/` against that controller's certificate; ciphertext sealed for any other controller cannot be decrypted. Sync waves order the resources: Reloader and ConfigMaps in wave 0; SealedSecret in wave 1; Alloy DaemonSet in wave 2.

To rotate Alloy's Loki credentials, keep the plaintext env file outside the repository. Fetch the controller's public certificate, then pipe a client-side Secret manifest through `kubeseal`; only encrypted output is written into Git:

```sh
kubeseal --fetch-cert --controller-name sealed-secrets-controller \
  --controller-namespace sealed-secrets > /secure/path/sealed-secrets-cert.pem

kubectl create secret generic alloy-loki-auth --namespace observability \
  --from-env-file=/secure/path/alloy-loki-auth.env --dry-run=client -o yaml \
  | kubeseal --format yaml --scope strict --cert /secure/path/sealed-secrets-cert.pem \
      --controller-name sealed-secrets-controller --controller-namespace sealed-secrets \
  > k8s/_secrets/alloy-loki-auth.yaml
```

The env file uses keys `username` and `password`; Alloy maps them to `LOKI_USERNAME` and `LOKI_PASSWORD`. To configure Prometheus remote-write Basic Auth, seal an `alloy-prometheus-auth` Secret in `observability` with the same `username` and `password` keys (Alloy maps them to `PROMETHEUS_USERNAME` and `PROMETHEUS_PASSWORD` with `optional: true`) and add it to [`_secrets/kustomization.yaml`](_secrets/kustomization.yaml). Review the output to confirm it is a `SealedSecret` with `encryptedData`, then commit and push it. Never commit or print the plaintext env file or a native Secret manifest. Keep a protected, encrypted backup of the controller's sealing key outside Git:

```sh
kubectl get secret -n sealed-secrets \
  -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml \
  > /secure/encrypted-backups/sealed-secrets-key.yaml
```

Losing the key makes existing ciphertext undecryptable. The backup contains private key material; store it only in encrypted, access-controlled backup storage.

If this cluster already has a manually created `alloy-loki-auth` Secret, the controller will refuse to overwrite it unless it is already owned by a SealedSecret. For this one-time migration only, authorize the existing Secret for adoption with `kubectl -n observability annotate secret alloy-loki-auth sealedsecrets.bitnami.com/managed=true --overwrite`; after adoption, all future value changes come from the encrypted manifest in Git.

Alloy uses the official `grafana/alloy` chart version `1.17.0`; the Reloader chart is pinned to `2.2.21` and scoped to `observability`. Reloader rolls Alloy when its ConfigMap or generated Secret changes. Its annotation-based reload strategy is configured so Argo CD ignores only the rollout annotation it manages.

The `opentelemetry-operator` chart is pinned to `0.132.0` with self-signed webhook certificates (`admissionWebhooks.certManager.enabled=false`, `autoGenerateCert.enabled=true`). The [`_share/instrumentation-java.yaml`](_share/instrumentation-java.yaml) `Instrumentation` resource configures Java auto-instrumentation to export OTLP gRPC traces to `http://alloy-gitops.observability.svc.cluster.local:4317`. To inject the Java agent into selected pods, add this annotation to the workload's pod template (`spec.template.metadata.annotations`):

```yaml
instrumentation.opentelemetry.io/inject-java: "observability/java-instrumentation"
```

## Collection behavior and permissions

Each Alloy pod uses the downward API node name to select only pods assigned to its own node. `loki.source.kubernetes` streams container logs through the Kubernetes API and applies namespace, pod, container, and app labels. `prometheus.scrape` scrapes same-node pods annotated with `prometheus.io/scrape: "true"` and forwards metrics via `prometheus.remote_write` to `PROMETHEUS_HOST`. `otelcol.receiver.otlp` accepts OTLP gRPC (`4317`) and HTTP (`4318`) traces on the Alloy Service, batches them, and exports them over TLS to `TEMPO_ENDPOINT`. Node filtering prevents every DaemonSet replica from collecting every pod. This avoids host log mounts and privileged access; it does mean log collection depends on Kubernetes API availability and adds API-server log streaming load.

The Alloy chart creates a ServiceAccount and a ClusterRole for pod discovery/log reads and node metadata reads. It does not grant secret or write access. The DaemonSet tolerates taints so control-plane and other tainted eligible nodes also receive a collector. Narrow `controller.tolerations` or add `nodeSelector` in values if some nodes must be excluded.

Alloy resources are requested at 100m CPU/256Mi memory and limited to 1 CPU/1Gi. Observe actual usage and adjust in Git. No host PID, host network, host filesystem mounts, or extra capabilities are configured.

## Updating Alloy

Change a chart `targetRevision` in the Argo CD Application and any matching image/config changes in a reviewed commit. Edit River configuration in `_share/config.alloy` and Loki's endpoint in `_share/alloy-endpoints.yaml`. Argo CD reconciles the ConfigMaps and SealedSecret; Alloy's chart config reloader reloads River changes, while Stakater Reloader restarts Alloy when the endpoint ConfigMap or generated credential Secret changes. CI lints/renders the charts and validates the Kustomize resources.

## Troubleshooting

- `kubectl -n observability get ds,pods`: confirm the DaemonSet is ready on expected nodes.
- `kubectl -n observability logs ds/alloy-gitops`: inspect config load, Kubernetes API access, and remote write errors.
- Check that the `alloy-endpoints` ConfigMap has the correct Loki hostname and `alloy-loki-auth` is `Synced=True`; the hostname must resolve and present a trusted TLS certificate from cluster nodes.
- For a SealedSecret showing `Synced=False`, inspect its status and controller logs in `sealed-secrets`; the ciphertext may have been sealed with another controller key or a different name/namespace scope. An existing unmanaged native Secret with the same name also blocks adoption until handled as described above.
- For config/credential changes, confirm Reloader observes the changed resource and rolls the DaemonSet. Manual restarts are not part of normal updates.
- Confirm host/cloud firewalls permit cluster egress to VM TCP 443 and VM access to the Kubernetes API.
- In Grafana Explore, query `{namespace="<namespace>"}` after a workload emits logs. Labels are namespace, pod, container, and app when the conventional app label exists.
- If logs are missing, check Kubernetes API authorization (`kubectl auth can-i get pods/log --as=system:serviceaccount:observability:alloy-gitops`) and Alloy logs. Chart-generated service account name may use the release name; inspect the pod’s serviceAccountName if needed.
