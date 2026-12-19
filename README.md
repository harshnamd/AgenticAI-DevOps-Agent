# Sentinel-Agent

<p align="center">
  <b>Production crashes in, reviewed patches and a root-cause report out.</b><br>
  Sentinel-Agent triages an incident, writes a fix, has a second agent critique it, tests it, and posts the RCA to Slack, without a human in the loop.
</p>

<p align="center">
  <img src="AgenticAI-DevOps-Agent-main/docs/assets/demo.gif" alt="Sentinel-Agent running an incident end to end" width="90%">
</p>

---

## Why this exists

When production breaks at 3 a.m., the slow part is rarely typing the fix. It is working out *which file broke*, *what changed recently*, and *whether the quick fix is actually safe*. Sentinel-Agent automates that loop.

A webhook (or a pasted stack trace) enters a **LangGraph** state machine made of four cooperating agents. They pull context through an **MCP tool server**, propose a patch, argue about it, verify it in a sandbox, and finish with a structured **Root Cause Analysis** report.

## What it does

- **Finds the culprit.** The SRE Analyst extracts the failing file and priority from the raw logs, and falls back to the LLM when the trace is ambiguous.
- **Gets real context through MCP.** Incident data, repository source, dependency references, git history and Slack threads are all fetched through a FastMCP server, never by the agents directly.
- **Writes and critiques its own patch.** A Repair Engineer drafts the fix. A strict Code Critic approves or rejects it, and every rejection is fed back so the next attempt does not repeat the mistake.
- **Cannot loop forever.** A router caps the retry loop at three rejections to protect API quotas.
- **Verifies before it reports.** Patches go through an allow-listed sandbox command, with path-traversal protection on every file operation.
- **Produces an RCA.** Markdown report with incident ID, priority, target file, blame, context summary, sandbox result and the approved patch, delivered to Slack.
- **Runs with zero credentials.** GitHub, Datadog and Slack all have built-in mock modes, so you can explore the whole pipeline before wiring anything live.

## How it works

```text
 Incident sources            FastAPI gateway             LangGraph orchestrator              Output
 (Datadog / GitHub /   --->  POST /webhook/incident ---> SRE Analyst                  --->   RCA report
  Slack, webhook or CLI)     GET  /health                Repair Engineer + Code Critic        + Slack notice
                                                         Sandbox Coordinator
                                                                |
                                                                v
                                   MCP tool layer (FastMCP, stdio)  <--- optional: Pinecone episodic memory
                                   fetch_incident_context, fetch_repository_context,
                                   fetch_slack_context, read_workspace_file,
                                   verify_sandbox_patch, send_slack_rca

   LLM brain (Gemini or Grok, set with LLM_PROVIDER) powers the three agents.
```

The heart of the system is a four-node graph with a self-correction loop between the Repair Engineer and the Code Critic:

```text
SRE Analyst ---> Repair Engineer ---> Code Critic --approved--> Sandbox (verify + RCA + Slack)
                      ^                    |
                      +----- rejected -----+   (feedback fed back, max 3 rejections)
```

1. **SRE Analyst** calls the MCP server for incident and Slack context, then identifies the target file, priority and likely author.
2. **Repair Engineer** pulls the file's source, its dependents and recent commits from MCP, then writes a patch, taking any earlier critic feedback into account.
3. **Code Critic** reviews the patch against the original logs and answers `APPROVED` or `REJECTED` with a reason.
4. **Sandbox Coordinator** verifies the patch through MCP, assembles the RCA report and sends it to Slack.

## See it run

Everything below was captured from a real run of this repository's code: the LangGraph graph, the router logic and the MCP server all executed for real. The only substitute is the language model, which was replaced by a scripted stand-in so the capture needs no API key (details in [Offline demo](#offline-demo-no-api-keys-needed)).

### The self-healing loop

The Critic rejects the first patch because it hides the error behind an empty `catch`. The router sends it back, the Repair Engineer tries again, and the second patch passes review.

```text
04:00:07 [INFO] graph.nodes: SRE Analyst: Dynamically matched culprit file from log trace -> deploy.js
04:00:12 [WARNING] graph.nodes: Code Critic: Patch compilation variant rejected. Reason feedback: REJECTED: The patch swallows the failure with an empty catch block instead of repairing the broken require path introduced in commit mock001.
04:00:12 [INFO] graph.routers: 🔄 [ROUTER] Critic rejected patch (Attempt 1/3). Routing back to Repair Engineer for modifications.
04:00:17 [INFO] graph.routers: 🎨 [ROUTER] Critic approved patch. Routing to Sandbox Coordinator.
04:00:19 [INFO] graph.routers: 🏁 [ROUTER] Sandbox reports successful fix or terminal fallback reached. Exiting workflow.
```

### The live API gateway

```text
$ curl -s localhost:8000/health
{
    "status": "online",
    "service": "sentinel-agent-gateway"
}

$ curl -X POST localhost:8000/webhook/incident -H "Content-Type: application/json" -d @incident.json
{
  "message": "Incident payload processed. RCA generated by Sentinel-Agent.",
  "incident_id": "INC-9921",
  "target_file": "deploy.js",
  "priority_level": "🚨 P1 CRITICAL",
  "is_fixed": true,
  "source_modes": {
    "github": "mock",
    "datadog": "mock",
    "slack": "mock"
  },
  "sandbox_result": {
    "exit_code": 0,
    "is_fixed": true,
    "output": "No Python compile target was required for this non-Python patch; validation relied on MCP context and critic approval.",
    "target_file": "deploy.js",
    "checked_patch_chars": 256
  },
  "slack_notification": {
    "mode": "mock",
    "sent": true,
    "channel": "#sentinel-agent",
    "message": "Mock Slack RCA notification accepted for INC-9921."
  },
  "proposed_patch": "const path = require('path'); ..."
}
```

