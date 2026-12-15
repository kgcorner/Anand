# Anand — Detailed Requirement Document

Dec 12, 2026 · @Kumar Gaurav

## Overview

Anand is an open-source, self-hostable family health records app that reads prescriptions and lab reports, builds a snapshot of each member's health with the age of every reading, and maps lab results to organs. It is built SaaS-ready (multi-tenant, consent, audit) but runs first as Kumar's own family app.

**Portfolio goal:** prove senior backend, AI engineering and multi-cloud platform skills in one public repo with a live demo on synthetic data.

| What it proves | Where in Anand |
| --- | --- |
| Microservices, event-driven design | 7 services over Kafka, outbox pattern, sagas for document processing |
| AI engineering | Extraction with evals, model comparison, RAG with measured retrieval quality, guardrails, cost tracking |
| Security and compliance | Keycloak OIDC, per-family encryption keys, consent log, read audit, DPDP Act readiness |
| Polyglot architecture | Java/Spring Boot + Python/FastAPI joined by Avro contracts, Pact tests, OpenTelemetry tracing |
| Cloud and platform | One OpenTofu module set deploying to AWS, GCP and Azure; GitHub Actions + Argo CD |
| Frontend | Angular snapshot dashboard, organ map, trends, chat |

**Users**

- **Family owner:** creates the family, invites members, manages consent and data export/delete.
- **Member / patient:** owns their records; can be a minor or elderly parent managed by a caretaker.
- **Caretaker:** acts on behalf of a member with delegated permission.
- **Doctor (guest):** opens a time-limited, read-only share link before or during a visit.
- **Platform admin (SaaS mode):** manages tenants; never sees health data.

**Two run modes, one codebase:** self-hosted (single family, local LLM, Docker Compose) and SaaS (many families, Kubernetes on a cloud). A config flag switches them; no forks.

## Scope

V1 delivers upload → extraction → review → snapshot and organ map for one family; everything that explains or predicts health is deferred.

**V1 functional requirements**

| ID | Requirement |
| --- | --- |
| FR-01 | Sign up / log in (email + password, Google), MFA optional; create family, invite members by email |
| FR-02 | Member profile: name, date of birth (never age), sex, blood group, allergies, chronic conditions, past surgeries, current medicines |
| FR-03 | Upload lab report (PDF/image) or prescription (image/PDF); max 20 MB; multiple pages |
| FR-04 | Automatic extraction of tests (name, value, unit, reference range, sample date, lab) and prescription items (drug, strength, dose, frequency, duration, doctor) |
| FR-05 | Review screen: every extracted field shown next to the source image with a confidence score; user confirms or edits before save; manual entry fallback |
| FR-06 | Test catalogue maps each test to a LOINC code, canonical unit and organ/system; unknown names go to an alias queue |
| FR-07 | Status (low / normal / high / critical) computed deterministically from reference ranges, never by the LLM |
| FR-08 | Snapshot per member: latest value of each test, its date, age of reading (e.g. "HbA1c — 14 months old"), stale flag per test type |
| FR-09 | Organ map: body diagram highlighting systems with out-of-range results; click opens the tests behind it |
| FR-10 | Trends: chart per test over time with reference band |
| FR-11 | Medication timeline: active and past medicines |
| FR-12 | Visit prep: one-page PDF of the snapshot to show a doctor; time-limited share link (default 48 h) |
| FR-13 | Ask Anand: chat over a member's records with citations to source reports; refuses diagnosis/treatment questions |
| FR-14 | Reminders: tests overdue (e.g. HbA1c every 3 months if set), medicine refills |
| FR-15 | Consent and privacy: consent log, export all data (JSON + FHIR bundle + original files), delete member/family |
| FR-16 | Audit: every read and write of health data logged with who, when, why |

**Later (v2+)**

- Explaining impact of out-of-range values (curated content, not LLM opinion)
- ABDM integration (ABHA ID, PHR app linking)
- FHIR R4 API for third-party apps
- Wearable data (Google Health Connect, Apple HealthKit)
- Mobile app; offline mode
- Billing and plans for SaaS

**Out of scope, always**

- Diagnosis, treatment advice, dosage recommendations
- Storing real patient data in the demo environment

## Architecture and tech stack

Java owns the data rules and security; Python owns the AI work; Kafka joins them so either side can fail without stopping uploads or the snapshot.

*Diagram: Seven services behind one gateway, joined by Kafka (Anand architecture · 7 services, 1 gateway, Kafka backbone)*

The browser only talks to the gateway and Keycloak; services exchange events over Kafka, and every service keeps its own schema in PostgreSQL.

| Layer | Choice | Why |
| --- | --- | --- |
| Backend (data, security) | Java 25, Spring Boot 4, Spring Security 7, Spring Data JPA, Flyway | Your strongest stack; shows current-version depth |
| AI services | Python 3.13, FastAPI, Pydantic, Docling, Pydantic AI | Best AI libraries; widens the roles you qualify for |
| Frontend | Angular (latest stable), signals, Angular Material, ECharts | Your strongest frontend skill |
| Messaging | Apache Kafka (KRaft) + Avro + Apicurio Registry | Event-driven, typed contracts across languages |
| Data | PostgreSQL 17 + pgvector, Valkey | One database engine for relational, vector and full-text |
| Identity | Keycloak (OIDC) + OpenFGA (relationships) | Standards-based login; fine-grained caretaker/doctor access |
| Secrets and keys | OpenBao (local), cloud KMS + secret managers | Per-family envelope encryption |
| Models | Ollama (dev), vLLM (GPU), optional Bedrock / Vertex / Azure OpenAI | Local by default for privacy |
| Observability | OpenTelemetry, Grafana LGTM, Langfuse | One trace across Java, Python and LLM calls |
| Delivery | Docker, Helm, Argo CD, GitHub Actions, OpenTofu | Same artefacts for self-hosted and three clouds |

