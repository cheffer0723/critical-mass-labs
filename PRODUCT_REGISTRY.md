# Product Registry

This registry is a living organizational index, not a claim that every entry is commercially available, production-ready, secure, profitable, decentralized, or compliant. Lifecycle labels use the definitions in [Project Status](PROJECT_STATUS.md) and must be revised only with evidence.

## Asymmetry

| Field | Record |
| --- | --- |
| Role | Parent product platform |
| Current evidence | `cheffer0723/asymmetry` describes a pre-beta, unaudited product surface and separates the two product capabilities below. |
| Lifecycle | ACTIVE DEVELOPMENT |
| Boundary | The surface is not evidence of a live Dead Drop or Zero-Dark service; it must not be used for sensitive information or real value. |

### Dead Drop

| Field | Record |
| --- | --- |
| Role | Privacy-focused communication capability under Asymmetry |
| Current evidence | `cheffer0723/asymmetry-spn` contains protocol, simulator, conformance, and early local test-surface work. Its documentation labels the work pre-beta and unaudited. |
| Lifecycle | ACTIVE DEVELOPMENT |
| Boundary | Experimental components and simulation results are not a production anonymity or security guarantee. |

### Zero-Dark

| Field | Record |
| --- | --- |
| Role | Privacy-focused value-transfer capability under Asymmetry |
| Current evidence | `cheffer0723/asymmetry-umr` identifies the project as closed-beta engineering, unaudited, and dev/testnet-only in its status record. |
| Lifecycle | BETA — closed-beta engineering |
| Boundary | This entry does not establish a mainnet launch, security audit, regulatory posture, custody model, or production readiness. |

## Quantitative Research

### Nexus / ONYX lineage

The Nexus / ONYX lineage is represented by recovered archives, research, paper-trading, auditing, and rebuilding work. It is not automatically a commercial trading product.

| System or repository | Classification | Lifecycle | Boundary |
| --- | --- | --- | --- |
| `critical-mass-lab` / `algorithm-lab` | Provenance-preserved research archive and internal lab work | RESEARCH | Archived source and validation material do not prove performance, execution safety, or deployability. |
| `devolution` | Legacy recovery, audit, and rebuild design | RESEARCH | Repository evidence describes a recovery and proof process, not an executable production system. |
| `multiasset-multiengine` | Local paper-trading simulator and dashboards | RESEARCH | The repository documents paper-only execution and disabled live execution. Simulated results are not real-world financial performance. |
| `nexus-hades-engine` | Listener and analysis-worker code | CLASSIFICATION PENDING | Evidence supports a worker/research classification, but the repository needs repair and an ownership/lifecycle decision before promotion. |

Research, simulation, paper trading, experimental systems, and production systems are distinct categories. A system may move between them only through the evidence requirements in [the project lifecycle](docs/governance/PROJECT_LIFECYCLE.md).

## Artificial Intelligence / Agent Systems

| System or repository | Classification | Lifecycle | Boundary |
| --- | --- | --- | --- |
| `candid-ai-framework` | Public framework and prior-art disclosure | HISTORICAL | This registry makes no legal conclusion about the source’s disclosure or rights statements. |
| `candid-ai-implementation-planning` | Private implementation and evaluation planning | RESEARCH | Planning artifacts are not a running product. |
| `Deep-Stellar-LLM-Project` | Candid AI evaluation harness and beta response-surface prototype | BETA — repository-declared | Deployment, provider configuration, and operational readiness remain separately verifiable. |
| `Deep-Stellar-Project` | Apparent duplicate public framework disclosure | CLASSIFICATION PENDING | Its relationship to `candid-ai-framework` has not been established by this audit. |

## Other product candidates

`solanaintel-project-api` documents a MINOS scoring API and billing-oriented implementation. It is recorded in [Repository Map](REPOSITORY_MAP.md) as a product candidate with `CLASSIFICATION PENDING`; source presence alone does not establish launch, commercial operation, or company-wide product status.
