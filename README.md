# Carlos Mestre González

**Senior Observability, DevOps/SRE & Infrastructure QA Engineer · Python · Kubernetes · Terraform · Prometheus/EL** — Remote from La Palma, Canary Islands (UTC+0/+1, one hour behind CET)

I build and test the systems that tell you whether production is healthy: monitoring stacks (Prometheus, Grafana, Alertmanager, ELK), the Kubernetes and Terraform infrastructure underneath them, and the Python test suites that prove both actually work.

Currently Senior QA Engineer in an observability team at a SaaS company — a hybrid QA + DevOps role: validating the observability platform, operating its monitoring stack, and 24/7 on-call. Previously: Python Quality Engineering at Red Hat (storage and virtualization, 4 years), software engineer at Opera Software (Oslo), grid monitoring intern at CERN (ATLAS), and Sun Microsystems.

## Selected work

| Repository | What it shows |
|---|---|
| [k8s-gitops-observability-lab](https://github.com/carlosm/k8s-gitops-observability-lab) | FastAPI RED metrics with cardinality guard, hardened Helm chart (`helm-unittest` + `kubeconform`), multi-window SLO burn-rate alerts (`promtool test rules`), Terraform Argo CD App-of-Apps verified E2E in `kind`, plus AWS EKS module (AL2023, Pod Identity, `API` auth, S3 lockfile) |
| [infra-pytest-observability-suite](https://github.com/carlosm/infra-pytest-observability-suite) | Reusable `pytest11` telemetry contract & resilience plugin (`pytest-obs-contract`) verifying Prometheus, Alertmanager webhook routing/inhibition, Loki JSON contracts, and Toxiproxy scrape/notification fault injection in Docker Compose CI |
| [agentic-ops-toolkit](https://github.com/carlosm/agentic-ops-toolkit) | Read-only observability MCP server (15 guarded tools: PromQL lexer validator, structured LogQL, HMAC redaction, session budget), portable SRE Agent Skills (`incident-triage`, `promql-audit`, `alert-to-runbook`), and deterministic 8-scenario offline evals |
| [co2-sensor-exporter](https://github.com/carlosm/co2-sensor-exporter) | Production pure-Python telemetry exporter (Telegraf -> InfluxDB -> Grafana), sensor-side timestamps, `co2_scrape` self-monitoring, hardened `read_only` Alpine container, offline tests + Trivy CI |
| [backtest-validation](https://github.com/carlosm/backtest-validation) | Zero-broker statistical overfitting & multiple-hypothesis testing kit (Deflated Sharpe Ratio, White RC, Hansen SPA, CSCV PBO, Walk-Forward, Monte Carlo) verified with Hypothesis and empirical false-discovery calibration tests |

## How I work

- **Alerts are code.** Version-controlled, unit-tested, and every page links to a runbook.
- **Test the delivery path, not just the artifact.** If production deploys through GitOps, so does CI.
- **Page on SLO burn rate, not on CPU.** Symptoms page; causes go on dashboards.

## Stack

Python (`pytest`, `httpx`, `requests`, FastAPI) · Kubernetes · Helm · Terraform · Argo CD · AWS · Prometheus · Alertmanager · Grafana · Loki · Elasticsearch/Logstash/Kibana · GitLab CI · Jenkins · GitHub Actions · Ansible · Docker · MCP & Agent Skills

[LinkedIn](https://www.linkedin.com/in/carlos-mestre-glez/)
