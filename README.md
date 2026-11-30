# telecom-noc-agent

[![CI](https://github.com/nikhil2sharma/telecom-noc-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/nikhil2sharma/telecom-noc-agent/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.13%2B-blue)
![Claude Agent SDK](https://img.shields.io/badge/Claude-Agent%20SDK-d97757)
![MCP](https://img.shields.io/badge/MCP-in--process%20tools-7c3aed)
![License](https://img.shields.io/badge/license-MIT-green)

An AI assistant for 4G core (EPC) network operations, built with the
[Claude Agent SDK](https://docs.claude.com/en/api/agent-sdk/overview).

It exposes network KPIs to Claude as **in-process MCP tools**, so the model
answers health-check and root-cause questions from tool data instead of
guessing.

> **Disclaimer:** This is an independent personal project, built for learning
> and demonstration. It is not affiliated with, endorsed by, or derived from any
> employer, vendor or operator. All bundled data is **synthetic**. Network
> concepts used (MME, SGW, PGW, HSS, GTP, S1/S11/S6a) come from public 3GPP
> specifications.

## Example

```bash
uv run noc_agent.py "Give a short RCA for PGW-02 and say which other nodes look healthy."
```

The agent discovers the nodes, pulls each node's KPIs, then reasons over them
(tool calls are logged to stderr):

```
INFO noc_agent: Tool call: list_nodes()
INFO noc_agent: Tool call: get_node_kpi(PGW-02)
INFO noc_agent: Tool call: get_node_kpi(HSS-01)
INFO noc_agent: Tool call: get_node_kpi(MME-01)
INFO noc_agent: Tool call: get_node_kpi(SGW-01)
```

Answer (abridged, from a real run on the bundled synthetic data):

> **PGW-02: degraded.** Session success rate is **94.1%**, well below the ~99%
> a healthy PGW usually holds, and there are **27 GTP echo timeouts**.
>
> **Most likely cause:** a GTP path problem on PGW-02's S5/S8 side. When echo
> requests time out, those peer paths are treated as down and session creation
> over them fails, which explains the drop in session success.
>
> **Next checks:** per-peer GTP echo stats on PGW-02; transport to those peers
> (interface errors, loss, latency, recent routing changes); PGW-02 CPU/memory
> and its Gx/SGi interfaces.
>
> | Node | Key KPIs | Assessment |
> |---|---|---|
> | HSS-01 | Auth 99.9%, S6a timeouts 1 | Healthy |
> | SGW-01 | Bearer setup 99.5%, S11 path failures 0 | Healthy |
> | MME-01 | Attach 99.2%, paging 97.8%, S1 setup failures 3 | Healthy, worth watching |
>
> **Bottom line:** impact is confined to session setup at PGW-02.

A run like this takes about 15–20 seconds and costs about $0.15–0.30 in API usage.

## Features

- In-process MCP tools (no separate server process):
  - `list_nodes`: list monitored nodes and their type
  - `get_node_kpi`: fetch KPIs for a node, with input validation and normalization
- Pluggable data source: point `--data` at any JSON file in the same format
- Streaming responses, structured logging (stderr), meaningful exit codes
- Unit tests for tool logic that run without calling the API

## How it works

```mermaid
flowchart LR
  U[NOC engineer<br/>plain-English question] --> A[Claude<br/>Agent SDK]
  A -- tool call --> T1[list_nodes]
  A -- tool call --> T2[get_node_kpi]
  T1 & T2 --> D[(KPI JSON<br/>synthetic EPC data)]
  D -- KPI results --> A
  A --> R[RCA + next checks<br/>+ health table]
```

1. KPIs are loaded from a JSON file into memory.
2. The tools are registered on an in-process MCP server.
3. Claude decides which tools to call, reads the results and writes the answer.

## Results (bundled synthetic data)

| Measure | Value |
| --- | --- |
| Tool calls for a full RCA question | 5 (1 × `list_nodes`, 4 × `get_node_kpi`) |
| Run time | ~15–20 s |
| API cost per run | ~$0.15–0.30 |

## Design decisions

- **Answers come from tools, not memory.** The system prompt tells Claude to always fetch KPIs with the tools and never guess values; tool calls are logged so every number can be traced.
- **In-process MCP tools.** No separate server to run or secure; the same tool functions can later move to a standalone MCP server.
- **Input validation in the tool layer.** Node names are normalised and unknown nodes return a clear error the model can recover from.
- **Testable without the API.** Tool logic is unit-tested directly, so CI needs no API key and costs nothing.
- **Pluggable data.** `--data` swaps the KPI file, so the same agent works on any export in the documented format.

## Requirements

- Python 3.13+ and [uv](https://docs.astral.sh/uv/)
- Authentication: log in once with `claude`, or set `ANTHROPIC_API_KEY`
  (the Claude Code CLI is bundled with `claude-agent-sdk`)

## Quick start

```bash
uv sync
uv run noc_agent.py
uv run noc_agent.py "What is the attach success rate of MME-01?"
uv run noc_agent.py --model claude-sonnet-5-5 --max-turns 5 -v "Give an RCA for PGW-02"
```

## Using your own data

Create a JSON file in this format and pass it with `--data`:

```json
{
  "nodes": {
    "PGW-02": {"type": "PGW", "session_success_rate": 94.1, "gtp_echo_timeouts": 27}
  }
}
```

```bash
uv run noc_agent.py --data path/to/kpis.json "Which nodes look unhealthy?"
```

See [data/sample_kpis.json](data/sample_kpis.json) for a full example.

## Development

```bash
uv run pytest        # no API calls; tools are tested directly
uv run ruff check .
```

CI runs lint, format check, tests and a secret scan on every push.

## Exit codes

| Code | Meaning |
|------|---------|
| 0    | Success |
| 1    | Data load, SDK or agent error |
| 2    | Claude Code CLI not found |
| 130  | Interrupted (Ctrl+C) |

## Project layout

```
noc_agent.py            Agent, tools and CLI
data/sample_kpis.json   Synthetic demo data
tests/test_tools.py     Unit tests for tool logic
.github/workflows/      CI: lint, tests, secret scan
```

## License

[MIT](LICENSE)
