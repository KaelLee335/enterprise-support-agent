# Enterprise Support Agent

**English** | [简体中文](README.zh-CN.md)

**An AI agent demo for enterprise after-sales support.** It puts policy retrieval, read-only order lookup and safety-boundary handling into a single Dify Chatflow, and exposes the run through a Python evaluation script and a Streamlit UI.

The point is to make a common "it can answer" support bot more checkable: answers cite policy evidence where possible; order lookups only read mock data; thin evidence or out-of-scope requests are stated plainly; and the evaluation report separates what was observed from what was never measured.

> **Demo scope:** the companies, policies, products and orders are all fictional. The system does not connect to real customers or orders, does not issue refunds or modify orders, and has no real human-handoff capability. The repository ships the code and data needed for a local demo; the Dify service and models must be configured by the user.

## Highlights

- **Policy RAG:** answers returns, warranty, shipping and refund questions from a Dify knowledge base, and shows the knowledge-base citations the API actually returned (if any).
- **Read-only order lookup:** queries 20 fixed demo orders covering pending payment, processing, shipped, completed, refunding, refunded and cancelled states.
- **Boundary handling:** explains what the knowledge base cannot confirm; refuses unauthorised actions such as refunds or address changes; and never describes "suggest contacting a human" as an actual handoff.
- **Evaluation and observability:** ships 45 categorised test specifications, a Dify API runner and a report generator. When retrieval evidence or tool-call logs are missing, the report says "not measured" instead of guessing from the final answer.
- **Local demo UI:** Streamlit provides a multi-turn support conversation page and an evaluation report page; the Dify API key stays in a server-side environment variable.

## Architecture

```text
Browser
  └─ Streamlit demo UI
       └─ Dify Chatflow API
            ├─ Policy question → Dify knowledge-base retrieval → answer + available citations
            └─ Order question  → deterministic read-only lookup → fixed mock orders

Python evaluation script → Dify API → JSON run records → report generator
```

The project is deliberately lightweight: no extra database, microservices or agent framework. Full design and observability boundaries are in [`docs/architecture.md`](docs/architecture.md); Dify workflow and knowledge-base reproduction steps are in [`docs/dify_setup.md`](docs/dify_setup.md).

## Quick start

### 1. Prepare Dify

You need a reachable Dify instance, a Chatflow app with a configured model, and the demo policy knowledge base already imported. Importing the DSL does not copy the knowledge-base files or index; follow [`docs/dify_setup.md`](docs/dify_setup.md). The workflow file is [`dify/support-agent.yml`](dify/support-agent.yml).

### 2. Install and run the local UI

Python 3.10 or newer is required. Windows PowerShell example:

```powershell
git clone https://github.com/KaelLee335/enterprise-support-agent.git
cd enterprise-support-agent
python -m pip install -r requirements.txt
```

Configure the Dify Chatflow app API key. The recommended path is the script that prompts with hidden input and verifies the key:

```powershell
.\scripts\configure_api_key.ps1
.\scripts\run_ui.ps1
```

Open <http://localhost:8502>. The script stores the key in the current Windows user environment, never in a project file. You can also set the server-side variables yourself and start the app directly:

```powershell
$env:DIFY_API_KEY = "<Dify app API key>"
$env:DIFY_BASE_URL = "http://localhost/v1"
streamlit run ui/app.py
```

`http://localhost/v1` only applies to a local Dify deployment exposed by nginx on host port 80; use the correct `DIFY_BASE_URL` otherwise. Never commit the API key to Git, and keep it out of screenshots or demo videos.

### 3. Run checks and generate the report

```powershell
python -m unittest discover -s tests -v
python scripts/report.py
```

You can run specific test cases through the Dify API. By default a single invocation is capped at 3 cases to avoid accidental batch calls:

```powershell
python scripts/run_eval.py --case-id NA-02 --case-id CP-03 --case-id MVP-V76-ORDER
```

The script reads `DIFY_API_KEY` and `DIFY_BASE_URL` from the current environment and saves the actual input, output, retrieval evidence returned by the API and client-side latency to `reports/live_runs.json`. Model usage is billed according to your Dify and model-provider account.

## Reading the evaluation results

The test set contains **45 test specifications**, and the historical reports hold **127 run records** across several workflow iterations. The `v7.11` record in the current report is **4/4 task success**; the sample is tiny, so it describes those few runs only and is not a population estimate.

The report also covers Evidence Hit@3, grounded answer rate, refusal correctness, routing, tool accuracy, unauthorised actions and client latency. Individual runs do not always capture every intermediate signal; when data is missing the report marks it "not measured". In particular, when the Dify API returns no structured tool calls, the report does not infer from the answer text whether a tool actually ran. See [`reports/evaluation.md`](reports/evaluation.md) and [`reports/eval_errors.csv`](reports/eval_errors.csv).

## How the demo is delivered

The goal is a public repository plus a locally run demo, not a hosted public demo. Recording steps are in [`docs/demo_script.md`](docs/demo_script.md). The repository currently contains no product screenshots or `docs/demo.mp4`; when recording, use fictional data and confirm that OBS captures only the demo window, with no other desktop content, accounts or keys.

## Layout

```text
enterprise-support-agent/
├── data/                 # mock after-sales policies, orders and test cases
├── dify/                 # Dify Chatflow DSL
├── docs/                 # architecture, Dify setup and demo recording notes
├── reports/              # evaluation summaries, error details and run records
├── scripts/              # API evaluation, reporting and local launch scripts
├── tests/                # Python tests
└── ui/                   # Streamlit conversation and evaluation pages
```

## License

Released under the [MIT License](LICENSE).