## Tech stack

- **Orchestration:** LangGraph with a typed state contract and explicit overwrite reducers
- **Tool layer:** FastMCP over a stdio transport, wrapped in a sync client for graph nodes
- **API:** FastAPI and Uvicorn, with Pydantic-validated webhook ingestion
- **Models:** Google Gemini (default) or xAI Grok, switched with a single environment variable
- **Memory:** Pinecone vector store with Gemini embeddings for recalling similar past incidents
- **Integrations:** GitHub, Datadog and Slack, each live or mock

## Getting started

### 1. Clone and install

```bash
git clone https://github.com/harshnamd/AgenticAI-DevOps-Agent.git
cd AgenticAI-DevOps-Agent/AgenticAI-DevOps-Agent-main

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Configure

Create a `.env` file in the project root:

```env
# Pick the model provider: gemini or grok
LLM_PROVIDER=gemini
GEMINI_API_KEY=your_key_here
GEMINI_MODEL=gemini-2.5-flash
# GROK_API_KEY=your_key_here          # only if LLM_PROVIDER=grok

# Integrations: mock (default) or live
GITHUB_MODE=mock
DATADOG_MODE=mock
SLACK_MODE=mock
```

To go live, switch a mode to `live` and add its credentials: `GITHUB_TOKEN`, `GITHUB_OWNER`, `GITHUB_REPO`, `DD_API_KEY`, `DD_APP_KEY`, and `SLACK_BOT_TOKEN` or `SLACK_WEBHOOK_URL` with `SLACK_CHANNEL_ID`.

### 3. Run it

**Interactive terminal mode.** Paste a stack trace and finish with a line containing `EOF`:

```bash
python run_pipeline.py
```

**API gateway mode.** Start the server and send an alert:

```bash
uvicorn app.main:app --reload --port 8000

curl -X POST http://localhost:8000/webhook/incident \
  -H "Content-Type: application/json" \
  -d '{
        "incident_id": "INC-9921",
        "source_system": "datadog",
        "raw_logs": "Runtime.ImportModuleError: Cannot find module ./config/pipeline-rules\n    at runPipeline (deploy.js:42)"
      }'
```

Health check: `GET /health`.

## Offline demo (no API keys needed)

Want to watch the full loop without credentials? The `demo/` folder runs the real graph and the real MCP server in mock mode, and swaps in a scripted model that plays out a rejection followed by an approval.

```bash
python -m demo.run_offline_demo            # terminal run
uvicorn demo.offline_api:app --port 8000   # API gateway with the same scripted model
python -m demo.render_assets               # rebuild the GIF and screenshots from docs/assets/*.log
```

The scripted model exists only to make the demo repeatable. With a real key in `.env`, the same graph is driven by Gemini or Grok.

## Project structure

```text
AgenticAI-DevOps-Agent-main/
├── run_pipeline.py                  # interactive terminal entrypoint
├── requirements.txt
├── app/
│   ├── main.py                      # FastAPI ingestion gateway
│   ├── config.py                    # environment-backed settings
│   ├── Langgraph_agent_Orchestrator/
│   │   ├── agents/                  # LLM factory + agent system prompts
│   │   ├── graph/                   # state, nodes, routers, compiled workflow
│   │   └── memory/                  # Pinecone episodic memory
│   └── The_Tools_Layer/
│       ├── devops_mcp_server.py     # FastMCP server (6 tools, mock or live)
│       ├── github_context_tool.py
│       ├── mcp_client.py            # sync wrapper used by graph nodes
│       └── mock_workspace/          # sandbox root for file operations
├── demo/                            # offline demo + asset renderer
└── docs/assets/demo.gif             # README demo recording
```

## MCP tools

The server exposes six tools, and every agent action that touches the outside world goes through them:

- `fetch_incident_context` pulls failure context from GitHub, Datadog or Slack.
- `fetch_repository_context` returns the suspect file's source, dependents and recent commit history.
- `fetch_slack_context` retrieves the incident thread.
- `read_workspace_file` reads files, confined to the mock workspace directory.
- `verify_sandbox_patch` runs only allow-listed commands (`pytest`, `python -m py_compile`, `tsc`).
- `send_slack_rca` posts the finished report.

## Safety by design

Filesystem access is resolved against a fixed base directory and any traversal attempt is blocked. Sandbox commands come from a short allow-list. The critic loop is capped at three rejections. Missing credentials degrade to clearly labelled mock responses, and every report states whether each source was `mock` or `live`.

## Roadmap

- Wire the Pinecone episodic memory into the Repair Engineer so past fixes inform new ones
- Real test execution in an isolated container instead of syntax-level checks
- Language-aware sandbox verification for JavaScript and TypeScript patches
- Open a pull request with the approved patch automatically
- Web dashboard for live incident status

## Author


**Nakshatra-Vashistha** · [@Nakshatra-Vashistha](https://github.com/Nakshatra-Vashistha) ,
**Harsh Namdev** · [@harshnamd](https://github.com/harshnamd)

If this project helps you, a star on the repo is always appreciated.
