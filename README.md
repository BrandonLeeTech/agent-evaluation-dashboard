<!-- Purpose: Main project documentation -->
<!-- Covers the project overview, quick start guide, and folder structure. -->

# Agent Evaluation Dashboard

An MVP for evaluating the reliability of AI workflows.

Provides token-free simulated evaluations locally, plus repository scanning through MCP (Model Context Protocol).

> **📣 Project structure**: Frontend, backend, configuration, and documentation are organized into separate folders. The root directory contains only entry-point files and commonly used scripts.

---

## 📁 Project Structure

```
Agent_Evaluation_Dashboard/
├── frontend/              # Frontend files
│   ├── index.html        # Main HTML interface
│   ├── app.js            # Frontend logic (simulated evaluation + MCP connection)
│   └── styles.css        # UI styles
│
├── backend/              # Backend files
│   ├── server.py         # HTTP server + MCP client
│   └── mcp_servers/      # MCP server implementation
│       └── local_repo_server.py  # Local repository scanning tools
│
├── config/               # Configuration files
│   ├── mcp.config.json   # MCP server configuration
│   └── requirements.txt  # Python dependencies (currently empty)
│
├── docs/                 # Documentation
│   └── ARCHITECTURE.md   # Architecture overview
│
├── tests/                # Unit tests
│   ├── test_server.py
│   └── test_mcp_client.py
│
├── smoke-tests/          # Manual smoke tests
│   └── check-structure.sh # Structure check
│
├── .github/workflows/    # CI/CD configuration
│   └── ci.yml            # Automated tests with GitHub Actions
│
├── AGENTS.md             # AI agent collaboration guide
├── CLAUDE.md             # Claude collaboration guide
├── CONTRIBUTING.md       # Contribution guide
└── start.sh              # Quick start
```

---

## 🔑 Environment Variables (Required for LLM Features)

To use **Grounded QA with a real LLM** (Gemini / Ollama), configure the required environment variables.

### Steps

```bash
# 1. Copy the template
cp .env.example .env

# 2. Open the file in an editor and add your API key
open .env          # macOS
# or
nano .env
```

### `.env` File Reference

