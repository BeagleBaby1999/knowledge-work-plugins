# Data Workers Plugin for Claude Code and Cowork

Trace lineage, audit data quality, and root-cause data incidents with [Data Workers](https://dataworkers.io) — the open-source (Apache-2.0) autonomous agent swarm for data engineering, served through one local MCP server.

---

## What this plugin configures

Installing the plugin registers the **Data Workers unified MCP server** (`npx -y dw-claw`) — 160+ tools across catalog search, lineage, data quality, schema evolution, governance, incidents, observability, connectors, usage intelligence, and ML. The server runs **locally over stdio**; no account, no API key, no data leaves your machine.

It starts against **in-memory sample data** (tables like `analytics.orders`), so every skill works immediately for evaluation. Connect real infrastructure when ready:

```bash
npx dw-claw setup   # interactive: Snowflake / BigQuery / Databricks credentials → local .env
```

## Skills

| Skill | What it does |
|---|---|
| `/data-workers:trace-lineage` | Source-to-consumer lineage for any table or column, across catalogs — "what breaks if this changes" |
| `/data-workers:quality-audit` | Quality score, rule checks, anomalies with context, and fixes ranked by impact |
| `/data-workers:incident-rca` | Walk a data incident from symptom to root cause with an explicit evidence chain |

## Installation

### Claude Code

```bash
claude plugin marketplace add anthropics/knowledge-work-plugins
claude plugin install data-workers@knowledge-work-plugins
```

### Cowork

Install from the plugin directory, or add the marketplace above.

## Notes

- **Community Edition scope.** The bundled server is the open-source tier ([DataWorkersProject/dataworkers-claw-community](https://github.com/DataWorkersProject/dataworkers-claw-community)). Skills are read-only/diagnostic; write-side remediation tools are not part of this plugin.
- Requires Node.js 20+ (`npx` fetches the server on first run).
- Docs: [dataworkers.io/docs/claude-code-setup](https://dataworkers.io/docs/claude-code-setup/) · Issues: [GitHub](https://github.com/DataWorkersProject/dataworkers-claw-community/issues)
