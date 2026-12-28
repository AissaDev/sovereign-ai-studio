# Sovereign AI Studio

<p align="center">
  <strong>A local-first factory for building, adapting, evaluating and deploying specialized AI.</strong>
</p>

<p align="center">
  <em>Bring your models. Bring your data. Keep control of your AI.</em>
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: AGPL v3" src="https://img.shields.io/badge/License-AGPL--3.0-blue.svg"></a>
  <img alt="Status" src="https://img.shields.io/badge/status-early%20development-orange">
  <img alt="Architecture" src="https://img.shields.io/badge/architecture-modular-informational">
  <img alt="Local first" src="https://img.shields.io/badge/local--first-designed-success">
</p>

---

## Vision

**Sovereign AI Studio** is an open-source project aiming to make the creation and improvement of specialized AI systems accessible through one guided, industrial-grade workspace.

It is designed for individuals, developers, professionals and organizations that want to work with their own datasets, existing models and business knowledge while retaining control over their infrastructure and data flows.

The platform aims to cover the lifecycle from raw data to a tested, versioned and deployable AI solution:

1. Connect an existing model or import a dataset.
2. Inspect, prepare and validate data.
3. Choose an appropriate strategy: RAG, fine-tuning, classical machine learning or a hybrid approach.
4. Use local or explicitly authorized AI agents to assist with preparation and evaluation.
5. Monitor experiments, compare results and validate quality.
6. Package, export and deploy the resulting solution in a controlled environment.

> **Important:** this repository is in its early development phase. The capabilities described in this README express the project vision and roadmap; they are not claims that all features are already implemented.

## Product overview

Sovereign AI Studio is intended to provide a set of connected workspaces:

| Workspace | Purpose |
|---|---|
| **Dashboard** | Projects, active jobs, hardware utilization, experiment status and key metrics. |
| **Model Hub** | Register, inspect, version and connect local or approved remote models and inference runtimes. |
| **Data Studio** | Import, profile, clean, validate, anonymize where appropriate and version datasets. |
| **Knowledge Studio** | Manage documents, knowledge sources, embeddings, vector indexes and RAG pipelines. |
| **Training Studio** | Configure, launch and monitor supported ML and LLM training or fine-tuning jobs. |
| **Agent Studio** | Configure assistants for planning, data preparation, synthetic data generation and evaluation. |
| **Evaluation Lab** | Run reproducible benchmarks, compare versions and collect human feedback. |
| **Deploy & Export** | Package, version and deploy approved models and AI applications. |
| **Security & Governance** | Manage identities, permissions, secrets, audit trails and outbound data policies. |

### Illustrative product workflow

```mermaid
flowchart TD
    A["User defines an objective"] --> B["Connect a model and/or import data"]
    B --> C["Profile, prepare and validate data"]
    C --> D["AI advisor proposes a strategy"]
    D --> E{"User approval"}
    E -->|Revise| D
    E -->|Approve| F["Run RAG, ML training or fine-tuning"]
    F --> G["Evaluate against task-specific tests"]
    G --> H{"Quality accepted?"}
    H -->|No| D
    H -->|Yes| I["Version, package and deploy"]
```

## Choosing the right AI strategy

Not every dataset should be used to fine-tune a language model. The platform is designed to guide users toward an appropriate technique:

- **Retrieval-Augmented Generation (RAG):** ground model responses in private, updateable documents and knowledge sources without changing model weights.
- **Fine-tuning:** adapt the behavior of a compatible pretrained model using curated examples, with methods such as LoRA or QLoRA where supported.
- **Classical machine learning:** train task-specific models for structured-data problems such as classification, regression or forecasting.
- **Hybrid AI applications:** combine LLMs, retrieval, specialized models, tools and controlled agent workflows.

The choice should be based on the task, data quality, evaluation requirements, compute resources and privacy constraints.

## Local-first and data sovereignty

The project is designed around the following principles:

- **Local-first operation:** essential workflows should not require a cloud provider.
- **Explicit external connections:** remote model providers must be configured intentionally.
- **Controlled data flows:** users and administrators should be able to understand and govern what data leaves their environment.
- **Human authorization:** agents may analyze and propose actions; sensitive, destructive or costly operations should require explicit approval.
- **Traceability:** datasets, configurations, runs, metrics and model artifacts should be versioned and auditable.
- **Security by design:** secrets, access control, isolation and retention policies are first-class concerns.

Anonymization can reduce privacy risks, but it does not guarantee that re-identification is impossible. Production deployments must assess their own legal and security obligations.

## Target architecture

The initial architecture separates application orchestration from AI execution.

```text
┌─────────────────────────────────────────────────────────────┐
│                  React + TypeScript frontend                │
│ Dashboard · Models · Data · Knowledge · Training · Agents    │
└──────────────────────────────┬──────────────────────────────┘
                               │ REST · SSE · WebSocket
┌──────────────────────────────▼──────────────────────────────┐
│               Spring Boot modular control plane             │
│ Projects · Identity · Registry · Jobs · Governance · Audit  │
└──────────────────────────────┬──────────────────────────────┘
                               │ Internal API · Events · Queue
┌──────────────────────────────▼──────────────────────────────┐
│                       Python AI Engine                      │
│ Data pipelines · RAG · Fine-tuning · ML · Evaluation         │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│ PostgreSQL · Qdrant · Artifact storage · RabbitMQ            │
│ Local inference runtimes · ML frameworks · CPU / GPU         │
└─────────────────────────────────────────────────────────────┘
```

