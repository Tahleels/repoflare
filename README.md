<div align="center">

<img src="docs/assets/banner.png" alt="RepoFlare: know exactly what breaks before you ship it" width="100%" />

<h3>Know exactly what breaks before you ship it.</h3>

<p>A knowledge graph of your codebase for change-impact analysis and cited AI explanations.<br/>CLI and VS Code extension over one Python core.</p>

<p>
  <a href="https://repoflare-api.onrender.com"><img src="https://img.shields.io/badge/Live%20demo-Try%20RepoFlare-F97316?style=for-the-badge" alt="Live demo" /></a>
  <a href="docs/assets/repoflare-demo.mp4"><img src="https://img.shields.io/badge/Watch%20the%20demo-2%20min-E11D48?style=for-the-badge" alt="Watch the demo" /></a>
  <a href="https://repoflare.vercel.app"><img src="https://img.shields.io/badge/Sample%20report-View-3B82F6?style=for-the-badge" alt="Sample report" /></a>
  <img src="https://img.shields.io/badge/IBM%20Bob%202.0-Hackathon-0F62FE?style=for-the-badge&logo=ibm&logoColor=white" alt="IBM Bob 2.0 Hackathon" />
</p>
<p>
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/DuckDB-graph%20store-FFF000?style=flat-square&logo=duckdb&logoColor=black" alt="DuckDB" />
  <img src="https://img.shields.io/badge/VS%20Code-extension-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white" alt="VS Code" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Gemini-explain-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini" />
  <img src="https://img.shields.io/badge/License-MIT-22C55E?style=flat-square" alt="MIT License" />
</p>

<a href="https://repoflare-api.onrender.com"><b>Live demo</b></a> ·
<a href="#how-it-works"><b>How it works</b></a> ·
<a href="#how-to-run-the-project"><b>Run it</b></a> ·
<a href="docs/ARCHITECTURE.md"><b>Architecture</b></a> ·
<a href="#how-ibm-bob-was-used"><b>IBM Bob</b></a>

</div>

<br />

## See it in action

<div align="center">
  <a href="docs/assets/repoflare-demo.mp4"><img src="docs/assets/demo.gif" alt="RepoFlare impact analysis in the terminal" width="85%" /></a>
  <br />
  <sub><a href="docs/assets/repoflare-demo.mp4"><b>Watch the full demo (2 min)</b></a>: init, analyze, impact, explain and export in the CLI, then the VS Code extension.</sub>
</div>

---

## What problem RepoFlare solves

When developers make changes to a codebase, understanding the downstream impact across files, functions, classes, and tests is challenging. Developers typically grep, guess, or rely on failing CI pipelines to identify what broke.

Standard AI coding assistants have a similar blind spot: they re-read or re-embed entire codebases from scratch on every query. This approach is:
- **Slow & Expensive:** Re-sending large code chunks to LLMs on every query wastes tokens and causes latency.
- **Unverifiable:** LLMs make assertions about codebase impact without provable structural citations.

### The RepoFlare Solution

RepoFlare builds a structured, queryable knowledge graph of a repository stored locally in an embedded **DuckDB** database. It explicitly separates structural traversal from semantic reasoning:

1. **Deterministic Impact Traversal (Zero AI Cost):** Walks the dependency graph backwards from changed git diffs to identify affected symbols and tests in milliseconds. It requires no network calls, costs $0 in API usage, and returns categorized results (`DIRECT`, `INDIRECT`, `RELATED`, `POSSIBLE`).
2. **Cited AI Explanations:** When semantic explanation is requested, RepoFlare sends **only** a bounded, graph-selected context package to the LLM. Every statement in the response requires explicit line-level citations (e.g., `[utils.py#L1-L3]`), giving developers full traceability.

---

## How it works

```mermaid
flowchart LR
    A[Your repository] --> B[init<br/><sub>snapshot</sub>]
    B --> C[analyze<br/><sub>files, symbols,<br/>tests, edges</sub>]
    C --> G[(DuckDB<br/>knowledge graph)]
    D[git diff<br/><sub>HEAD~1 to HEAD</sub>] --> I[impact<br/><sub>walk the graph backwards</sub>]
    G --> I
    I --> R[DIRECT / INDIRECT /<br/>RELATED / POSSIBLE]
    I --> E[explain<br/><sub>bounded context to the LLM,<br/>line-level citations</sub>]
    R --> H[HTML report]
```

<table>
  <tr>
    <td width="33%" valign="top"><img src="web/assets/shot-init.png" alt="repoflare init and analyze" /><br/><b>1. Build the graph</b><br/><sub>init and analyze map every file, symbol, test and dependency into DuckDB.</sub></td>
    <td width="33%" valign="top"><img src="web/assets/shot-impact.png" alt="repoflare impact" /><br/><b>2. See the blast radius</b><br/><sub>impact walks the graph from your diff in milliseconds, with zero AI cost.</sub></td>
    <td width="33%" valign="top"><img src="web/assets/shot-explain.png" alt="repoflare explain" /><br/><b>3. Get a cited explanation</b><br/><sub>explain sends only the graph-selected context, and every claim cites a line.</sub></td>
  </tr>
</table>

---

## How IBM Bob was used

**IBM Bob 2.0** was utilized as an autonomous implementation agent to develop two core, production-grade components of RepoFlare based on architectural specifications:

### 1. VS Code Extension Shell (`extension/`)
- **What Bob built:** Implemented the complete VS Code extension layer in TypeScript—including the `RepoFlareRpcClient` communicating via JSON-RPC 2.0 over stdio with the Python backend (`rpc.ts`), extension host command registration (`extension.ts`), webview panel state manager (`panel.ts`), and the responsive webview UI renderer (`webview.ts`).
- **Review & Refinement:** We verified Bob's RPC implementation, corrected a webview message-type handler for back-navigation, and authored an extensive test suite (`extension/test/`) including integration tests that spawn the actual Python RPC subprocess.

