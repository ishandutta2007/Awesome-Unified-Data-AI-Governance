# Awesome-Unified-Data-AI-Governance

# Top Unified Data & AI Governance Tools Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Unified Metadata Catalogs, AI Model & Vector Governance, Fine-Grained Access Control, Lineage & Privacy Compliance*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Unified Data & AI Governance**. These systems provide centralized cataloging, automated column/model lineage, attribute-based access control (ABAC/RBAC), PII detection, and policy enforcement across structured tables, unstructured files, AI models, and RAG pipelines.

**Examples** include Databricks Unity Catalog, Atlan, Alation, Collibra, Secoda, Select Star, Immuta, Privacera, Snowflake Horizon, and Microsoft Purview (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for unified data & AI catalogs, open lineage tracking, policy-as-code access engines, PII anonymization, and LLM/AI guardrails — ideal for data governance leads, AI platform engineers, and security architects building transparent, compliant data & AI ecosystems.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks Unity Catalog](https://databricks.com)**  
  Unified governance solution for data and AI providing centralized access control, auditing, lineage, and discovery across tables, files, ML models, and AI tools.

- **[Atlan](https://atlan.com)**  
  Active metadata platform and data & AI catalog built for modern data teams with automated lineage, column-level governance, and AI readiness workflows.

- **[Alation](https://alation.com)**  
  Enterprise data intelligence platform combining behavioral analysis, data cataloging, lineage, and AI governance to guide trusted data usage.

- **[Collibra](https://collibra.com)**  
  Enterprise data and AI governance cloud offering business glossaries, data quality, privacy compliance, and AI model risk management.

- **[Secoda](https://secoda.co)**  
  AI-powered data discovery, cataloging, lineage, and documentation platform designed to centralize organizational data knowledge.

- **[Select Star](https://selectstar.com)**  
  Automated data discovery and governance platform analyzing query logs to build popularity metrics, column-level lineage, and semantic documentation.

- **[Immuta](https://immuta.com)**  
  Data security and access control platform automating attribute-based access policies (ABAC), dynamic data masking, and audit monitoring across cloud data stores.

- **[Privacera](https://privacera.com)**  
  Unified data and AI governance platform (built on Apache Ranger) providing fine-grained access control, PII discovery, and AI/RAG security guardrails.

- **[Snowflake Horizon Catalog](https://snowflake.com)**  
  Built-in governance, discovery, and security suite inside Snowflake offering compliance, interoperability, lineage, and AI/ML model governance.

- **[Microsoft Purview](https://microsoft.com)**  
  Unified data governance, risk, and compliance solution covering multi-cloud data estates, data loss prevention, and generative AI security posture.


## Open-Source GitHub Projects

- **[Unity Catalog (Open Source)](https://github.com)**  
  Open-source, multi-modal catalog providing unified governance, RBAC, and interoperability across tabular datasets, unstructured volumes, functions, and AI models.

- **[Apache Gravitino](https://github.com)**  
  High-performance, geo-distributed federated metadata lake managing relational tables, unstructured filesets, AI/ML assets, and unified access control.

- **[Apache Polaris](https://github.com)**  
  Open-source catalog implementation for Apache Iceberg delivering centralized cross-engine governance, credential vending, and role-based access control.

- **[OpenMetadata](https://github.com)**  
  Unified open-source metadata platform for end-to-end data & AI discovery, column-level lineage, data quality profiling, and governance workflows.

- **[DataHub](https://github.com)**  
  Extensible metadata and governance platform supporting real-time lineage across datasets, ML models, features, and dashboards with automated PII tagging.

- **[Amundsen](https://github.com)**  
  Open-source data discovery and metadata engine originally created at Lyft for indexing datasets, dashboards, ownership, and usage popularity.

- **[Apache Atlas](https://github.com)**  
  Scalable open-source metadata management and governance framework providing classification, lineage, and security policy enforcement for enterprise data lakes.

- **[Apache Ranger](https://github.com)**  
  Centralized security framework offering fine-grained authorization, dynamic column masking, row-level filtering, and audit logging across data platforms.

- **[Open Policy Agent (OPA)](https://github.com)**  
  CNCF general-purpose policy engine enabling declarative Rego policies for unified access control across data APIs, microservices, and AI pipelines.

- **[OpenLineage](https://github.com)**  
  Open standard and framework for collecting, analyzing, and sharing metadata and lineage across data pipelines, warehouses, and ML workflows.

- **[Marquez](https://github.com)**  
  Open-source reference metadata service for collecting, aggregating, and visualizing OpenLineage datasets, jobs, and cross-pipeline lineage graphs.

- **[Microsoft Presidio](https://github.com)**  
  Open-source context-aware PII detection and anonymization SDK for protecting sensitive text and images in data lakes and LLM/RAG pipelines.

- **[NVIDIA NeMo Guardrails](https://github.com)**  
  Open-source toolkit for adding programmable security, topical, and safety guardrails to LLM-based conversational systems and enterprise AI agents.

- **[LLM Guard](https://github.com)**  
  Comprehensive open-source security toolkit for scanning, redacting, and governing prompts and outputs in enterprise generative AI applications.

- **[MLflow](https://github.com)**  
  Open-source platform for managing the end-to-end ML and GenAI lifecycle including centralized model registry, lineage, governance, and prompt tracking.

- **[KitOps](https://github.com)**  
  Open-source standard (ModelKits) for packaging, versioning, and governing AI models, datasets, code, and configurations using OCI-compliant registries.

- **[Project Nessie](https://github.com)**  
  Git-like transactional catalog for data lakes enabling versioned governance, branching, tagging, and atomic rollbacks across tables.

- **[lakeFS](https://github.com)**  
  Open-source data version control system providing Git-like branching and CI/CD data quality/PII governance hooks over unstructured object storage.

- **[Great Expectations](https://github.com)**  
  Open-source data quality and validation framework enabling teams to codify, test, and audit data governance rules inside pipelines.

- **[Soda Core](https://github.com)**  
  Open-source data reliability and governance tool for writing declarative YAML checks to monitor data freshness, schema drift, and quality SLAs.

### Additional Strong Open-Source Options

- **[OpenFGA](https://github.com)** for fine-grained, relationship-based access control (ReBAC) across enterprise data assets and AI agents.
- **[Garak](https://github.com)** for automated LLM vulnerability scanning, red-teaming, and AI governance compliance testing.
- **[AI Verify](https://github.com)** for open-source AI governance testing frameworks validating model fairness, explainability, and robustness.
- **[Egeria](https://github.com)** for open metadata and governance exchange across heterogeneous enterprise catalogs and tools.
- **[dbt Core](https://github.com)** for declarative data contracts, model governance, column-level tests, and living documentation.

**Frameworks for building custom systems**: Combine **Unity Catalog OSS** or **Apache Gravitino** (unified data & AI catalog), **OpenMetadata** or **DataHub** (discovery & lineage), **Apache Ranger** or **OPA** (fine-grained access control), and **Microsoft Presidio + NeMo Guardrails** (PII redaction & AI safety) for a complete open-source Unified Data & AI Governance stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Data and AI governance systems must comply with applicable privacy, security, and AI regulatory frameworks (GDPR, EU AI Act, HIPAA, SOC 2, ISO/IEC 42001, etc.).
- Self-hosted open-source catalogs, access engines, and AI guardrails require strict IAM hardening, encryption, immutable audit logging, and regular policy reviews.

---

**Made for Chief Data Officers, data governance leads, AI platform engineers, and security architects.**  
Let's make unified data and AI governance more open, auditable, and trustworthy.
