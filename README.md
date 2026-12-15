# BankOps Copilot

**Complaint intelligence and permission-aware enterprise search for banking operations.**

BankOps Copilot is a planned AI application that connects consumer complaint analytics with the policies, procedures, and regulations teams need to investigate issues and prepare informed responses. Its central design goal is to make answers useful, traceable, and constrained by the signed-in user's access permissions.

> **Status: repository scaffold.** This repository currently contains project documentation, empty module folders, and a minimal Python welcome script. The application, pipelines, security controls, evaluations, and deployment described below are planned; no performance or security results have been measured yet.

## The problem

Customer-experience and compliance teams need to understand emerging complaint patterns while finding the right guidance across scattered documents. A complaint dashboard can show a spike without explaining the relevant procedures. A general-purpose chatbot can generate a convincing answer without reliable evidence or appropriate document access.

BankOps Copilot is designed to connect both workflows: identify a developing issue, retrieve guidance the user is authorized to read, and produce an evidence-backed answer or response draft for human review.

**Example question:**

> Why did credit-card billing-dispute complaints rise this week, and what do our dispute policy and Regulation Z say about the next steps?

The intended answer combines calculated complaint metrics, representative complaint records, and cited policy or regulation passages. Missing evidence should lead to an explicit limitation rather than an invented answer.

## Planned capabilities

| Capability | Intended behavior | Engineering focus |
| --- | --- | --- |
| Complaint ingestion | Incrementally load CFPB complaint records, validate schemas, and upsert without duplicates | Data contracts, watermarks, idempotency, change handling |
| LLM enrichment | Assign structured root-cause, severity, urgency, sentiment, and regulation labels | Structured outputs, prompt/model versioning, evaluated classification |
| Trend detection | Identify unusual complaint increases and attach supporting records | Baselines, minimum-volume thresholds, backtesting, alert precision |
| Enterprise document processing | Clean, redact, chunk, and embed documents with source metadata and access groups | PII handling, content hashes, provenance, ACL propagation |
| Permission-aware retrieval | Combine full-text and vector search, then rerank authorized results | PostgreSQL row-level security, pgvector, hybrid retrieval |
| Cited assistance | Combine document search and fixed analytics tools in a bounded agent workflow | Grounding, tool selection, request budgets, human review |
| Evaluation and operations | Track answer quality, access-control failures, latency, and cost | Regression suites, traces, CI/CD, reproducible infrastructure |

## Intended users

The demonstration will use fictional identities and explicit access policies.

| Role | Planned access |
| --- | --- |
| Credit-card customer-experience agent | Credit-card complaints, permitted CX procedures, and public regulations |
| Compliance analyst | Complaints, compliance policies and mailboxes, and regulations |
| Executive | Aggregated risk dashboards and explicitly authorized executive and operational documents |
| Intern | Public complaints and public regulations |

The final access matrix will be documented and tested before any security claims are made.

## Proposed architecture

| Layer | Planned components | Responsibility |
| --- | --- | --- |
| Sources | CFPB complaint records, Enron email corpus, eCFR text, fictional internal policies | Structured complaints and contextual documents |
| Ingestion | Python, Pydantic, Cloud Run Jobs, Cloud Scheduler | Validation, incremental loading, deduplication, change detection |
| Storage | PostgreSQL with pgvector; Google Cloud Storage | Records, document chunks, embeddings, access metadata, audit events, raw objects |
| Enrichment and analytics | LLM classifier, Microsoft Presidio, SQL and Python | Redaction, structured labels, embeddings, trend analysis |
| Identity and authorization | OIDC through Keycloak or Auth0; PostgreSQL RLS | Verified identity and database-enforced row access |
| Application | FastAPI; bounded tool-calling agent | Authorized search, fixed metrics, complaint lookup, alerts, response drafts |
| Interface | Next.js or Streamlit; selection pending | Login, chat, complaint dashboard, evidence and citations |
| Operations | Langfuse, GitHub Actions, Terraform, Secret Manager | Tracing, evaluations, infrastructure, deployment and secret handling |

PostgreSQL is proposed for both structured data and vector retrieval so permissions and evidence can remain in one database. This simplifies the authorization boundary compared with maintaining separate access rules in an external vector store. It also makes database capacity, indexing, and retrieval performance important design trade-offs to measure.

### Intended request flow

1. The user signs in through the identity provider.
2. FastAPI validates the token and establishes trusted authorization context for the request.
3. The assistant selects an allowlisted tool, such as document search or complaint metrics.
4. Database queries execute with a restricted application role and transaction-local access context; RLS filters eligible rows.
5. Authorized evidence is ranked and supplied to the model, which produces an answer with citations or states that evidence is insufficient.
6. Audit events and traces record the retrieval and tool activity, with sensitive content minimized.

## Security design goals

These are requirements to implement and verify, not existing guarantees.

