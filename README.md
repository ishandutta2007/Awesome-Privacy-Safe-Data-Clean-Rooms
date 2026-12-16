# Awesome-Privacy-Safe-Data-Clean-Rooms 🛡️

[![Awesome](https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github)](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/jc4xtF58Ve)
[![GitHub_Stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-Privacy-Safe-Data-Clean-Rooms?style=flat-square&logo=github)](https://github.com/ishandutta2007/Awesome-Privacy-Safe-Data-Clean-Rooms/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/ishandutta2007/Awesome-Privacy-Safe-Data-Clean-Rooms?style=flat-square&logo=github)](https://github.com/ishandutta2007/Awesome-Privacy-Safe-Data-Clean-Rooms/network/members)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![Last Updated](https://img.shields.io/badge/Last%20Updated-December%202026-blue?style=flat-square)](https://github.com/ishandutta2007/Awesome-Privacy-Safe-Data-Clean-Rooms/commits/main)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square)](https://github.com/ishandutta2007/Awesome-Privacy-Safe-Data-Clean-Rooms/pulls)
[![Follow](https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github)](https://github.com/ishandutta2007)

![Banner](assets/banner.svg)

## Top Privacy-Safe Data Clean Rooms Ecosystem 🏆

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Secure Multi-Party Collaboration, Non-Movement Architectures & Self-Hosted Clean Room Frameworks*

**Last updated: December 2026**

---

### Sector Overview & Market Dynamics 📊

The **data clean room market** is estimated at **$1.2B–$1.5B (2024)** and projected to reach **$4B+ by 2030** (CAGR ~25%), driven by privacy regulation (GDPR, CCPA), third-party cookie deprecation, and rising demand for secure multi-party analytics. The sector is **moderately concentrated**: the top 4–5 vendors (Snowflake, Databricks, AWS, LiveRamp, InfoSum) capture ~60% of enterprise spend, but no single winner-take-all dynamic exists due to architectural fragmentation (warehouse-native vs. decentralized vs. TEE-based) and cloud/identity ecosystem lock-in.

---

## Table of Contents 📑

- [SaaS/Hosted Platforms](#saas-hosted-platforms-)
- [Open-Source GitHub Projects](#open-source-github-projects-)
- [How to Contribute](#how-to-contribute-)
- [Disclaimer](#disclaimer-)
- [Support](#support-)

---

## SaaS/Hosted Platforms 🏢

| Rank | Platform | Company Size (Valuation/Revenue) | Architecture | Privacy Technique | Pricing (Starting Tier) | Free Tier / Trial | Best For |
|------|----------|----------------------------------|--------------|-------------------|-------------------------|-------------------|----------|
| 1 | **[Snowflake Data Clean Rooms](https://docs.snowflake.com/)** | **$52B market cap** (NYSE: SNOW) | Warehouse-native (data sharing) | YAML-defined collaboration, allowed columns, aggregation thresholds | Included with Snowflake credits (~$2–$4/credit); no separate SKU | **30-day free trial** with $400 credits; no perpetual free tier | Organizations already on Snowflake wanting clean room collaboration without moving data out of their account |
| 2 | **[Databricks Clean Rooms](https://www.databricks.com/)** | **$43B valuation** (Series I, 2023) | Delta Sharing + serverless clusters | Unity Catalog governance, approved notebooks, egress controls, HIPAA | DBU-based: ~$0.40/DBU (Standard); clean room clusters billed per DBU-hour | **14-day free trial** with 2 free DBU/hour; no perpetual free tier | Teams wanting open-protocol clean rooms across heterogeneous engines & clouds |
| 3 | **[AWS Clean Rooms](https://aws.amazon.com/clean-rooms/)** | **$2.1T market cap** (NASDAQ: AMZN) | Managed service (S3, Glue, Athena, Snowflake) | Allowed columns, query approval, min aggregation, differential privacy, cryptographic matching | **$2.00/CRPU-hour** (Spark SQL), **$4.00/CRPU-hour** (PySpark, 10-min min), **$0.25/1K profiles** (lookalike) | **No free tier**; **30-day free trial** for new AWS customers (up to 750 hours Athena) | AWS-native teams needing configurable privacy controls & flexible compute |
| 4 | **[LiveRamp (formerly Habu)](https://liveramp.com/)** | **$3.2B market cap** (NYSE: RAMP) | Azure Confidential Computing (TEE) | Hardware TEE, HEM exact joins, k-min constraints, query approval | Custom enterprise pricing; typically **$50K–$150K+/yr** starting | **No free tier**; **Proof-of-concept pilot** (30–60 days, limited volume) | Microsoft Advertising customers wanting TEE-backed clean room collaboration |
| 5 | **[InfoSum](https://www.infosum.com/)** | **$200M+ ARR** (est., private) | Decentralized Bunkers (non-movement) | PSI, differential privacy, edge processing, permissions control | Quote-based enterprise; **~$100K–$300K+/yr** starting | **No free tier**; **Sandbox environment** (30 days, limited Bunkers) | Organizations wanting true non-movement collaboration across clouds/jurisdictions |
| 6 | **[Decentriq](https://www.decentriq.com/)** | **$100M+ valuation** (Series B, 2023) | Confidential computing (TEE) | Operator-level protection, encryption in-use, cryptographic contracts | Quote-based; **~$75K–$200K+/yr** starting | **No free tier**; **Developer sandbox** (14 days, 1 clean room) | Regulated advertisers (healthcare, pharma) needing operator-level data protection |
| 7 | **[Optable](https://optable.co/)** | **$50M+ ARR** (est., private) | Application-based (publisher-focused) | Extensible identity graphs, privacy-by-design controls | Quote-based; **~$50K–$150K+/yr** starting | **No free tier**; **30-day pilot** with limited identity graph | Publishers wanting first-party data activation with clean room collaboration |
| 8 | **[Narrative](https://narrative.io/)** | **$100M+ valuation** (Series B, 2022) | Transaction engine + containerized clean rooms | GDPR/CCPA compliance, privacy-safe sharing | Usage-based + platform fee; **~$25K–$100K+/yr** starting | **Free tier**: up to **10K records/month** free forever | Retailers & data owners wanting turnkey data monetization with privacy controls |
| 9 | **[Permutive](https://permutive.com/)** | **$200M+ valuation** (Series C, 2023) | Cloud-agnostic (GCP, Snowflake, Databricks, Azure) | ID-less audience extension, publisher-side models | Quote-based; **~$50K–$200K+/yr** starting | **No free tier**; **30-day pilot** with 1 publisher integration | Advertisers & publishers wanting ID-less audience extension across open web |

> **Note**: Company size based on latest public valuation (public cos) or estimated ARR/valuation (private cos) as of Dec 2026. Pricing reflects typical starting tiers for enterprise contracts; actual costs vary by volume, regions, and negotiated terms.

---

## Open-Source GitHub Projects 💻

| GitHub_Stars | Project | Description | Language | License | Last Updated |
|-------|---------|-------------|----------|---------|--------------|
| [![PrivacyGo Stars](https://img.shields.io/github/stars/tiktok-privacy-innovation/PrivacyGo-DataCleanRoom?style=social)](https://github.com/tiktok-privacy-innovation/PrivacyGo-DataCleanRoom/stargazers) | **[PrivacyGo-DataCleanRoom (TikTok)](https://github.com/tiktok-privacy-innovation/PrivacyGo-DataCleanRoom)** | TEE-based framework for building/deploying data collaboration to the cloud. Most direct open-source clean room framework. | Go, Python | Apache-2.0 | 2024 |
| [![DEPA Stars](https://img.shields.io/github/stars/iSPIRT/DEPA-Private-Inferencing?style=social)](https://github.com/iSPIRT/DEPA-Private-Inferencing/stargazers) | **[DEPA Private Inferencing (iSPIRT)](https://github.com/iSPIRT/DEPA-Private-Inferencing)** | Confidential Clean Rooms stack on hardware TEEs (Intel/AMD/ARM CPUs, NVIDIA GPUs). Stateless AI inference, neutral KMS (Samyog SRO). | Go, Rust, Python | Apache-2.0 | 2024 |
| [![HyperEnclave Stars](https://img.shields.io/github/stars/hyperenclave/HyperEnclave?style=social)](https://github.com/hyperenclave/HyperEnclave/stargazers) | **[HyperEnclave](https://github.com/hyperenclave/HyperEnclave)** | Open, cross-platform trusted execution environment. Building block for TEE-based clean rooms. | Rust, C | Apache-2.0 | 2024 |
| [![OpenMined Stars](https://img.shields.io/github/stars/OpenMined/PySyft?style=social)](https://github.com/OpenMined/PySyft/stargazers) | **[PySyft (OpenMined)](https://github.com/OpenMined/PySyft)** | Federated learning & privacy-preserving ML framework. Enables secure multi-party computation on private data. | Python | Apache-2.0 | 2024 |
| [![MP-SPDZ Stars](https://img.shields.io/github/stars/data61/MP-SPDZ?style=social)](https://github.com/data61/MP-SPDZ/stargazers) | **[MP-SPDZ](https://github.com/data61/MP-SPDZ)** | Versatile MPC framework supporting multiple protocols (SPDZ, MASCOT, Semi-honest). Used for secure clean room compute. | C++, Python | MIT | 2024 |
| [![TF-Encrypted Stars](https://img.shields.io/github/stars/tf-encrypted/tf-encrypted?style=social)](https://github.com/tf-encrypted/tf-encrypted/stargazers) | **[TF Encrypted](https://github.com/tf-encrypted/tf-encrypted)** | Privacy-preserving ML on TensorFlow using MPC/HE. Secure inference & training for clean room workloads. | Python | Apache-2.0 | 2023 |
| [![PyDP Stars](https://img.shields.io/github/stars/OpenMined/PyDP?style=social)](https://github.com/OpenMined/PyDP/stargazers) | **[PyDP (OpenMined)](https://github.com/OpenMined/PyDP)** | Python wrapper for Google's Differential Privacy library. Add DP to clean room query outputs. | Python | Apache-2.0 | 2023 |
| [![Conclave Stars](https://img.shields.io/github/stars/ConsenSys/conclave?style=social)](https://github.com/ConsenSys/conclave/stargazers) | **[Conclave (ConsenSys)](https://github.com/ConsenSys/conclave)** | Framework for building confidential computing apps with Intel SGX. Enables TEE-based clean room logic. | Java, Kotlin | Apache-2.0 | 2023 |
| [![BlindAI Stars](https://img.shields.io/github/stars/mithril-security/blindai?style=social)](https://github.com/mithril-security/blindai/stargazers) | **[BlindAI (Mithril Security)](https://github.com/mithril-security/blindai)** | Confidential AI inference server using Intel SGX. Deploy models in clean rooms without exposing data. | Rust, Python | Apache-2.0 | 2024 |
| [![Oasis Stars](https://img.shields.io/github/stars/oasisprotocol/oasis-core?style=social)](https://github.com/oasisprotocol/oasis-core/stargazers) | **[Oasis Core](https://github.com/oasisprotocol/oasis-core)** | Confidential compute blockchain with TEE runtime. Enables on-chain clean rooms with privacy. | Go, Rust | Apache-2.0 | 2024 |

> **Note**: Stars_Counts are live via badges. Sorted by GitHub_Stars (descending) as of Dec 2026. Projects with <500 GitHub_Stars omitted for brevity.

### Additional Open-Source Building Blocks 🧱

- **OpenDP** — Differential privacy library (Rust/Python) for formal privacy guarantees in clean room outputs.
- **Private-ID** — Private set intersection (PSI) protocols for secure identifier matching across parties.
- **SCQL (SecretFlow)** — SQL-on-MPC engine for secure multi-party analytics; used in Ant Group's clean rooms.
- **FATE (Federated AI Technology Enabler)** — Industrial-grade federated learning framework with secure aggregation.

---

## How to Contribute 🤝

1. **Fork** the repo.
2. Add/edit entries in `README.md` (follow existing table format).
3. Include: name, link, 1–2 sentence description, architecture, privacy technique, pricing, free tier, company size.
4. Submit PR with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## Disclaimer ⚖️

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Clean room architectures differ on four axes**: where data sits (warehouse-native vs. walled-garden vs. decentralized Bunkers), who runs compute (member who queries vs. TEE vs. operator), which privacy technique limits output (aggregation thresholds, differential privacy, PSI, TEE), and which protocol connects partners. These are not interchangeable—a warehouse-native room (Snowflake, Databricks) requires data in that warehouse; a decentralized room (InfoSum) requires no data movement; a TEE room (Decentriq, LiveRamp) protects data during processing.
- **Operator-level protection is the critical distinction for regulated industries**: Party-to-party protection (standard across all clean rooms) stops the brand and publisher from seeing each other's raw data. **Operator-level protection**—built on confidential computing—ensures the clean room operator itself cannot access raw inputs. For healthcare and pharma advertisers, this determines whether a clean room is compliant at all.
- **Open-source clean rooms are infrastructure, not turnkey platforms**: PrivacyGo-DataCleanRoom and DEPA Private Inferencing provide TEE-based frameworks, but you must build the identity matching, query approval, output privacy, and partner integration layers yourself. Commercial platforms provide these out of the box.
- **Pricing models vary significantly**: AWS Clean Rooms charges per CRPU-hour with no free tier; Snowflake and Databricks bill through existing warehouse consumption; InfoSum and Decentriq are quote-based enterprise contracts. Model total cost against your query volume and collaboration frequency.

---

## Star History 📈

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Privacy-Safe-Data-Clean-Rooms&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Privacy-Safe-Data-Clean-Rooms&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Privacy-Safe-Data-Clean-Rooms&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Privacy-Safe-Data-Clean-Rooms&type=date&legend=top-left)

---

## Support ☕

If you find this curated list valuable, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support helps keep this list updated and comprehensive. Thank you! 🙏

---

**Made for privacy engineers, data collaboration architects, and regulated-industry technologists evaluating clean room infrastructure.**  
Let's make privacy-safe collaboration more open, architecture-aware, and honestly scoped. 🛡️🤝
