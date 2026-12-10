# Shipshape MCP server

<!-- mcp-name: io.github.Bytestay/shipshape-mcp -->

[![M8ven Score](https://m8ven.ai/badge/mcp/bytestay/shipshape-mcp?variant=verified)](https://m8ven.ai/mcp/bytestay/shipshape-mcp?s=readme)
[![CI](https://github.com/bytestay/shipshape-mcp/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/bytestay/shipshape-mcp/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/bytestay-shipshape-mcp)](https://pypi.org/project/bytestay-shipshape-mcp/)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)](https://pypi.org/project/bytestay-shipshape-mcp/)
[![License: MIT](https://img.shields.io/github/license/bytestay/shipshape-mcp)](LICENSE)
[![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dio.github.Bytestay%2Fshipshape-mcp%26version%3Dlatest&query=%24.servers%5B0%5D.server.version&label=MCP%20Registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.Bytestay/shipshape-mcp)
[![Glama](https://glama.ai/mcp/servers/Bytestay/shipshape-mcp/badges/score.svg)](https://glama.ai/mcp/servers/Bytestay/shipshape-mcp)
[![Shipshape MCP server](https://mcprush.com/badge/bytestay-shipshape-mcp/card.svg)](https://mcprush.com/to/bytestay-shipshape-mcp?ref=badge)

![Claude Code calls Shipshape on a Dockerfile and lists the grade, score and each finding with its line, severity and fix](https://raw.githubusercontent.com/Bytestay/shipshape-mcp/main/docs/demo.png)

Let your coding agent lint a Dockerfile or Kubernetes manifest before handing it over: root in the final stage, unpinned base images, `curl | sh`, secrets in ENV/ARG, Pod Security Standards, resources and probes.

The server is open source (MIT). It calls the [Shipshape API](https://shipshape.bytestay.pt), which is paid, with a free plan.

- You use **your own key, from RapidAPI or api.market**.
- Every tool call is one request on your plan.
- The free Basic plan has 15 requests a month, with a hard limit, so it never runs up a bill.

## 1. Get a key

| marketplace | |
|---|---|
| RapidAPI | [plans](https://rapidapi.com/bytestay-bytestay-default/api/shipshape-dockerfile-and-kubernetes-lint-api/pricing) |
| api.market | [store](https://api.market/store/bytestay/shipshape) |

## 2. Add the server to your MCP client

The server runs locally over stdio with [uv](https://docs.astral.sh/uv/). Put your key in its environment.

**JSON configuration** (Claude Desktop, Cursor, VS Code and most clients):

```json
{
  "mcpServers": {
    "shipshape": {
      "command": "uvx",
      "args": ["--from", "bytestay-shipshape-mcp", "shipshape-mcp"],
      "env": { "RAPIDAPI_KEY": "your-rapidapi-key" }
    }
  }
}
```

**Claude Code:**

```bash
claude mcp add shipshape --env RAPIDAPI_KEY=your-rapidapi-key -- uvx --from bytestay-shipshape-mcp shipshape-mcp
```

### Environment

| variable | meaning |
|---|---|
| `RAPIDAPI_KEY` | your RapidAPI key |
| `API_MARKET_KEY` | your api.market key, used when `RAPIDAPI_KEY` is not set |
| `BYTESTAY_MARKETPLACE` | `rapidapi` or `apimarket`, when both keys are set |

Up to 0.2.7 the setting was `HFL_MARKETPLACE`. The old name still works, with a one-line notice on stderr.

Without a key the server still starts. The first tool call then explains where to get one.

Also listed on Glama:

[![shipshape-mcp on Glama](https://glama.ai/mcp/servers/Bytestay/shipshape-mcp/badge)](https://glama.ai/mcp/servers/Bytestay/shipshape-mcp)

## 3. Tools

| tool | what it does |
|---|---|
| `lint(content=… \| path=…, type="auto", fail_on="high", ignore=[…])` | lints one file and returns the A–F grade, score, `passed` and every finding with its line, fix and reference |

- With `path`, files named like `Dockerfile`, `*.Dockerfile`, `Dockerfile.*` or `Containerfile` are linted as Dockerfiles.
- `passed` is false when a finding is at or above `fail_on`.

Every tool returns the API's JSON response.

- When the marketplace reports it, `quota_remaining` is added: the requests left on your plan this month.
- Errors are explained in plain words, with what to do next:
  - key refused, with the link to subscribe;
  - quota reached, with the plans;
  - input the API couldn't process, with the API's reason.

## Privacy

- Local files are read only when a tool is given their path, and are uploaded to the API for that one request. Only files inside the working directory (or the folder in `SHIPSHAPE_MCP_ROOT`) are read, symlinks that leave it are refused, and only `Dockerfile*`, `Containerfile`, `*.dockerfile`, `*.yaml`, `*.yml` and `*.json` are accepted.
- The API processes inputs in memory and doesn't store them. See the [privacy policy](https://shipshape.bytestay.pt/privacy.html).
- Your key is only sent to the marketplace you chose.

## Limits

- Files up to 512 KiB.
- Helm templates must be rendered first (`helm template`).
- NetworkPolicies, PodDisruptionBudgets and RBAC are not checked.
- The server needs Python 3.10+ (uv installs it for you).

## Development

```bash
uv venv && uv pip install -e ".[dev]"
.venv/bin/pytest            # unit tests, no network; 100% coverage required
.venv/bin/ruff check src tests scripts
```

`scripts/e2e_stdio.py shipshape` runs the server over stdio, as a client would, and calls its tools against the real API. It needs `RAPIDAPI_KEY` or `API_MARKET_KEY`.

## History

Formerly Hybrid Forge Lab. This repository continues `hybridforgelab/shipshape-mcp` under the ByteStay name since November 2026, so the older commits come from there.

## Licence

MIT. Shipshape itself is a paid API with a free plan, run by [ByteStay](https://bytestay.pt).