| Variable | Required | Description | How to get it |
|---|---|---|---|
| `GEMINI_API_KEY` | ✅ When using Gemini | Gemini API key | [Google AI Studio](https://aistudio.google.com/app/apikey) |
| `OPENAI_API_KEY` | ✅ When using OpenAI | OpenAI API key | OpenAI Platform |
| `OLLAMA_HOST` | ❌ Optional | Local Ollama URL; defaults to `http://localhost:11434` | Install and start Ollama |
| `OLLAMA_MODEL` | ❌ Optional | Ollama model name; defaults to `llama3` | Download a model with `ollama pull` |
| `PORT` | ❌ Optional | Backend port; defaults to `5173` | Set as needed |

> **Security:** `.env` is listed in `.gitignore` and will not be committed to Git.\
> Use `.env.example` (the blank template) to see which variables are available. Never put real secrets in `.env.example`.

---

## 🚀 Quick Start

### Option 1: Static Mode (Frontend Only)

Open the frontend file directly in a browser:

```bash
open frontend/index.html
```

This mode provides simulated evaluations only and does not require the backend server.

### Option 2: MCP Mode (Full Features)

Start the backend server with MCP support:

```bash
python3 backend/server.py
```

Then open this URL in a browser:

```
http://127.0.0.1:5173
```

## 📖 Usage

### Run a Repository Benchmark

1. Start the server in backend mode and set the repository path.
2. Local checks run by default. To call an AI model, select Gemini, OpenAI, or Ollama, then enable **Include AI semantic checks**.
3. Click **Run Repo Benchmark** to view the 0–100 score, evaluation coverage, evidence for each check, and token usage.
4. Select an entry in **Run History** to review its results.

Local checks look for startup documentation, tests, CI, and basic dependency and secret-management signals without calling a model. When AI checks are enabled, one API call evaluates test quality, consistency between documentation and implementation, error handling, and maintainability signals. Repository evidence sent to the model is length-limited, and cited file paths are validated. If the AI call fails or its evidence cannot be verified, the local score is retained, AI checks are marked as unevaluated, and coverage is reduced; no simulated score is substituted. Cost is estimated using public standard token prices, so the actual bill may vary by account plan or discounts.

### Scan a Repository

1. Start the backend in MCP mode as described above, then open `http://127.0.0.1:5173`.
2. In **Repo Path** under **MCP Connector** on the left, enter the repository path to scan. Enter `.` to scan this project, or provide the full path to another repository.
3. Click **Connect MCP**. Available tools appear after the connection succeeds.
4. Click **Run Repo Scan** to view the repository summary, quality signals, latest evidence, and failure analysis.

### Run Grounded QA

1. Set the repository path and click **Connect MCP**.
2. Select a model under **LLM Model** and enter the question to investigate under **QA Task**.
3. Click **Run Grounded QA**. The system retrieves relevant code and tests from the repository, then evaluates the question with the selected model and displays supporting evidence.

Gemini and OpenAI require their API keys in `.env`. For Ollama, start it locally and make sure the selected model is downloaded. Selecting **None (No LLM)** retrieves repository evidence without calling an external LLM. Grounded QA displays a warning or error if an API key is missing or an LLM request fails.

### Run History

When evaluations run through the backend, records are saved in `data/eval_history.sqlite3` and loaded in the browser. If the backend is unavailable, the frontend uses localStorage instead. The reset button in the top-right corner clears the current frontend view and browser-cached records; it does not delete records saved in SQLite.

---

## 🧪 Test with a Personal Repository

### Test Locally

1. Start MCP mode (see above).
2. In the dashboard’s `MCP Connector` section:
   - Select `local-repo`.
   - Set `Repo Path` to your project path:
     - Current project：`.`
     - Another project: `/Users/brandonlee/dev/your-project`
3. Click `Connect MCP` to initialize the connection.
4. Click `Run Repo Scan` to scan the repository.

### Test with GitHub Actions

CI runs automatically on every push or pull request to the `main`, `master`, or `dev` branches:

- ✅ Python syntax check
- ✅ Unit tests
- ✅ Server startup test
- ✅ Code quality checks

View the results in the repository’s `Actions` tab on GitHub.

---

## 📊 Features

### Simulated Evaluation

1. Select a workflow, prompt version, model preset, fallback option, and benchmark scope.
2. Click `Run Benchmark`.
3. Review the metrics:
   - Success rate
   - Hallucination rate
   - Average latency
   - Token cost
   - Task-level results
   - Failure analysis
4. Review past runs in `Run History`.
5. Use `Compare v1/v2` to compare prompt versions.

### MCP Evaluation

1. Connect to an MCP server (see “Test with a Personal Repository” above).
2. Click `Run Repo Scan` to run an MCP-based benchmark.
3. Review:
   - MCP tools list
   - Latest evidence
   - Run results
   - Failure analysis

---

## 🛠️ Architecture

```
Browser (frontend/)
  ↓ HTTP fetch
backend/server.py (HTTP API + MCP Client)
  ↓ JSON-RPC over stdio
backend/mcp_servers/local_repo_server.py
  ↓ File system operations
Your Repository
```

### MCP Tools

- `repo_summary` - Get a repository summary
- `read_file` - Read file contents
- `search_files` - Search files
- `scan_static_app` - Scan a static application
- `set_repo_root` - Set the repository root at runtime
- `scan_repo_quality` - Scan repository code quality

---

## 🔧 Development

### Run Tests

```bash
python3 -m unittest discover tests -v
```

### Check Syntax

```bash
python3 -m py_compile backend/server.py
python3 -m py_compile backend/mcp_servers/local_repo_server.py
```

### Test the MCP Server Manually

```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}' | python3 backend/mcp_servers/local_repo_server.py
```

---

## 📝 Contributing

See `CONTRIBUTING.md`.

---

## 📚 Documentation

- **Architecture**: `docs/ARCHITECTURE.md`
- **AI agent guidance**: `AGENTS.md`
- **Claude guidance**: `CLAUDE.md`

---

## 🎯 Next Steps

Potential future integrations:

- ✅ Ollama local model runner
- ✅ OpenAI-compatible API runner
- ✅ JSON benchmark files
- ✅ LLM judge
- ✅ CI regression gate
- ✅ GitHub MCP server
- ✅ Jira MCP server

---

**Project type**: AI workflow reliability evaluation MVP\
**Tech stack**: Vanilla JavaScript frontend + Python HTTP server + MCP integration\
**License**: (Add license details as needed)