### Initial technology direction

| Layer | Planned technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| Application backend | Java, Spring Boot, Maven multi-module |
| AI execution | Python, PyTorch, Hugging Face Transformers, PEFT |
| RAG and retrieval | Qdrant, modular embedding and retrieval adapters |
| Metadata | PostgreSQL, Flyway |
| Artifact storage | Local filesystem initially; S3-compatible storage where needed |
| Asynchronous jobs | RabbitMQ |
| Local inference | Ollama, llama.cpp and/or vLLM integrations |
| Packaging | Docker and Docker Compose |

Technology choices will be validated against compatibility, hardware requirements, licensing and operational constraints before implementation.

## Repository structure

The repository will evolve incrementally toward this structure:

```text
sovereign-ai-studio/
├── frontend/          # React user interface
├── backend/           # Spring Boot modular control plane
├── ai-engine/         # Python AI and ML execution engine
├── infrastructure/    # Local services and container definitions
├── docs/              # Architecture decisions and developer guides
├── .editorconfig
├── .gitignore
├── LICENSE
└── README.md
```

Directories and modules will be added when their implementation is ready; the target layout does not imply that they already exist.

## Roadmap

### Foundation
- [ ] Repository conventions, contribution guidance and architecture decisions
- [ ] Spring Boot modular backend skeleton
- [ ] React + TypeScript frontend skeleton and design system
- [ ] Python AI Engine skeleton and internal API contract
- [ ] Local development environment with Docker Compose

### First functional vertical slice
- [ ] Create and manage workspaces and projects
- [ ] Register a local model runtime
- [ ] Import and inspect documents or a dataset
- [ ] Build a local RAG knowledge base
- [ ] Chat with a model using retrieved context
- [ ] Run a small reproducible evaluation
- [ ] Track job status, logs and artifacts

### Model Factory
- [ ] Dataset preparation and validation pipelines
- [ ] Classical ML training workflows
- [ ] Supported LLM fine-tuning workflows
- [ ] Experiment comparison and model versioning
- [ ] Export and local deployment

### Agent-assisted workflows
- [ ] AI planning assistant
- [ ] Data preparation and quality agents
- [ ] Evaluation and improvement recommendations
- [ ] Human approval and audit for sensitive actions

## Development status

**Status: early development.** The repository is being initialized. The first priority is a small, working vertical slice with automated tests and reproducible local setup. Features will be marked complete only when implemented, tested and documented.

## Contributing

Contributions and technical discussions are welcome. Please open an issue before making substantial changes so that the scope and design can be discussed.

Before contributing:

- Never commit credentials, API keys, private datasets or personal information.
- Use synthetic or explicitly authorized sample data in tests and examples.
- Document new external integrations and their data flows.
- Include automated tests for new behavior.
- Follow the repository's coding conventions and update relevant documentation.

By submitting a contribution, you agree that it is provided under the repository's **GNU Affero General Public License v3.0 (AGPL-3.0)**. If a separate contributor agreement is introduced in the future, it will be published explicitly and will apply prospectively according to its terms.

## License and intellectual property

The source code in this repository is licensed under the **GNU Affero General Public License, version 3.0 only**. See [LICENSE](LICENSE).

AGPL-3.0 is a strong copyleft open-source license. It permits commercial use, modification and distribution subject to its conditions. In particular, section 13 addresses source-code availability for users interacting remotely with a modified version over a network.

Open-source licensing does **not** grant rights to use project trademarks, logos or branding. The project name and original visual identity are separate from the software license. No trademark license is granted by this repository.

Copyright protects original code, documentation and other eligible creative expression; it does not grant exclusive ownership of the general idea of a local AI model factory. Patent, trademark, contributor ownership and any future commercial licensing strategy require separate assessment. This section is informational and is not legal advice.

## Community

- **Issues:** bug reports, feature requests and technical discussions.
- **Pull requests:** reviewed contributions and implementation proposals.
- **Discussions:** architecture, use cases and roadmap feedback (when enabled).

---

<p align="center">
  <strong>Sovereign AI Studio</strong><br/>
  Build specialized AI. Keep control of your data.
</p>

## Project discovery

Sovereign AI Studio is a documentation-stage project exploring a local-first AI development platform for dataset preparation, retrieval-augmented generation (RAG), model fine-tuning, evaluation and controlled deployment. Its intended audience includes developers, AI engineers and organizations interested in sovereign AI, private datasets, on-premises infrastructure and lifecycle management for specialized language models. This repository currently contains product and architecture documentation only; it does not yet provide an executable application. The roadmap describes planned capabilities, not implemented features.

<!-- search-discovery-summary -->
