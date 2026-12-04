# Tax Exemption Agents: architecture and demo

Two cooperating AI agents on Azure. The **eligibility agent** decides whether a purchase qualifies for a US state sales-tax exemption. The **certificate agent** then prepares the official state exemption certificate.

The business works in a SharePoint tracker list. Logic Apps bridge each row to the agents, which run on Azure Container Apps and use Azure OpenAI with retrieval over official state tax guidance. A React review console shows every step of every run.

This repository holds a sanitized summary of the system: diagrams, a design write-up and a demo video. It contains **no source code and no client data**. Names of resources, environments, people and client systems are generalized. The video was recorded on a local build using synthetic requests, plants, vendors and purchase orders, with replayed model responses.

## Demo video

[`video/exemption-agents-demo.mp4`](video/exemption-agents-demo.mp4) (about 3 minutes). It shows:

1. the Azure components and the end-to-end flow;
2. a live run: a tracker row is submitted, the eligibility agent decides it, and the hand-off triggers the certificate agent automatically;
3. the nine eligibility steps one by one: PO lookup, intake, location, AI fact extraction, retrieval, rule application, AI draft (skipped when a rule decides), and the final outcome;
4. the certificate agent's gate, its decisions, and the filled official state form;
5. the AI-draft path, which produces an unsigned draft for review, and a not-eligible request, where no hand-off happens.

![Sample certificate generated from synthetic data](video/sample-certificate-synthetic.png)

## Architecture

The full write-up with all diagrams is in [`exemption-agents-architecture.html`](exemption-agents-architecture.html) and [`exemption-agents-architecture.pdf`](exemption-agents-architecture.pdf).

### Azure components
![Azure components](diagrams/1-azure-components.png)

### High-level design: end-to-end flow
![End-to-end flow](diagrams/2-hld-end-to-end.png)

### How one agent triggers the other
![Agent hand-off sequence](diagrams/3-agent-handoff-sequence.png)

### Low-level design: eligibility agent (9 steps)
![Eligibility agent](diagrams/4-lld-eligibility-agent.png)

### Low-level design: certificate agent (7 steps)
![Certificate agent](diagrams/5-lld-certificate-agent.png)

### Low-level design: feedback and re-run loop
![Feedback loop](diagrams/6-lld-feedback-loop.png)

## Key design decisions

- **The AI reads and drafts; code decides.** The model extracts structured facts using controlled values only. Approved rules then make the decision. An AI draft is used only when no rule applies, and it must cite the official passages it relied on.
- **Asynchronous, auditable hand-off.** The agents never call each other. An eligible result sets a status column on the tracker row, and the certificate bridge picks it up. Either agent can be re-run, paused or replaced on its own.
- **The certificate agent trusts only stored runs.** It reads the stored eligibility run record, never the editable row. It never signs a certificate whose decision was inferred, was shaped by feedback, or has validation errors.
- **Traceability.** Every run is stored as a replayable JSON record with each step, its inputs, its citations (source, locator, retrieval time and content hash) and its timings.
- **Human in the loop.** Reviewers can give feedback on a single row or globally, and it is applied with clear precedence. Both agents can be re-run in one click.
- **Private by default.** Apps use internal ingress. Every data service is reached through a private endpoint. Access uses one managed identity with least-privilege Entra roles, and no keys are stored.

## Tech stack

| Layer | Technology |
|---|---|
| Agents | Python 3.12, FastAPI, Pydantic, PyMuPDF |
| AI | Azure OpenAI (AI Foundry) with gpt-4.1-mini, structured JSON outputs, retry with backoff |
| Retrieval | Curated rule set plus an official guidance library, BM25 retrieval with verbatim citations (Azure AI Search planned for scale) |
| UI | React and Vite, served by hardened nginx |
| Orchestration | Logic Apps Standard, with a SharePoint Online list as the work queue |
| Data | Blob and Table Storage, Databricks SQL (read-only), Key Vault |
| Platform | Azure Container Apps, managed identity, VNet with private endpoints, Bicep |
| Delivery | GitHub Actions: flake8, pytest (200+ tests), Vitest, container image scanning, OIDC deployment |
