# Repository Map

Audit basis: GitHub repositories visible to `cheffer0723` and inspected on 2026-08-08. This map is a relationship record, not an instruction to transfer, merge, rename, archive, or change any repository. Visibility reflects the audit at that time.

| Repository | Purpose supported by repository evidence | Associated product/project | Lifecycle status | Visibility | Relationship to Critical Mass Labs | Classification |
| --- | --- | --- | --- | --- | --- | --- |
| `critical-mass-labs` | Corporate documentation and organizational source of truth | Critical Mass Labs LLC | ACTIVE DEVELOPMENT | Private | Canonical corporate documentation repository | Canonical |
| `asymmetry` | Parent product surface and integration repository | Asymmetry, Dead Drop, Zero-Dark | ACTIVE DEVELOPMENT; pre-beta preview | Private | Product-platform repository | Canonical product-platform record |
| `asymmetry-spn` | Dead Drop protocol, simulator, conformance, and early local test surface | Dead Drop | ACTIVE DEVELOPMENT | Private | Product implementation and specification work | Canonical implementation candidate |
| `asymmetry-umr` | Zero-Dark implementation, contracts, circuits, apps, and status record | Zero-Dark | BETA; repository reports closed-beta engineering, unaudited, dev/testnet-only | Private | Product implementation work | Canonical implementation candidate |
| `critical-mass-lab` | Internal research/coordination environment and provenance-preserved algorithm archive | Quantitative Research; Nexus / ONYX lineage | RESEARCH | Private | Internal research repository | Canonical internal research record for its included material; not deployment evidence |
| `devolution` | Legacy Nexus / ONYX / HADES recovery and audit design | Quantitative Research | RESEARCH | Private | Research and rebuild-direction repository | Experimental / recovery work |
| `multiasset-multiengine` | Local multi-market paper-trading simulator and dashboards | ONYX research | RESEARCH | Private | Quantitative research system | Experimental; paper-only |
| `nexus-hades-engine` | TypeScript listener/filter worker and daily analysis code | Nexus / HADES lineage | CLASSIFICATION PENDING | Private | Potential quantitative-research component | Experimental; repository repair and ownership decision pending |
| `candid-ai-framework` | Public Candid AI framework disclosure | Candid AI | HISTORICAL | Public | Framework and reference record | Public reference; no legal conclusion made here |
| `candid-ai-implementation-planning` | Candid AI roadmap, decision, and evaluation planning artifacts | Candid AI | RESEARCH | Private | Planning repository | Supporting planning record |
| `Deep-Stellar-LLM-Project` | Candid AI evaluation harness and beta response-surface prototype | AI / Agent Systems | BETA — repository-declared | Private | Potential product implementation | Experimental beta candidate |
| `Deep-Stellar-Project` | Public repository whose README appears to duplicate the Candid AI framework disclosure | Candid AI | CLASSIFICATION PENDING | Public | Possible historical or duplicate reference | Relationship and canonical role unresolved |
| `criticalmasslabs-deployment-readiness` | Portfolio deployment-readiness evaluation documents | Corporate planning | N/A — planning artifact | Private | Supporting corporate planning record | Supporting; not an application or product |
| `criticalmasslabs-site` | Static public site for `criticalmasslabs.xyz` | Corporate communications | N/A — communications surface | Public | Public-facing site repository | Related; deployment status is outside this map |
| `critical-mass-labs.xyz` | Repository describing a Critical Mass Labs web/application workspace | Corporate communications / R&D presentation | CLASSIFICATION PENDING | Public | Potentially related presentation repository | Ownership and canonical-site role unresolved |
| `solanaintel-project-api` | MINOS scoring API implementation with billing-oriented source | MINOS product candidate | CLASSIFICATION PENDING | Private | Explicitly describes itself as Critical Mass Labs work | Experimental product candidate; live status and ownership classification require decision |

## Deliberately excluded from the company hierarchy

This audit did not force unrelated personal repositories, forks, Obsidian Abyss repositories, generic agent-framework forks, token-site repositories, or other repositories into the Critical Mass Labs structure. Their existence does not establish a company relationship.

## Factual conflicts and unresolved records

- `criticalmasslabs-site` and `critical-mass-labs.xyz` both present Critical Mass Labs material, but this audit does not establish which is the canonical public corporate site.
- `candid-ai-framework` and `Deep-Stellar-Project` present apparently overlapping public framework material. Their intended canonical/historical relationship is unresolved.
- `nexus-hades-engine` has evidence of an incomplete worker system, including a reported source conflict in a prior deployment-readiness evaluation; it should not be promoted based on repository intent alone.
- Several sources contain deployment-oriented language. No entry in this map treats source files, build notes, or configuration as proof of a current production deployment.
