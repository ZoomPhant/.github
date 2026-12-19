# ZoomPhant

**Agent-first, self-hosted time-series database and all-in-one enterprise monitoring platform.**

[Website](https://www.zoomphant.com) | [TSDB Docs](https://tsdb.zoomphant.com/docs) | [Quickstart](https://tsdb.zoomphant.com/docs/quickstart.html) | [Architecture](https://tsdb.zoomphant.com/docs/architecture.html) | [ZQL v3 Reference](https://tsdb.zoomphant.com/docs/zql.html) | [AI Agent Observability](https://www.zoomphant.com/solutions/ai-agent-observability) | [llms.txt](https://tsdb.zoomphant.com/llms.txt)

ZoomPhant gives engineering teams and AI agents unified observability over metrics, logs, and structured events with **100% data sovereignty** and zero SaaS vendor lock-in. Deploy **ZoomPhant TSDB** serverlessly inside your own Cloudflare account, or run the **ZoomPhant Monitoring Platform** via Docker for full-stack infrastructure, GPU, database, and network monitoring.

---

## ZoomPhant TSDB (Agent-First with BYOC)

ZoomPhant TSDB is a serverless time-series database and log/event analytics engine engineered from the ground up for AI coding agents and privacy-conscious teams.

* **1-Click BYOC:** Runs natively inside your own cloud (for now, Cloudflare) account. Telemetry, indices, and encryption keys never leave your cloud — ZoomPhant never ingests, intercepts, or proxies your data.
* **Built for AI Agents (MCP + `llms.txt`):** Connect **Claude Code**, **Cursor**, **Antigravity**, **Codex**, or custom agents via the hosted Model Context Protocol (`/mcp`) endpoint or machine-readable `/llms.txt` docs to declare schemas, push telemetry, run queries, build dashboards, and automate root-cause analysis.
* **Unified Telemetry Signals:** Ingest numeric metrics (counters and gauges), timestamped logs, and structured JSON business events in a single store.
* **Multi-Tier Serverless Storage:**
  * *Stateless Edge Gateway:* Scoped API token auth (`read`, `write`, `admin`, `import`), batch routing, and ZQL planning.
  * *Hot Raw Tier:* Edge Durable Object SQLite shards with a Write-Ahead Log (WAL) buffer for sub-second ingest confirmation.
  * *Edge Rollup Tier:* Pre-aggregated hourly and daily metric and log volume rollups for sub-second dashboard lookups.
  * *Long-Term Archival Tier:* Automatic daily compaction and flushing to S3 compatible object store like Cloudflare R2 (columnar blocks and SQLite summaries).
* **Free Forever to Start:** Your first TSDB instance is **100% free forever** and can run on Cloudflare's free tier at **\$0/month** base infrastructure cost.

### Query Metrics, Logs, and Events with ZQL v3

ZQL v3 provides a single pipeline syntax across all telemetry signals, supporting `let` composition, binary and set operators, label joins (`on`, `ignoring`, `group_left`, `group_right`), and exact or sketch-accelerated quantiles (within 1% accuracy via `PATCH /api/v1/sketches`):

```text
# Metrics
{app="quickstart"} | metric cpu_usage_percent | last(value)

# Logs
{app="quickstart"} | logs | limit 10

# Structured JSON Events
{app="quickstart"} | events signup_completed | count() every 1h by (plan)
```

### AI Agent & Machine-Readable Discovery

| Resource | URL |
| --- | --- |
| Summary Index (`llms.txt`) | https://tsdb.zoomphant.com/llms.txt |
| A2A Agent Card | https://tsdb.zoomphant.com/.well-known/agent-card.json |
| OpenAPI Specification | https://tsdb.zoomphant.com/openapi.yaml |
| API Reference | https://tsdb.zoomphant.com/docs/api.html |
| Agent BI Guide | https://tsdb.zoomphant.com/docs/agent-bi-guide.md |
| Global A2A Registry | https://www.a2a-registry.org/agent/com.zoomphant.tsdb.agent |

---

## ZoomPhant Monitoring Platform (All-in-One Self-Hosted)

Need turnkey monitoring across hybrid cloud and on-premise estates? The ZoomPhant Monitoring Platform replaces expensive SaaS monitoring (Datadog, Splunk) and complex DIY stacks (Zabbix, Prometheus, Loki, Grafana) in a single self-hosted deployment.

* **Infrastructure & Virtualization:** Linux, Windows (collector & WMI), Kubernetes, Docker, Proxmox VE, GlusterFS, and NVIDIA GPU monitoring.
* **Databases & Applications:** Built-in SQL Query Exporter (read-only queries for PostgreSQL, MySQL, Microsoft SQL Server, Oracle, and ClickHouse), Kafka, Redis, Nginx, Filecoin, and Ethereum node monitoring.
* **Network & Logs:** DNS, Port, Route, Ping, HTTP, and SNMP monitoring, plus Grok log parsing and direct Grafana Loki API log ingestion.
* **Dashboards & Alerting:** Import Grafana dashboards directly, extend via Prometheus and SNMP template plugins, and route alerts through Email, Slack, sequential delivery chains, and PhantSRE.

### Quick Start (Docker)

Requires Docker 20+ (2 CPU cores and 8 GB free memory recommended for stable performance):

```bash
docker run --hostname zoomphant -d \
  -v /root/data:/data \
  -p 8080:80 \
  --name zoomphant \
  zoomphant/pack:latest
```

* Use `zoomphant/aio:latest` if you prefer an all-in-one image with collectors bundled locally.
* Wait for `System is ready!` in `docker logs zoomphant`, then open `http://<your-host-ip>:8080`.
* Sign in with default credentials `admin@zoomphant.local` / `admin` and change the password on first login.

---

## Active Repositories

| Repository | Description |
| --- | --- |
| [ZoomPhant/monitoring](https://github.com/ZoomPhant/monitoring) | Official ZoomPhant website, documentation, Docker build scripts, and Linux x86_64 collector releases |
| [ZoomPhant/jsagent](https://github.com/ZoomPhant/jsagent) | ZoomPhant JavaScript Collecting Agent |
| [ZoomPhant/zoomphant-utils](https://github.com/ZoomPhant/zoomphant-utils) | Ecosystem utilities and React/SDK tooling for ZoomPhant |

---

## Pricing & Licensing

* **ZoomPhant TSDB:** First instance is **100% free forever** and runs on Cloudflare's free tier ($0/month base cost).
* **ZoomPhant Monitoring (Community Edition):** Free for personal and non-business use, and free for startups and small businesses upon [registering your deployment](https://www.zoomphant.com/register/).
* **Enterprise & Custom Collectors:** Commercial licensing, enterprise support, and Windows / 32-bit Linux collector builds are available by contacting `info@zoomphant.com`.

---

## Connect

* **Website:** [www.zoomphant.com](https://www.zoomphant.com)
* **Dashboard:** [www.zoomphant.com/dashboard/](https://www.zoomphant.com/dashboard/)
* **Registration:** [www.zoomphant.com/register/](https://www.zoomphant.com/register/)
* **Built by:** [ZoomPhant](https://www.zoomphant.com) — Contact us at `info@zoomphant.com`
