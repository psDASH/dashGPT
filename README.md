# DashGPT: private document assistant for field delivery

DashGPT is a local-document question-answering prototype for engineers who work directly with customer teams. It helps turn approved implementation material into source-backed answers and practical delivery artifacts across the path from discovery to rollout.

The project fits field deployment, solution architecture, and quality engineering workflows such as:

- Summarizing discovery notes into business goals, user workflows, constraints, open questions, and measurable outcomes.
- Mapping customer systems, APIs, data flows, dependencies, and integration risks from architecture and runbook documents.
- Drafting acceptance criteria, API and database validation ideas, accessibility checks, and migration reconciliation plans.
- Preparing deployment checklists, environment readiness reviews, rollback questions, and stakeholder updates.
- Finding the source passage behind a recommendation so an engineer can verify it with the customer and delivery team.

DashGPT retrieves relevant passages from documents you provide and asks a local language model to answer from that context. It is a starting point for field engineering workflows; an engineer remains responsible for validating advice, decisions, and customer commitments.

## What this prototype does

- Ingests supported documents into a local Chroma vector store with Sentence Transformers embeddings.
- Retrieves relevant passages and generates answers with GPT4All or LlamaCpp.
- Prints source documents alongside answers in the command-line workflow.
- Includes an optional Streamlit client that sends uploads and retrieval requests to a separately configured API service.

This repository uses an older LangChain interface and legacy model wrappers. Treat it as a learning and prototyping project, and review dependencies, model licenses, security controls, and operational requirements before adapting it for a real deployment.

## Quick start: local command-line workflow

Use Python 3.10 or later. Install the dependencies:

```shell
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Download a model compatible with the selected wrapper and create your local configuration:

```shell
cp example.env .env
```

Set the values in `.env`:

| Variable | Purpose |
| --- | --- |
| `MODEL_TYPE` | `LlamaCpp` or `GPT4All` |
| `MODEL_PATH` | Path to the downloaded local model |
| `MODEL_N_CTX` | Model context size |
| `MODEL_N_BATCH` | Inference batch size |
| `PERSIST_DIRECTORY` | Local vector-store directory |
| `EMBEDDINGS_MODEL_NAME` | Sentence Transformers model name |
| `TARGET_SOURCE_CHUNKS` | Number of retrieved passages to use |

Place approved documents in `source_documents/`, then ingest and start the assistant:

```shell
python ingest.py
python DashGPT.py
```

At the prompt, ask a question and type `exit` to quit. Use `python DashGPT.py --help` for the available options.

## Field deployment prompt starters

Ask focused questions and request evidence from the source material. For example:

- **Discovery brief:** “Summarize the customer goal, affected workflow, success measures, constraints, unresolved questions, and the source for each item.”
- **Integration plan:** “List the systems, interfaces, data exchanged, dependencies, authentication assumptions, and failure paths described in these documents. Mark anything not specified.”
- **Quality and acceptance:** “Draft acceptance criteria and validation scenarios for this workflow. Cover API behavior, data integrity, negative cases, accessibility where applicable, and evidence needed for sign-off.”
- **Migration readiness:** “Create a reconciliation checklist from the documented source and target data rules. Separate explicit requirements from assumptions and identify gaps to confirm.”
- **Deployment readiness:** “Turn the runbook into a step-by-step readiness checklist with owners to assign, prerequisites, verification evidence, rollback triggers, and open decisions.”
- **Customer update:** “Draft a concise status update with completed work, validated outcomes, current risks, customer actions needed, and next checkpoint. Do not infer dates or commitments.”

Treat generated plans as drafts. Confirm requirements, security and privacy controls, architecture, test evidence, and rollback decisions with the accountable customer and engineering owners.

## Documents and privacy

The command-line flow can run inference locally after its dependencies, embedding model, and language model have been downloaded. Initial setup needs network access for packages and model files. The optional Streamlit client sends uploaded files and questions to the service at `API_BASE_URL`; review that service and its hosting environment before using customer material. Local inference alone does not establish that an end-to-end deployment is secure or compliant.

Keep customer documents, credentials, model weights, and generated vector stores out of Git. Use only documents you are authorized to process, and follow the customer's retention, access, encryption, and data-handling rules.

Supported document types in the ingestion pipeline include CSV, DOC/DOCX, ENEX, EML, EPUB, HTML, Markdown, MSG, ODT, PDF, PPT/PPTX, and UTF-8 text.

## How it works

1. `ingest.py` loads files from `source_documents/`, splits text into chunks, creates embeddings, and stores them in Chroma.
2. `DashGPT.py` retrieves the most relevant chunks for a question and sends them to the selected local model.
3. The command-line app prints the answer and the retrieved source passages for review.

The Streamlit client is a separate API-backed path. It expects an API with `/embed` and `/retrieve` endpoints configured through `API_BASE_URL`.

## Prototype boundaries

This project is not production ready. Before using it in a customer environment, assess dependency maintenance, authentication and authorization, tenant isolation, encryption, audit logging, document deletion, prompt injection risks, model quality, latency, monitoring, and deployment/rollback procedures. Validate every generated answer against source material and customer requirements.

## License

Apache-2.0. See [LICENSE](LICENSE).