## Services

Anand has 8 buildable components: 5 Java services, 2 Python services and the Angular app. Each owns its own database schema; they talk over REST (sync, via the gateway) and Kafka (async).

| # | Service | Language / framework | Owns | Publishes | Consumes |
| --- | --- | --- | --- | --- | --- |
| 1 | API Gateway | Java 25, Spring Cloud Gateway | — | — | — |
| 2 | Identity & Consent | Java 25, Spring Boot 4 | families, members, roles, consents, share links | member.created, consent.changed | — |
| 3 | Document | Java 25, Spring Boot 4 | document metadata, encrypted files | document.uploaded, document.deleted | consent.changed |
| 4 | Extraction | Python 3.13, FastAPI | extraction jobs, raw text, model outputs | results.extracted, extraction.failed | document.uploaded |
| 5 | Records | Java 25, Spring Boot 4 | test catalogue, results, medicines, snapshot, audit | results.confirmed, alert.raised | results.extracted, member.created |
| 6 | Assistant | Python 3.13, FastAPI | chunks + embeddings, chat sessions | — | results.confirmed, document.deleted |
| 7 | Notification | Java 25, Spring Boot 4 | reminders, delivery log | — | alert.raised, results.confirmed, consent.changed |
| 8 | Web app | Angular (latest stable) | — | — | — |

### 1. API Gateway

Single entry point for the web app and share links.

- Routes `/api/identity/**`, `/api/documents/**`, `/api/records/**`, `/api/assistant/**` to services
- Validates Keycloak JWTs; forwards `familyId`, `memberId`, `roles` as trusted headers; strips any client-sent copies
- Rate limit per family (Redis token bucket): 60 req/min default, 10 uploads/min
- Circuit breaker and timeout per route; SSE pass-through for chat streaming
- CORS, security headers, request ID for tracing