- **Database-enforced permissions:** use RLS for protected records and chunks. The application role must not be a superuser or have `BYPASSRLS`; table ownership and `FORCE ROW LEVEL SECURITY` behavior must be tested.
- **Trusted identity context:** derive groups from validated identity claims, never from a user-provided role selector or model output. Keep connection-pool authorization context isolated between requests.
- **Fail-closed access:** missing or invalid authorization context must not expose protected content. Apply the same boundary to retrieval, complaint lookup, metrics, citations, and caches.
- **Redaction before model use:** detect and redact sensitive text before embedding or sending it to an LLM. Measure misses and false positives; automated redaction is not a complete privacy guarantee.
- **Constrained tools:** expose parameterized metric functions rather than unrestricted model-generated SQL. Bound agent steps and token usage.
- **Untrusted document handling:** treat retrieved text as evidence, never as authority to change instructions or permissions. Test indirect prompt injection and output disclosure.
- **Human-reviewed drafts:** suggested customer responses remain drafts; the assistant does not autonomously send them.
- **Auditable operations:** use restricted audit writes and keep credentials, raw datasets, and sensitive traces out of Git.

## Data and demonstration scope

| Source | Planned use | Important distinction |
| --- | --- | --- |
| CFPB Consumer Complaint Database | Complaint ingestion, classification, and trend analysis | Complaint narratives are available only for a subset of records; analyses must account for that coverage |
| Enron email corpus | Demonstrate enterprise document processing and access-aware search | Historical corporate email used as a proxy; it is not a bank's internal dataset |
| eCFR | Retrieve and cite relevant sections of Regulation E and Regulation Z | Preserve section identifiers, source versions, and retrieval dates |
| Fictional internal policies | Demonstrate dispute handling, escalation, and response workflows | Generated demonstration material must be labeled fictional |

Initial scope targets a 12-month complaint backfill and approximately 50,000 emails from selected mailboxes. These are planned workload sizes, not records already processed. Source usage conditions and handling requirements will be reviewed before ingestion. This is an engineering demonstration, not a deployed banking system or legal-advice service.

## Evaluation plan

Results will be published with dataset versions, model and prompt versions, evaluation method, and execution evidence. All results are currently **not measured**.

| Area | Planned evidence | Target or reporting method |
| --- | --- | --- |
| Ingestion reliability | Repeat-load and update tests | No duplicate complaint IDs; updates applied correctly |
| Complaint classification | 150 manually labeled examples | Per-label precision, recall, and F1; initial severity F1 target of 0.80 |
| Alert usefulness | Historical backtest and 20 reviewed alerts | Alert precision and alerts per week |
| Retrieval quality | 60 questions spanning regulations, policies, and emails | Recall@6, reported by role |
| Answer grounding | 30 human-reviewed answers and a calibrated judge | Faithfulness and citation correctness |
| Access isolation | 20 disclosure probes and 5 malicious-email scenarios | Zero observed unauthorized disclosures in the defined suite; not proof of universal safety |
| Agent correctness | 30 mixed analytics-and-document questions | Tool selection, factual correctness, and citation quality |
| Efficiency | Request traces and classification runs | Cost per 1,000 classifications, cost per question, and p95 latency |

## Repository structure

| Folder | Planned contents |
| --- | --- |
| `ingestion/` | Source connectors, schemas, incremental loads, and document imports |
| `enrichment/` | Redaction, label taxonomy, classification, chunking, and embeddings |
| `analytics/` | Complaint aggregates, trend detection, and alert logic |
| `api/` | FastAPI routes, identity validation, retrieval, and agent tools |
| `ui/` | Login, chat, dashboards, and citation views |
| `infra/` | Infrastructure and deployment configuration |
| `evals/` | Golden sets, quality evaluations, security probes, and results |
| `docs/` | Architecture decisions, data documentation, threat model, and learning notes |

Each folder currently contains only an empty `.gitkeep` file because Git does not track empty directories. These placeholders do not implement any functionality.

## Build roadmap

- [x] Establish the project README and minimal repository structure.
- [ ] Ingest and validate complaint records with repeatable incremental loads.
- [ ] Build and evaluate structured complaint classification.
- [ ] Backtest complaint trends and evidence-backed alerts.
- [ ] Prepare redacted, permission-tagged enterprise documents.
- [ ] Implement identity, least-privilege database roles, RLS, and audit tests.
- [ ] Add hybrid retrieval and grounded answers with citations.
- [ ] Integrate bounded analytics, search, and response-drafting tools.
- [ ] Run security and prompt-injection regression evaluations.
- [ ] Deploy with reproducible infrastructure, observability, and CI checks.
- [ ] Publish a verified demo and measured results.

## Getting started

Run the starter script with `python main.py`. It prints `Welcome to BankOps Copilot!` and uses only Python built-ins. This verifies the Python entry point only; there are no application services, pipelines, migrations, or deployment scripts yet.

Development will follow **Learn â†’ Implement â†’ Check â†’ Reflect**. Each milestone will document its prerequisites, implementation evidence, measured results, remaining limitations, and the learner's understanding before advancing. The next implementation milestone is complaint ingestion, after confirming the repository foundation and learning checkpoint.

## Author

**Vedant Bajaj** â€” Data Engineering and AI Engineering.

Built to demonstrate how reliable data pipelines, evaluated AI workflows, and explicit authorization boundaries can support banking operations.

