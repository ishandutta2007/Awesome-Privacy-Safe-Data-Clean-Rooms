# Awesome-Privacy-Safe-Data-Clean-Rooms

# Top Privacy-Safe Data Clean Rooms Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Secure Multi-Party Collaboration, Non-Movement Architectures & Self-Hosted Clean Room Frameworks*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Privacy-Safe Data Clean Rooms**. These tools let two or more parties run approved queries over combined datasets without either side seeing the other's raw records—enabling attribution, audience overlap, and measurement while keeping PII encrypted, aggregated, or never moved at all.

**Examples** include Databricks Clean Rooms, Snowflake Data Clean Rooms, LiveRamp/Habu, InfoSum, Decentriq, AWS Clean Rooms, Optable, Narrative, Permutive, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuinely open-source foundation for building clean room infrastructure**, though the commercial platforms still dominate turnkey deployments. **TikTok's PrivacyGo-DataCleanRoom** is the most direct open-source project surfaced—it provides a framework for building and deploying data collaboration using Trusted Execution Environments (TEEs) . **DEPA Private Inferencing** (iSPIRT) offers an open-source stack for confidential clean rooms with hardware-backed attestation and key management governed by a neutral SRO . The gap versus SaaS is ecosystem integration: Snowflake, Databricks, and AWS Clean Rooms connect natively to existing warehouses and identity partners, while open-source frameworks require you to build the operational layer yourself.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Snowflake Data Clean Rooms](https://docs.snowflake.com/)**  
  Warehouse-native clean rooms built on Snowflake's data sharing. Collaboration is defined by YAML; the analysis runner pays for compute . **April 2025 update**: segmentation and attribute columns are now optional in the Audience Overlap template, enabling simple overlap analysis without segmentation or activation . **Best for**: organizations already on Snowflake wanting clean room collaboration without moving data out of their account.