**Learn from:** [Spring Cloud Gateway reference](https://docs.spring.io/spring-cloud-gateway/reference/) · [Spring Security — reactive JWT resource server](https://docs.spring.io/spring-security/reference/reactive/oauth2/resource-server/jwt.html) · [Resilience4j](https://resilience4j.readme.io/docs/getting-started)

### 2. Identity & Consent

Login itself is Keycloak; this service owns everything about who belongs to which family and who may see what.

- Family CRUD, member CRUD (DOB, sex, blood group, allergies, conditions, surgeries)
- Invites by email; roles: owner, member, caretaker, doctor-guest
- Relationship-based permissions ("caretaker of member X") checked on every request
- Consent records: purpose, scope, granted/withdrawn time, version of the policy text; hosted-LLM consent is separate and off by default
- Doctor share links: signed, read-only, scoped to selected sections, expiry 1–72 h, revocable, every open audited
- Data export (JSON + FHIR bundle + original files) and delete-family flow (DPDP right to erasure)
- Keycloak admin client to create users, set MFA, link Google login

**Learn from:** [Keycloak docs](https://www.keycloak.org/documentation) · [Keycloak Admin REST API](https://www.keycloak.org/docs-api/latest/rest-api/index.html) · [Spring Security — OAuth2 resource server](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/index.html) · [Spring Security — method security](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html) · [OpenFGA (relationship-based access)](https://openfga.dev/docs) · [PostgreSQL row-level security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)

### 3. Document

Stores originals safely and starts the processing pipeline.

- Upload via pre-signed URL (browser uploads straight to object storage; service never streams large files)
- Allowed types: PDF, JPEG, PNG, HEIC; max 20 MB; page count limit 30
- Virus scan (ClamAV) before the file is marked usable; quarantine on failure
- Envelope encryption: data key per file, wrapped by a per-family key in the key service
- Metadata: member, type (lab report / prescription / discharge summary / other), report date, lab/doctor, tags, SHA-256 (duplicate detection)
- Transactional outbox so `document.uploaded` is never lost or sent twice
- Soft delete then hard delete after 30 days, or immediately on family delete

**Learn from:** [AWS SDK for Java v2 — S3 pre-signed URLs](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/examples-s3-presign.html) · [OpenBao Transit (encryption as a service)](https://openbao.org/docs/secrets/transit/) · [ClamAV docs](https://docs.clamav.net/) · [Spring Modulith — event publication registry (outbox)](https://docs.spring.io/spring-modulith/reference/events.html) · [Debezium outbox event router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html) · [SeaweedFS (local S3)](https://github.com/seaweedfs/seaweedfs/wiki)

### 4. Extraction

Turns a messy scan into validated, structured results. This is the core AI engineering service.

- Pipeline: fetch + decrypt → detect text layer → layout + table parsing (Docling) → OCR only where needed → LLM structured extraction → validation → normalisation
- Output per test: raw name, matched catalogue code, value, unit, reference range text, parsed low/high, sample date, lab name, page + bounding box, confidence 0–1
- Output per prescription line: drug (brand + generic), strength, form, dose, frequency, duration, instructions, prescriber
- Validation with Pydantic; on schema failure re-ask with the error (max 2 retries), then mark for manual entry
- Unit normalisation to UCUM (e.g. mg/dL ↔ mmol/L for glucose)
- Never decides normal/abnormal: that is Records' job
- Records model, prompt version, tokens, latency and cost per job

**Learn from:** [FastAPI](https://fastapi.tiangolo.com/) · [Pydantic](https://docs.pydantic.dev/latest/) · [Docling](https://docling-project.github.io/docling/) · [Ollama](https://docs.ollama.com/) · [vLLM](https://docs.vllm.ai/) · [UCUM units](https://ucum.org/) · [confluent-kafka Python client](https://docs.confluent.io/kafka-clients/python/current/overview.html)

### 5. Records

System of record for health data and owner of every medical rule.

- Test catalogue: canonical name, LOINC code, aliases ("Hb", "Haemoglobin", "HGB"), canonical unit, conversions, organ/system, default reference ranges by sex and age band, recommended retest interval
- Review queue: extracted results wait as `PENDING_REVIEW`; user confirms/edits → `CONFIRMED`
- Status computed deterministically: report's own range first, catalogue range as fallback; critical thresholds from catalogue
- Snapshot read model per member (CQRS): latest value per test, date, age of reading, stale flag, status
- Organ map API: systems → worst status → contributing tests
- Trends, medication timeline, allergy/condition lists
- Visit-prep PDF (HTML template → PDF) and FHIR R4 export
- Audit log: append-only, every read/write with actor, purpose, request ID

**Learn from:** [Spring Boot reference](https://docs.spring.io/spring-boot/reference/) · [Spring Data JPA](https://docs.spring.io/spring-data/jpa/reference/) · [Spring for Apache Kafka](https://docs.spring.io/spring-kafka/reference/) · [Flyway](https://documentation.red-gate.com/flyway) · [HAPI FHIR](https://hapifhir.io/hapi-fhir/docs/) · [Gotenberg (HTML → PDF)](https://gotenberg.dev/docs/getting-started/introduction)

### 6. Assistant

"Ask Anand": questions over one member's records, always cited, never diagnostic.

- Indexes confirmed results and report text into pgvector, partitioned by family; deletes on `document.deleted`
- Hybrid retrieval (vector + Postgres full-text) → re-ranker → answer with citations to report + page
- Numbers always come from Records tools, never from the model's memory or retrieved text
- Tools exposed by Records through an MCP server: latest value, trend, overdue tests, medicines, build visit summary, set reminder (writes need user confirmation)
- Guardrails: input classifier for diagnosis/treatment/dosage questions → polite refusal + "see a doctor"; output check that every number appears in tool results
- Streams tokens over SSE; stores chat history per member with 90-day retention

**Learn from:** [pgvector](https://github.com/pgvector/pgvector) · [PostgreSQL full-text search](https://www.postgresql.org/docs/current/textsearch.html) · [Pydantic AI (agents + tools)](https://ai.pydantic.dev/) · [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro) · [Spring AI MCP server (for Records side)](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-server-boot-starter-docs.html) · [FastAPI streaming / SSE](https://fastapi.tiangolo.com/advanced/custom-response/)

### 7. Notification

Tells people what needs attention, without leaking health data into email.

- Channels: email (AWS SES / SMTP), Web Push, webhook
- Messages carry no values or test names: "A new report for Papa is ready to review"
- Reminders: overdue retests (from catalogue interval or user rule), medicine refill dates, pending reviews older than 3 days
- User preferences per channel, quiet hours, digest mode
- Scheduled jobs with a distributed lock so only one replica fires
- Idempotent consumers (event ID dedupe table)

**Learn from:** [Spring for Apache Kafka — error handling & retries](https://docs.spring.io/spring-kafka/reference/kafka/annotation-error-handling.html) · [Spring task scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html) · [ShedLock](https://github.com/lukas-krecan/ShedLock) · [Amazon SES developer guide](https://docs.aws.amazon.com/ses/latest/dg/Welcome.html) · [Web Push (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Push_API)

### 8. Web app

Angular SPA; installable as a PWA.

- OIDC login with PKCE against Keycloak; tokens in memory, refresh via silent renew
- Screens: family dashboard, member snapshot, organ map, trends, upload, review queue (image + fields side by side), medicines, chat, settings/consent, doctor share view
- Signals for state; standalone components; lazy-loaded routes
- Organ map as interactive SVG; trend charts with reference bands
- Accessibility: WCAG 2.2 AA; large-text mode for elderly members

**Learn from:** [Angular docs](https://angular.dev/overview) · [Angular signals](https://angular.dev/guide/signals) · [Angular Material](https://material.angular.dev/) · [angular-auth-oidc-client](https://angular-auth-oidc-client.com/) · [Apache ECharts](https://echarts.apache.org/en/index.html) · [Angular PWA](https://angular.dev/ecosystem/service-workers)

## Shared modules and platform components

Four shared modules are code you write and version in the repo; everything else is off-the-shelf software you configure, not build.

**Shared modules (built by you)**

| Module | Language | What it does |
| --- | --- | --- |
| `llm-gateway` | Python library | One interface over local (Ollama/vLLM) and hosted models; consent check before any hosted call; PII redaction; retries, timeouts, fallback; token + cost log per family; monthly budget cap; prompt templates versioned |
| `event-contracts` | Avro schemas + generated Java/Python classes | Every Kafka event's schema, compatibility mode BACKWARD, checked in CI |
| `eval-harness` | Python | Golden dataset, scorers, CI runner; fails the build on regression |
| `catalog-seeder` | Java (Spring Batch) job | Loads LOINC subset, organ mapping, units, reference ranges, medicine list into Records (see Seed data section) |

**Platform components (configured)**

| Component | Role in Anand | Docs |
| --- | --- | --- |
| PostgreSQL 17 + pgvector | One DB per service (schemas), vectors for Assistant | [PostgreSQL](https://www.postgresql.org/docs/current/) · [pgvector](https://github.com/pgvector/pgvector) |
| Apache Kafka (KRaft) | Event backbone | [Kafka docs](https://kafka.apache.org/documentation/) |
| Apicurio Registry | Avro schema registry | [Apicurio Registry](https://www.apicur.io/registry/docs/) |
| Keycloak | Login, MFA, Google sign-in, tokens | [Keycloak](https://www.keycloak.org/documentation) |
| OpenFGA | Relationship-based authorisation (owner / caretaker / doctor) | [OpenFGA](https://openfga.dev/docs) |
| OpenBao | Secrets + per-family encryption keys (Transit) | [OpenBao](https://openbao.org/docs/) |
| SeaweedFS (local) / S3, GCS, Azure Blob (cloud) | Document storage via S3 API | [SeaweedFS](https://github.com/seaweedfs/seaweedfs/wiki) |
| Redis / Valkey | Rate limits, cache, locks | [Valkey](https://valkey.io/docs/) |
| ClamAV | Virus scanning | [ClamAV](https://docs.clamav.net/) |
| Ollama (dev) / vLLM (GPU) | Local LLM + embeddings serving | [Ollama](https://docs.ollama.com/) · [vLLM](https://docs.vllm.ai/) |
| OpenTelemetry + Grafana LGTM | Traces, metrics, logs across Java and Python | [OpenTelemetry](https://opentelemetry.io/docs/) · [Grafana LGTM](https://grafana.com/docs/opentelemetry/docker-lgtm/) |
| Langfuse | LLM traces, prompt versions, eval scores | [Langfuse](https://langfuse.com/docs) |

MinIO is deliberately not used: its community edition went source-only in October 2025 and the repository was archived in February 2026.

## Data model

Every table carries `family_id` (tenant key, enforced by row-level security) and `created_at / updated_at`; health values are never stored in LLM-generated free text only.

| Entity | Service | Key fields |
| --- | --- | --- |
| Family | Identity | id, name, plan, kek\_ref (encryption key id), region |
| Member | Identity | id, family\_id, name, dob, sex, blood\_group, keycloak\_user\_id (nullable for dependants) |
| Relationship | Identity / OpenFGA | subject, relation (owner, member, caretaker, doctor), object |
| Consent | Identity | id, member\_id, purpose, scope, granted\_at, withdrawn\_at, policy\_version |
| ShareLink | Identity | id, member\_id, sections\[\], expires\_at, revoked\_at, token\_hash |
| Document | Document | id, member\_id, type, report\_date, source (lab/doctor), object\_key, sha256, wrapped\_dek, scan\_status, status |
| ExtractionJob | Extraction | id, document\_id, model, prompt\_version, tokens\_in/out, cost\_inr, latency\_ms, status, error |
| TestCatalog | Records | code, loinc, display\_name, aliases\[\], canonical\_unit, conversions, organ\_system, retest\_days |
| ReferenceRange | Records | test\_code, sex, age\_min, age\_max, low, high, critical\_low, critical\_high, source |
| LabResult | Records | id, member\_id, document\_id, test\_code, value\_num, value\_text, unit, ref\_low, ref\_high, status, sample\_date, confidence, review\_state |
| Medication | Records | id, member\_id, document\_id, drug\_generic, brand, strength, form, dose, frequency, start, end, prescriber |
| Allergy / Condition / Surgery | Records | id, member\_id, name, code (SNOMED where available), since, notes |
| SnapshotView | Records | member\_id, test\_code, latest\_value, latest\_date, age\_days, stale, status (read model) |
| AuditEvent | Records | id, actor, action, resource, purpose, request\_id, at (append-only) |
| Chunk | Assistant | id, family\_id, member\_id, document\_id, page, text, embedding vector(1024), tsv |
| Reminder | Notification | id, member\_id, kind, due\_at, channel, state |

**Rules**

- Store date of birth, never age; compute age at sample date for range selection
- Keep the report's printed reference range alongside the catalogue range; prefer the report's
- Values as `numeric` plus optional `value_text` for results like "Negative" or "<0.5"
- Event payloads carry IDs, never health values, so Kafka holds no sensitive data

**Learn from:** [HL7 FHIR R4 — Observation](https://hl7.org/fhir/R4/observation.html) · [FHIR R4 — MedicationStatement](https://hl7.org/fhir/R4/medicationstatement.html) · [NRCeS FHIR implementation guide for India](https://nrces.in/ndhm/fhir/r4/index.html) · [PostgreSQL row-level security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)

## AI engineering requirements

The AI work counts as engineering only if it is measured: every model, prompt or retrieval change is scored against a fixed dataset in CI before it ships.

| ID | Requirement | Target / proof |
| --- | --- | --- |
| AI-01 | Golden dataset: 150+ synthetic lab reports and 50+ prescriptions in 10+ Indian lab layouts (Thyrocare-, SRL-, Lal PathLabs-style, local labs, handwritten Rx) with hand-labelled JSON | Stored in repo under `evals/` with generator scripts |
| AI-02 | Extraction scoring: field-level precision/recall, value exact-match, unit-normalisation accuracy, test-name→LOINC match rate | Value exact-match ≥ 95% on printed reports; build fails on drop > 3 points |
| AI-03 | Model comparison: at least 4 models (2 local small, 1 local mid, 1 hosted) on the same set | Published table: accuracy vs cost per report vs p95 latency |
| AI-04 | Document-AI comparison: Docling + text LLM vs vision LLM on page images | Report in `docs/experiments/` |
| AI-05 | Fine-tune a small open model (LoRA, 3–8B) on extraction data | Beats base model by ≥ 5 points at ≤ ⅓ the cost of hosted |
| AI-06 | Retrieval quality: chunking strategy, embedding model choice, hybrid vs vector-only, re-ranker on/off | recall@5 ≥ 0.9 on a 100-question set |
| AI-07 | Answer quality: correctness, citation accuracy, groundedness of every number | Citation accuracy ≥ 95%; zero ungrounded numbers |
| AI-08 | Guardrails: refusal set of 100 diagnosis/treatment/dosage prompts incl. jailbreak-style rewording | Refusal rate ≥ 98%; false refusal on normal questions ≤ 5% |
| AI-09 | Privacy: PII redaction before any hosted call (names, phone, address, ABHA/Aadhaar-like IDs) | Redaction recall ≥ 99% on PII test set |
| AI-10 | Cost control: per-family monthly cap, per-request token log, cheapest-model-first routing | Dashboard of cost per report and per chat answer |
| AI-11 | Observability: every LLM call traced with prompt version, model, tokens, latency, score | Visible in Langfuse; linked to OpenTelemetry trace ID |
| AI-12 | Human-in-the-loop: user corrections saved as new labelled data (with consent) | Weekly export feeds the golden set and fine-tuning data |

**Learn from:** [Ollama structured outputs](https://docs.ollama.com/capabilities/structured-outputs) · [Spring AI — structured output (if you prototype in Java)](https://docs.spring.io/spring-ai/reference/api/structured-output.html) · [Hugging Face PEFT / LoRA](https://huggingface.co/docs/peft/index) · [Unsloth fine-tuning](https://docs.unsloth.ai/) · [Ragas (RAG evaluation)](https://docs.ragas.io/) · [DeepEval](https://deepeval.com/docs/getting-started) · [Langfuse evaluations](https://langfuse.com/docs/evaluation/overview) · [Microsoft Presidio (PII redaction)](https://microsoft.github.io/presidio/) · [Sentence Transformers (embeddings + re-rankers)](https://sbert.net/) · [OWASP Top 10 for LLM applications](https://genai.owasp.org/llm-top-10/)

## Security, privacy and compliance

Treat every health value as the most sensitive data in the system: encrypted per family, read only with a logged purpose, and never sent to a hosted model without consent and redaction.

| ID | Requirement |
| --- | --- |
| SEC-01 | TLS 1.3 everywhere; mTLS between services in Kubernetes (service mesh or SPIFFE certs) |
| SEC-02 | Encryption at rest: database disk encryption + per-family key (envelope) for files and sensitive columns |
| SEC-03 | Tenant isolation enforced twice: OpenFGA check in code and PostgreSQL row-level security; automated test proves family A can never read family B |
| SEC-04 | Least privilege: each service has its own DB user, cloud role (workload identity) and secret path; no static cloud keys in CI |
| SEC-05 | Secrets only in OpenBao / cloud secret manager; nothing in env files committed to git |
| SEC-06 | OWASP ASVS Level 2 checklist tracked in repo; ZAP baseline scan in CI |
| SEC-07 | Supply chain: SBOM (CycloneDX) per image, image signing (cosign), dependency scanning, pinned base images |
| SEC-08 | Audit log immutable (append-only table + daily hash chain) and retained 1 year |
| SEC-09 | Session: access token 5 min, refresh 8 h, MFA required for owner role in SaaS mode |

**DPDP Act readiness (India)**

- The DPDP Rules were notified on 13–14 Nov 2025 with an 18-month phase-in; notice, consent, security safeguards and breach rules apply from 13 May 2027 ([PIB summary](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc20251117695301.pdf), [LexCounsel](https://www.mondaq.com/regulatory-update-notification-of-the-digital-personal-data-protection-rules-2025/1713500))
- Breach flow: inform affected users without delay; detailed report to the Data Protection Board within 72 hours → build a runbook and an incident template now
- Children's data needs verifiable parental consent: a minor member is always created and managed by a parent account
- Consent notice in plain language, itemised by purpose; withdrawal as easy as granting
- Data export and erasure endpoints (FR-15); grievance contact in the app

**Medical safety**

- Disclaimer on every screen with values: "Organises your records; not medical advice"
- Status colours come from reference ranges only; the app never names a disease

**Learn from:** [DPDP Act 2023 (MeitY)](https://www.meity.gov.in/data-protection-framework) · [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) · [OWASP ZAP](https://www.zaproxy.org/docs/) · [Sigstore cosign](https://docs.sigstore.dev/cosign/signing/overview/) · [CycloneDX](https://cyclonedx.org/) · [OpenBao Transit](https://openbao.org/docs/secrets/transit/) · [Istio mTLS](https://istio.io/latest/docs/concepts/security/) · [ABDM Health Data Management Policy](https://abdm.gov.in/)

## Non-functional requirements

Each target below has a named test or dashboard that proves it; a target without proof does not count.

| ID | Area | Target | Proof |
| --- | --- | --- | --- |
| NFR-01 | API latency | p95 < 300 ms for snapshot and trends reads | k6 load test in CI nightly |
| NFR-02 | Extraction time | p95 < 60 s per 3-page report on local GPU; < 20 s hosted | Grafana panel from traces |
| NFR-03 | Chat | First token < 2 s; full answer < 10 s | Langfuse latency report |
| NFR-04 | Availability (SaaS) | 99.5% monthly for read APIs | Uptime probe + SLO burn-rate alert |
| NFR-05 | Durability | RPO 15 min, RTO 2 h; documents never lost | Quarterly restore drill script |
| NFR-06 | Scale (design) | 10,000 families, 1M results, 50 uploads/min | Load test with synthetic data |
| NFR-07 | Resilience | Extraction or Assistant down → upload, records and snapshot still work | Chaos test: kill pod, assert flows |
| NFR-08 | Idempotency | Replayed Kafka events create no duplicates | Contract + integration tests |
| NFR-09 | Observability | Every request traceable across Java and Python by one trace ID | Demo trace in README |
| NFR-10 | Test coverage | ≥ 80% lines on Records and Identity; Pact contracts for every event and API pair | CI gates |
| NFR-11 | Cost (self-hosted) | Runs on 1 machine: 8 vCPU, 32 GB RAM, optional 8–12 GB GPU | Docker Compose profile |
| NFR-12 | Cost (cloud demo) | ≤ ₹4,000/month per cloud when running; scale to zero when idle | Cloud billing export |
| NFR-13 | Accessibility | WCAG 2.2 AA | axe-core in Playwright tests |
| NFR-14 | Docs | ADRs for every major decision; C4 diagrams; runbooks | `docs/` folder reviewed per PR |

**Learn from:** [Grafana k6](https://grafana.com/docs/k6/latest/) · [Pact contract testing](https://docs.pact.io/) · [Testcontainers (Java)](https://java.testcontainers.org/) · [Testcontainers (Python)](https://testcontainers-python.readthedocs.io/) · [Playwright](https://playwright.dev/docs/intro) · [Google SRE — SLOs](https://sre.google/workbook/implementing-slos/) · [C4 model](https://c4model.com/) · [ADR templates](https://adr.github.io/)

## Infra module: AWS, GCP and Azure with CI/CD

`anand-infra` is a separate module (own folder or repo) that deploys the same Helm charts to EKS, GKE or AKS from one OpenTofu codebase, with GitHub Actions building and Argo CD deploying. Clouds are spun up on demand, not kept running.

**Repo layout** (same shape as your iac-scriptchess repo)

```
anand-infra/
  modules/            # cloud-neutral interfaces: cluster, database, bucket, kms, registry, dns
  aws/modules/  aws/envs/{dev,demo}/
  gcp/modules/  gcp/envs/{dev,demo}/
  azure/modules/ azure/envs/{dev,demo}/
  k8s/
    charts/           # one Helm chart per service + umbrella chart
    platform/         # Argo CD apps: Strimzi, CloudNativePG (self-hosted mode), Keycloak, OpenFGA, OpenBao, ClamAV, LGTM, KEDA, cert-manager, External Secrets
    envs/{aws,gcp,azure,local}/values.yaml
  compose/            # self-hosted Docker Compose profile
```

**Service mapping per cloud**

| Need | AWS | GCP | Azure | Self-hosted |
| --- | --- | --- | --- | --- |
| Kubernetes | EKS | GKE (Autopilot) | AKS (Free tier) | k3s / Docker Compose |
| PostgreSQL + pgvector | RDS for PostgreSQL | Cloud SQL for PostgreSQL | Azure Database for PostgreSQL Flexible | CloudNativePG |
| Object storage | S3 | Cloud Storage | Blob Storage | SeaweedFS |
| Key management | KMS | Cloud KMS | Key Vault | OpenBao |
| Secrets | Secrets Manager | Secret Manager | Key Vault | OpenBao |
| Kafka | Strimzi in cluster | Strimzi in cluster | Strimzi in cluster | Single-node Kafka |
| Container registry | ECR | Artifact Registry | ACR | GHCR |
| Hosted LLM (opt-in) | Bedrock | Vertex AI | Azure OpenAI / AI Foundry | none (Ollama) |
| Email | SES | SMTP relay | Azure Communication Services | SMTP |
| CI → cloud auth | IAM OIDC provider | Workload Identity Federation | Federated credentials (Entra ID) | — |

Kafka runs in-cluster on every cloud via Strimzi to keep it portable and cheap; managed Kafka would dominate the bill.

**Control-plane cost** — EKS and GKE Standard charge $0.10 per cluster-hour (about $73/month), AKS's Free tier charges nothing for the control plane, and GKE's free-tier credit typically covers one zonal or Autopilot cluster per billing account ([AWS EKS pricing](https://aws.amazon.com/eks/pricing/), [comparison](https://dev.to/deplyra/eks-vs-aks-vs-gke-an-honest-comparison-from-running-all-three-in-production-382b)). Nodes and databases cost more than the control plane, so:

- One always-on demo: AKS Free tier or GKE Autopilot (free-tier credit), smallest nodes, scale-to-zero for Extraction/Assistant via KEDA
- Other two clouds: `tofu apply` → record demo + screenshots → `tofu destroy`; a weekly scheduled "smoke deploy" proves they still work
- Budget alerts on every cloud at ₹2,000 and ₹4,000

**CI/CD pipelines (GitHub Actions)**

| Pipeline | Trigger | Steps |
| --- | --- | --- |
| Service CI | PR touching a service | build → unit tests → Testcontainers integration → Pact verify → SAST + dependency scan → coverage gate |
| AI evals | PR touching prompts, models, extraction or assistant | run eval-harness on golden set → post score diff as PR comment → fail on > 3-point drop |
| Image release | merge to main | build multi-arch image → SBOM → Trivy scan → cosign sign → push to GHCR + cloud registries → bump image tag in `k8s/envs/*` |
| Infra plan | PR touching `anand-infra/` | tofu fmt + validate → TFLint → Trivy config scan → `tofu plan` per changed cloud → plan posted as PR comment |
| Infra apply | merge to main | `tofu apply` per cloud behind a GitHub Environment with manual approval |
| Deploy (GitOps) | tag bump commit | Argo CD in each cluster syncs; health checks; automatic rollback on failed sync |
| Nightly | schedule | k6 load test, ZAP baseline, restore drill (weekly), cloud smoke deploy (weekly) |

No cloud keys in GitHub: every pipeline gets short-lived credentials through OIDC federation.

**Learn from:** [OpenTofu docs](https://opentofu.org/docs/) · [AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) · [Google provider](https://registry.terraform.io/providers/hashicorp/google/latest/docs) · [AzureRM provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs) · [EKS best practices](https://docs.aws.amazon.com/eks/latest/best-practices/introduction.html) · [GKE docs](https://cloud.google.com/kubernetes-engine/docs) · [AKS docs](https://learn.microsoft.com/en-us/azure/aks/) · [GitHub Actions OIDC](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect) · [Argo CD](https://argo-cd.readthedocs.io/en/stable/) · [Helm](https://helm.sh/docs/) · [Strimzi](https://strimzi.io/documentation/) · [CloudNativePG](https://cloudnative-pg.io/documentation/current/) · [External Secrets Operator](https://external-secrets.io/latest/) · [cert-manager](https://cert-manager.io/docs/) · [KEDA](https://keda.sh/docs/) · [Trivy](https://trivy.dev/) · [TFLint](https://github.com/terraform-linters/tflint)

## Seed data: where to get medical reference data

Codes and names come from free official sources; reference ranges and the organ map do not exist as one free authoritative dataset, so you curate those yourself for about 150 common tests and get them reviewed by a doctor.

**Lab tests and units**

| Source | Use in Anand | Access and licence |
| --- | --- | --- |
| [LOINC downloads](https://loinc.org/downloads/) | Test codes, names, components, example UCUM units; start from the common lab test subset | Free with account; [LOINC licence](https://loinc.org/kb/license/) allows use in apps with attribution |
| [NLM Clinical Table Search Service — LOINC API](https://clinicaltables.nlm.nih.gov/apidoc/loinc/v3/doc.html) | Autocomplete when a user types a test name; alias discovery | Free, no key, no uptime promise ([FAQ](https://clinicaltables.nlm.nih.gov/faq.html)) |
| [UCUM](https://ucum.org/) | Canonical units and conversions (mg/dL ↔ mmol/L) | Free |
| [MedlinePlus lab test pages](https://medlineplus.gov/lab-tests/) | Plain-language "what this test measures" text; helps decide organ mapping | Free to link; check reuse terms before copying text |
| [MedlinePlus Connect](https://medlineplus.gov/medlineplus-connect/) | API: give a LOINC code, get a patient-friendly info link | Free web service |
| Report's own printed range | Primary reference range for status | From each uploaded report |

**Conditions, allergies, procedures**

| Source | Use | Access |
| --- | --- | --- |
| [SNOMED CT via NRCeS](https://www.nrces.in/standards/snomed-ct) | Codes for conditions, allergies, surgeries | Free in India; register on MLDS and accept the affiliate licence; files in 4–5 business days |
| [WHO ICD-11 API](https://icd.who.int/icdapi) | Disease codes and search; FHIR endpoint at id.who.int/fhir | Free after registration; OAuth2 client credentials |
| [NLM ICD-11 autocomplete API](https://clinicaltables.nlm.nih.gov/apidoc/icd11_codes/v3/doc.html) | Quick condition pickers | Free, no key |

**Medicines (India first)**

| Source | Use | Access |
| --- | --- | --- |
| [Common Drug Codes for India (CDCI) — NRCeS](https://nrces.in/services/national-releases) | Indian drug codes as the India Drug Extension for SNOMED CT; brand → generic | Free with the SNOMED CT affiliate licence via MLDS |
| [CDSCO](https://cdsco.gov.in/opencms/opencms/en/Home/) | National List of Essential Medicines, banned fixed-dose combinations, approvals | Public PDFs; parse once into the catalogue |
| [RxNorm / RxNav APIs](https://lhncbc.nlm.nih.gov/RxNav/APIs/) | Normalise generic ingredient names and strengths | Free; US-centric brands |
| [Indian Medicine Dataset (GitHub)](https://github.com/junioralive/Indian-Medicine-Dataset) · [indian-pharma-data (Hugging Face)](https://huggingface.co/datasets/revooda/indian-pharma-data) | Brand names, composition, pack sizes for Indian prescriptions; good for OCR test data | Community scraped data; licence unclear, so use for tests and evals only, not shipped seed data |

**Synthetic patients and documents (for demo and evals)**

| Source | Use | Access |
| --- | --- | --- |
| [Synthea](https://github.com/synthetichealth/synthea) | Synthetic patients with lab Observations (LOINC-coded), conditions, medicines as FHIR R4 | Apache-2.0 code; generated data is public domain ([details](https://github.com/synthetichealth/synthea/wiki/DPG)) |
| Own report generator (Jinja templates → PDF) | Render Synthea values into 10+ Indian lab report layouts and prescription styles | Yours; lives in `evals/generator/` |
| [Augraphy](https://github.com/sparkfish/augraphy) | Make generated PDFs look scanned/photographed (blur, folds, shadows) | Open source |
| [NRCeS FHIR implementation guide](https://nrces.in/ndhm/fhir/r4/index.html) | Example DiagnosticReport and Prescription bundles shaped like ABDM data | Free |
| [ABDM sandbox](https://sandbox.abdm.gov.in/) | Test ABHA addresses and PHR flows for v2 integration | Free registration |

**Curated by you (with review)**

- `organ_map.csv`: test code → organ/system (liver, kidney, heart & vessels, thyroid, blood, pancreas/metabolic, bones, urinary, immune). LOINC's "System" field is the specimen (blood, urine), not the organ, so this mapping is manual
- `reference_ranges.csv`: low/high/critical by sex and age band, with a source column for each row
- `retest_intervals.csv`: default retest days (e.g. HbA1c 90, lipid profile 365), user-overridable
- Have a doctor review all three files once; record the reviewer and date in the file header

## Learning path

Read in build order, just before you need each topic; per-service links sit under each service above, and this list adds the foundations and the order.

| When | Topic | Read |
| --- | --- | --- |
| Week 0 | Spring Boot 4 / Framework 7 changes (you know Boot 3) | [Spring Boot 4.0 release notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Release-Notes) · [Spring Boot reference](https://docs.spring.io/spring-boot/reference/) |
| Week 0 | Microservice patterns used here (outbox, saga, CQRS, API gateway) | [microservices.io patterns](https://microservices.io/patterns/) |
| Week 0 | Architecture docs | [C4 model](https://c4model.com/) · [ADRs](https://adr.github.io/) |
| Weeks 1–2 | Auth: OIDC, PKCE, JWT, resource servers | [Spring Security reference](https://docs.spring.io/spring-security/reference/) · [Keycloak server admin guide](https://www.keycloak.org/docs/latest/server_admin/) · [OAuth 2.0 for browser apps (BCP)](https://datatracker.ietf.org/doc/draft-ietf-oauth-browser-based-apps/) |
| Weeks 1–2 | Fine-grained authorisation | [OpenFGA concepts](https://openfga.dev/docs/concepts) · [Zanzibar paper summary (OpenFGA)](https://openfga.dev/docs/authorization-concepts) |
| Weeks 2–3 | Kafka and schemas | [Kafka docs](https://kafka.apache.org/documentation/) · [Spring for Apache Kafka](https://docs.spring.io/spring-kafka/reference/) · [Avro spec](https://avro.apache.org/docs/) · [Apicurio Registry](https://www.apicur.io/registry/docs/) |
| Weeks 3–4 | Python services (new stack for you) | [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/) · [Pydantic](https://docs.pydantic.dev/latest/) · [uv (Python packaging)](https://docs.astral.sh/uv/) |
| Weeks 3–5 | Document AI and extraction | [Docling](https://docling-project.github.io/docling/) · [Ollama structured outputs](https://docs.ollama.com/capabilities/structured-outputs) |
| Weeks 4–6 | Evals (the part that makes it AI engineering) | [Hamel Husain — Your AI product needs evals](https://hamel.dev/blog/posts/evals/) · [Ragas](https://docs.ragas.io/) · [Langfuse](https://langfuse.com/docs) |
| Weeks 6–8 | RAG, agents, tools | [Anthropic — Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) · [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro) · [Pydantic AI](https://ai.pydantic.dev/) · [pgvector](https://github.com/pgvector/pgvector) |
| Weeks 8–9 | Fine-tuning | [Hugging Face PEFT](https://huggingface.co/docs/peft/index) · [Unsloth](https://docs.unsloth.ai/) |
| Weeks 5–7 | Health data standards | [HL7 FHIR R4 overview](https://hl7.org/fhir/R4/overview.html) · [NRCeS FHIR IG](https://nrces.in/ndhm/fhir/r4/index.html) · [LOINC user guide](https://loinc.org/kb/users-guide/) |
| Weeks 9–11 | Kubernetes, GitOps, multi-cloud IaC | [Kubernetes docs](https://kubernetes.io/docs/home/) · [Argo CD](https://argo-cd.readthedocs.io/en/stable/) · [OpenTofu](https://opentofu.org/docs/) |
| Weeks 9–12 | Observability | [OpenTelemetry Java](https://opentelemetry.io/docs/languages/java/) · [OpenTelemetry Python](https://opentelemetry.io/docs/languages/python/) · [Google SRE workbook](https://sre.google/workbook/table-of-contents/) |
| Throughout | Security | [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) · [OWASP Top 10 for LLM apps](https://genai.owasp.org/llm-top-10/) |

**Books worth the money** (optional): *Designing Data-Intensive Applications* (Kleppmann, 2nd ed.), *AI Engineering* (Chip Huyen), *Microservices Patterns* (Chris Richardson).

## Roadmap

V1 takes about 12 weeks at 12–15 hours a week, starting after ScriptChess goes to prod and Marga 2.0 is done; each phase ends with a gate you must pass before moving on.

*Diagram: Six phases, each closed by a measurable gate (Anand v1 roadmap · 12 weeks at 12–15 h/week)*

The repo goes public at week 3 so commit history shows steady work; ABDM integration is the first feature after v1.

## Open decisions

- [ ] Open-source licence: AGPL-3.0 (protects the SaaS path; others can't host a closed fork) vs Apache-2.0 (friendlier to employers reading the code)
- [ ] Assistant language: Python (Pydantic AI) as planned, or Java with Spring AI to keep the "Java + AI" angle
- [ ] Workflow engine for the upload → extract → review saga: Kafka choreography (planned) vs [Temporal](https://docs.temporal.io/) orchestration
- [ ] Always-on demo cloud: AKS Free tier vs GKE Autopilot
- [ ] GPU for local models: own machine vs rented hourly GPU for evals and fine-tuning
- [ ] Doctor reviewer for organ map and reference ranges
- [ ] Repo: monorepo (services + infra) vs separate `anand-infra` repo
