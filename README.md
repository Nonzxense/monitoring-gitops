# Observability GitOps

Configuration for a small centralized observability stack: Grafana Alloy runs once on each eligible Kubernetes node and forwards pod logs to Loki, scraped pod metrics to Prometheus, and OTLP traces to Tempo on a VM. Grafana queries Loki, Tempo, and Prometheus on the same VM.

```text
Kubernetes pods --Kubernetes API--> Alloy DaemonSet --HTTPS + Basic Auth--> Caddy --> Loki
Kubernetes pods (prometheus.io/scrape) --> Alloy DaemonSet --HTTPS + Basic Auth--> Caddy --> Prometheus
Applications --OTLP (4317/4318)--> Alloy Service --OTLP over TLS--> Tempo
Grafana --> Loki, Tempo, Prometheus (private Docker network)
```

Loki and Tempo use single-process deployments with local persistent volumes. This keeps the stack simple for one VM, but it does not provide VM-level high availability or off-host durability. Back up the data volumes and size the VM and disks for the actual ingest rate.

## Repository layout

- [`k8s/`](k8s/README.md): one-time Argo CD bootstrap Application, Alloy workload Application, controller charts, ConfigMaps in `_share/`, and encrypted SealedSecrets in `_secrets/`.
- [`.github/workflows/validate.yml`](.github/workflows/validate.yml): configuration validation only; it never deploys infrastructure.
- VM backend (Caddy, Grafana, Loki, Tempo, Prometheus): managed in the separate `monitoring-playbooks` repository.

## Prerequisites

- Kubernetes cluster with Argo CD 2.6+ (for multi-source Applications), outbound HTTPS to the VM, and reachable Kubernetes API from Alloy.
- A Linux VM with Docker Engine and the Compose plugin, persistent disk capacity, and inbound firewall control.
- DNS names for Grafana and Loki pointing at the VM. Public DNS and ports 80/443 are needed for Caddy automatic certificates. For private PKI, adapt Caddy configuration and supply trusted certificates.
- A VM hostname reachable from Kubernetes and application workloads. If networks are isolated, arrange routing, VPN, or private connectivity and set the endpoint values accordingly.
- TLS certificates for Tempo’s OTLP endpoints, with a certificate SAN matching the configured client endpoint.

## Deployment sequence

1. Configure and start the VM stack from the `monitoring-playbooks` repository.
2. Set the Loki, Prometheus, and Tempo endpoints in [`k8s/_share/alloy-endpoints.yaml`](k8s/_share/alloy-endpoints.yaml), ensure the encrypted Alloy credential manifests are sealed for this cluster, then run `kubectl apply -f k8s/argocd-bootstrap.yaml` once. Argo CD creates the ConfigMap and native Secrets from Git-managed manifests and handles later pushes automatically.
3. To auto-instrument selected Java pods without modifying their images, add `instrumentation.opentelemetry.io/inject-java: "observability/java-instrumentation"` to the pod template's `metadata.annotations` (the OpenTelemetry Operator injects the Java agent and exports traces to `http://alloy-gitops.observability.svc.cluster.local:4317`). Other applications can export OTLP traces to Alloy (`alloy-gitops.observability.svc.cluster.local:4317` for gRPC or `:4318` for HTTP), or directly to the VM’s Tempo DNS name on TCP 4317/4318 with TLS verification enabled. Annotate pods with `prometheus.io/scrape: "true"` (and optional `prometheus.io/port`, `prometheus.io/path`, `prometheus.io/scheme`) to have Alloy scrape and remote-write their metrics.

## Network and firewall requirements

| Source | Destination | Port | Purpose |
| --- | --- | --- | --- |
| Users/admin network | VM | TCP 443 | Grafana HTTPS and Loki HTTPS ingress (Loki requires Basic Auth) |
| Public internet, if using ACME HTTP challenge | VM | TCP 80 | Caddy certificate issuance and HTTP to HTTPS redirect |
| Kubernetes nodes/pods | VM | TCP 443 | Alloy log push to `https://loki.<domain>` |
| Application networks | VM | TCP 4317, 4318 | Tempo OTLP over TLS; allow only trusted client CIDRs |
| VM | Kubernetes API | Cluster API endpoint | Alloy pod discovery and log streaming |
| VM | Configured scrape targets | Their metrics ports | Prometheus scrape traffic |

Keep Prometheus (9090), Loki (3100), Tempo query API (3200), and Alloy’s UI private; they are not published on the VM host. Loki authentication is provided by Caddy because Loki itself does not implement user authentication. Tempo receivers use TLS; restrict their source CIDRs at the host/cloud firewall. Add client certificate authentication at a trusted ingress if the workload warrants it.

## Important limitations

The repository provides a secure starting configuration, not a substitute for workload sizing, security review, disk monitoring, or tested disaster recovery. Filesystem storage on one VM is not highly available. Alloy scrapes only pods annotated with `prometheus.io/scrape: "true"`; no `kube-state-metrics` or `node-exporter` is installed here. Set retention and resource limits to fit measured volume and the VM’s capacity.
