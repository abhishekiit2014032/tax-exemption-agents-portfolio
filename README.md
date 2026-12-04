# Tax Exemption Agents: architecture and demo

Two cooperating AI agents on Azure. The **eligibility agent** decides whether a purchase qualifies for a US state sales-tax exemption. The **certificate agent** then prepares the official state exemption certificate.

The business works in a SharePoint tracker list. Logic Apps bridge each row to the agents, which run on Azure Container Apps and use Azure OpenAI with retrieval over official state tax guidance. A React review console shows every step of every run.

This repository holds a sanitized summary of the system: diagrams, a design write-up and a demo video. It contains **no source code and no client data**. Names of resources, environments, people and client systems are generalized. The video was recorded on a local build using synthetic requests, plants, vendors and purchase orders, with replayed model responses.

## Demo video

Press play below (3 min 10 s, narrated, with subtitles). Turn the sound on.

https://github.com/user-attachments/assets/c7525206-d51f-44c2-ad25-82f0420a3ab9

Also on the web page: **[abhishekiit2014032.github.io/tax-exemption-agents-portfolio](https://abhishekiit2014032.github.io/tax-exemption-agents-portfolio/)**. Full-resolution file: [`video/exemption-agents-demo.mp4`](video/exemption-agents-demo.mp4).

It is a live screen recording of the real app running locally:

1. a short tour of the Azure components and the agent hand-off;
2. **live:** a reviewer sets a tracker row to *Requested*; the bridge picks it up, and the integration activity panel streams every agent step as it runs;
3. the result is **Eligible**, so the hand-off fires on its own: the certificate agent runs and attaches the filled official state form to the row;
4. the run opened in the review console: the AI fact extraction, the retrieved official passages, and the rule that decided;
5. two more requests run in parallel. One goes down the AI-draft path (*Likely Eligible*, unsigned draft for review). The other is office use (*Not Eligible*), so no certificate is requested.

![Live hand-off: tracker list and integration activity](video/live-handoff.png)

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