- **[Databricks Clean Rooms](https://www.databricks.com/)**  
  Delta Sharing-based clean rooms with serverless clean-room clusters; data stays in place and outputs flow through Unity Catalog . **GA on AWS and Azure (Feb 2025), Google Cloud (Jun 2025)**; cross-cloud and non-Databricks partners supported via federated sharing. Identity partners include Epsilon, Deloitte, LiveRamp, and Acxiom. Features approved notebooks, egress controls, audit logging, and HIPAA capabilities . **Best for**: teams wanting open-protocol clean rooms across heterogeneous engines.

- **[AWS Clean Rooms](https://aws.amazon.com/clean-rooms/)**  
  Managed service where data stays in members' S3, Glue, Athena, or Snowflake tables. **GA March 2023**; 2026 additions include intermediate tables, exportable query logs, and minimum aggregation thresholds inside custom analysis rules . Privacy techniques include allowed-column lists, query approval, minimum aggregation thresholds, noise injection/differential privacy (GA April 2024, Spark engine July 2025), and cryptographic matching. **Pricing**: $2.00/CRPU-hour for Spark SQL, $4.00/CRPU-hour for PySpark jobs (10-min minimum), $0.25 per 1,000 profiles per lookalike segment; no free tier . **Best for**: AWS-native teams needing configurable privacy controls.

- **[LiveRamp (formerly Habu)](https://liveramp.com/)**  
  Secure data collaboration built on **Azure Confidential Computing (ACC)** with hardware-based Trusted Execution Environments (TEEs) . Advertiser signals stay in their dedicated LiveRamp instance—Microsoft cannot access or export them. Analysis runs inside TEEs across selected dimensions; results are aggregated and anonymized to meet strict privacy requirements. Supports hashed email (HEM) exact joins, k-min input/output constraints, and query approval workflows . **Best for**: Microsoft Advertising customers wanting TEE-backed clean room collaboration.

- **[InfoSum](https://www.infosum.com/)**  
  **Decentralized, non-movement architecture** built on five technologies: Bunkers (private cloud instances unique to each company), Permissions Control, Private-Set Intersection (PSI), Decentralized Edge Processing, and Differential Privacy . Data never leaves the Bunker; mathematical models move between Bunkers to compute PSI. Positions neutrality (independent of cloud, identity, and media vendors) and interoperability as core requirements . **Best for**: organizations wanting true non-movement collaboration across clouds and jurisdictions.

- **[Decentriq](https://www.decentriq.com/)**  
  Clean rooms built natively on **confidential computing** for operator-level protection—the clean room operator cannot access raw inputs because the infrastructure has no path to do so . Data is encrypted at rest, in transit, and **during processing** via hardware TEEs. The Data Clean Room Configuration cryptographically binds user permissions, data owners, and researchers into a verifiable contract . **Best for**: regulated advertisers (healthcare, pharma) needing operator-level data protection and independence from consolidated vendors.

- **[Optable](https://optable.co/)**  
  Application-based clean room technology for publishers and media owners, named a **Major Player in the 2025 IDC MarketScape** for data clean room technology . Focuses on extensible identity graphs, interoperability across identity systems and cloud environments, and privacy-by-design controls. **Best for**: publishers wanting first-party data activation with clean room collaboration.

- **[Narrative](https://narrative.io/)**  
  Transaction engine with privacy-first clean rooms for data monetization . Enables ad-hoc multi-party data exchanges with GDPR/CCPA compliance controls. Clean room technology allows privacy-safe sharing without exposing sensitive information, with containerized solutions deployable inside the retailer's environment. **Best for**: retailers and data owners wanting turnkey data monetization with built-in privacy controls.

- **[Permutive](https://permutive.com/)**  
  Data Clean Room built on your existing cloud platform (Google Cloud, Snowflake, Databricks, Azure)—data remains in-place . **Key differentiator**: reaches **100% of consumers**, not just the ~30% tied to IDs, by training publisher-side models using seed data to scale audiences even when identifiers are missing. No-code workflow for marketers; single agreement and deal ID for 150+ publishers. **Best for**: advertisers and publishers wanting ID-less audience extension across the open web.

## Open-Source GitHub Projects

- **[PrivacyGo-DataCleanRoom (TikTok)](https://github.com/tiktok-privacy-innovation/PrivacyGo-DataCleanRoom)**  
  Open-source project for **easily building and deploying data collaboration frameworks to the cloud using Trusted Execution Environments (TEEs)** . The most direct open-source clean room framework surfaced, actively maintained (last updated within the month). **Best for**: teams wanting a TEE-based clean room foundation they can deploy and customize.

- **[DEPA Private Inferencing (iSPIRT)](https://github.com/iSPIRT/DEPA-Private-Inferencing)**  
  Open-source stack for **Confidential Clean Rooms (CCR)** built on hardware-based TEEs (Intel, AMD, ARM CPUs; NVIDIA GPUs) . Data remains encrypted at all times—at rest, in transit, and **during use**. Inferencing is **stateless**: the AI model cannot retain state after processing. Keys are generated and governed within a dedicated KMS operated by **Samyog**, a neutral not-for-profit SRO; access is tightly coupled with hardware-backed attestation. Only inference results in a predetermined format are returned to the data provider. The data consumer (or cloud provider) cannot observe or tamper with the data or computation . **Best for**: organizations needing cryptographically verifiable privacy for AI inference across parties, especially in regulated ecosystems (finance, healthcare).

### Additional Strong Open-Source Options

- **HyperEnclave** — Open and cross-platform trusted execution environment . A building block for TEE-based clean rooms rather than a clean room framework itself.
- **None identified beyond the above for turnkey clean room platforms.** The search results do not surface a self-hosted clean room platform with the ecosystem integrations, identity partner networks, or managed operational layer of Snowflake, Databricks, or AWS Clean Rooms.

**Frameworks for building custom systems**: For a **TEE-based clean room foundation**, **PrivacyGo-DataCleanRoom** provides the most direct starting point—a deployable framework for confidential data collaboration . For **cryptographically verifiable AI inference across parties**, **DEPA Private Inferencing** demonstrates stateless inference inside confidential clean rooms with neutral key management and hardware attestation . For **non-movement architecture with PSI**, **InfoSum's approach** (Bunkers + Edge Processing + Differential Privacy) is a reference design, though the implementation is proprietary . For **operator-level protection**, **Decentriq's confidential computing model** is the architectural pattern to emulate—data encrypted during processing, operator cannot access raw inputs . None of these provide the managed integrations (Snowflake YAML collaboration, AWS CRPU pricing, Permutive's 150+ publisher network) that commercial platforms offer out of the box.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Clean room architectures differ on four axes**: where data sits (warehouse-native vs. walled-garden vs. decentralized Bunkers), who runs compute (member who queries vs. TEE vs. operator), which privacy technique limits output (aggregation thresholds, differential privacy, PSI, TEE), and which protocol connects partners . These are not interchangeable—a warehouse-native room (Snowflake, Databricks) requires data in that warehouse; a decentralized room (InfoSum) requires no data movement; a TEE room (Decentriq, LiveRamp) protects data during processing.
- **Operator-level protection is the critical distinction for regulated industries**: Party-to-party protection (standard across all clean rooms) stops the brand and publisher from seeing each other's raw data. **Operator-level protection**—built on confidential computing—ensures the clean room operator itself cannot access raw inputs . For healthcare and pharma advertisers, this determines whether a clean room is compliant at all .
- **Open-source clean rooms are infrastructure, not turnkey platforms**: **PrivacyGo-DataCleanRoom** and **DEPA Private Inferencing** provide TEE-based frameworks, but you must build the identity matching, query approval, output privacy, and partner integration layers yourself . Commercial platforms provide these out of the box.
- **Pricing models vary significantly**: AWS Clean Rooms charges per CRPU-hour with no free tier ; Snowflake and Databricks bill through existing warehouse consumption; InfoSum and Decentriq are quote-based enterprise contracts. Model total cost against your query volume and collaboration frequency.

---

**Made for privacy engineers, data collaboration architects, and regulated-industry technologists evaluating clean room infrastructure.**  
Let's make privacy-safe collaboration more open, architecture-aware, and honestly scoped.