### 2. DuckDB Query Caching Module (`core/src/repoflare_core/cache/`)
- **What Bob built:** Created the `CacheProvider` (`cache/provider.py`) backed by the `analysis_cache` DuckDB table. It uses stable content-hash cache keys based on prompt inputs to allow repeated queries on unchanged code to bypass LLM API calls completely.
- **Review & Refinement:** Verified connection handling to ensure database locks are freed before making network calls, and validated Bob's 10 unit tests covering TTL expiration, cache hits, and cache misses.

*(Full task briefs, IBM Bob session summaries, and task screenshots are preserved in `bob_sessions/`).*

---

## How to run the project

### Prerequisites
- **Python 3.11+**
- [**`uv`**](https://docs.astral.sh/uv/) (Python package and venv manager)
- **Node.js 18+** & **npm** (required for VS Code extension)
- **Git**

---

### 1. Set Up the Python Core

```bash
cd core
uv sync
```

#### Optional: Configure AI Provider for Explanations
To enable the AI-powered `explain` command, set your API key:
```bash
cp ../.env.example ../.env
# Edit ../.env and add your GEMINI_API_KEY or OPENROUTER_API_KEY
```
*(Note: `init`, `analyze`, `status`, `impact`, and `export-html` are 100% deterministic and do not require an API key).*

---

### 2. Run via CLI

You can point RepoFlare at any git repository (including itself):

```bash
# Initialize and analyze a repository
uv run repoflare init <path-to-repo>
uv run repoflare analyze <path-to-repo>
uv run repoflare status <path-to-repo>

# Deterministic change-impact analysis (between git refs)
uv run repoflare impact --from HEAD~1 --to HEAD <path-to-repo>

# Grounded AI explanation with citations (requires API key)
uv run repoflare explain --from HEAD~1 --to HEAD <path-to-repo>

# Export a shareable static HTML report
uv run repoflare export-html --from HEAD~1 --to HEAD --output report.html <path-to-repo>
```

#### Run Core Tests
```bash
cd core
uv run pytest -q
```

---

### 3. Run the VS Code Extension

```bash
cd extension
npm install
npm run build
```

1. Open the `extension/` folder in VS Code (or a compatible editor like Antigravity IDE / Cursor).
2. Press **`F5`** to launch a new window titled `[Extension Development Host]`.
3. In the **Extension Development Host** window, open the target repository folder.
4. Open the **Command Palette** (`Ctrl+Shift+P` / `Cmd+Shift+P`) and run:
   - `RepoFlare: Analyze Repository`
   - `RepoFlare: Show Repository Overview`
   - `RepoFlare: Show Impact for Ref Range…`
   - `RepoFlare: Show Interactive Dependency Graph`

#### Run Extension Tests
```bash
cd extension
npm test
```

---

### 4. Hosted Web API (the live demo URL)

The same Python core also serves an HTTP API, and that is what gets deployed for the hackathon's
required **Demo Application URL**. A hosted process can't read your disk, so it clones a public
GitHub repository on demand and runs the identical `init → analyze → impact` pipeline on it.

```bash
cd core
uv run python -m repoflare_core.api     # then open http://127.0.0.1:8000/
```

| Endpoint | Returns |
| --- | --- |
| `GET /` | The demo page (a plain GET form, no JavaScript) |
| `GET /healthz` | Liveness probe |
| `GET /api/v1/analyze?repo=owner/name` | Snapshot plus file/symbol/test/edge counts |
| `GET /api/v1/impact?repo=&from=REF&to=REF` | Changed files and affected nodes by category |
| `GET /api/v1/explain?repo=&from=REF&to=REF` | Grounded AI explanation (needs an API key) |
| `GET /report?repo=&from=REF&to=REF` | Standalone HTML report |

**Deploying to Render (free plan):** `render.yaml` at the repo root is a Render Blueprint that
runs the command above on Render's free instance type (0.1 CPU / 512 MB). In the
[Render Dashboard](https://dashboard.render.com) choose **New → Blueprint**, select
`Tahleels/repoflare`, and apply — Render builds with `uv sync --frozen --no-dev` and
health-checks `/healthz`. The `sync: false` API keys are prompted for in the dashboard and are
never stored in this repo. Full details, including what the free plan's spin-down and ephemeral
filesystem mean for a live demo, are in [`HOW_TO_RUN.md`](HOW_TO_RUN.md) §4.

---

## Documentation

- **Plain Words Overview:** [`PROJECT_OVERVIEW.md`](PROJECT_OVERVIEW.md)
- **Detailed Run Instructions:** [`HOW_TO_RUN.md`](HOW_TO_RUN.md)
- **Testing Walkthrough:** [`TESTING_GUIDE.md`](TESTING_GUIDE.md)
- **Architecture & System Design:** [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | [`docs/ARCHITECTURE_SIMPLE.md`](docs/ARCHITECTURE_SIMPLE.md)
- **Data & Graph Models:** [`docs/DATA_MODEL.md`](docs/DATA_MODEL.md) | [`docs/GRAPH_MODEL.md`](docs/GRAPH_MODEL.md)
- **Hackathon Demo Script:** [`docs/DEMO_SCRIPT.md`](docs/DEMO_SCRIPT.md)

---

<div align="center">
  <sub>Built by <a href="https://github.com/Tahleels">@Tahleels</a> · MIT License</sub>
</div>
