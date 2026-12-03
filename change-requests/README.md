# Change Requests: dea-catalog-platform-services

This index tracks every change request that lands on this repository.

| CR | Title | Status | Notes |
|----|-------|--------|-------|
| [CR-ISS-CAT-01](CR-ISS-CAT-01-catalogue-foundation.md) | Catalogue foundation (kit bring-up) | Landed | Standard kit: pointer, dependencies, schema projection, gates 1-6, workflows, FOUNDATIONS, record standard. No records admitted. |
| [CR-ISS-CAT-02](CR-ISS-CAT-02-platform-service-repoint-and-initial-population.md) | Platform service re-point and initial population | Landed | Kit re-pointed to `dea:entity-platform-service` (PS, L5) per D-7; 500 canonical records across 14 domains, G-10 deterministic, G-12 vendor-neutral (3 corroborations each, 519 vendors). Relationships deferred per D-8. Identifier restored by CR-ISS-CAT-10 (CR-ISS-CAT-07 mapped it erroneously). |
| [CR-ISS-CAT-03](CR-ISS-CAT-03-cr-iss-cat-03.md) | InformationSystemService candidate corpus | Landed | 2525 queue submissions from 1 evidence bank; manifest with sha256s; queue gate CONFORMANT; no entities change. |
| [CR-ISS-CAT-04](CR-ISS-CAT-04-cr-iss-cat-04.md) | InformationSystemService candidate admission batch 01 (1300 records) | Landed | Admitted 1300 `InformationSystemService` CANDIDATE records via the gated intake workflow (queue gate, admission tool, catalog gates); candidates +1300, canonical unchanged; records at `lifecycle_status: proposed` in `candidates/` subtrees. |
| [CR-ISS-CAT-05](CR-ISS-CAT-05-cr-iss-cat-05.md) | InformationSystemService candidate admission batch 02 (1225 records) | Landed | Admitted 1225 `InformationSystemService` CANDIDATE records via the gated intake workflow (queue gate, admission tool, catalog gates); candidates +1225, canonical unchanged; records at `lifecycle_status: proposed` in `candidates/` subtrees. |
| [CR-ISS-CAT-06](CR-ISS-CAT-06-cr-iss-cat-06.md) | Entity ingestion groundwork (candidate intake queue + gates) | Landed | Gated intake: queue + blocking queue gate + admission tool (candidate-state subtrees, content-derived ids); pin v2.6.0 to v2.8.0 + shard-aware toolchain re-vendor. No records. |
| [CR-ISS-CAT-07](CR-ISS-CAT-07-cr-iss-cat-07.md) | CR naming/numbering correction (programme batch CRs) | Landed | Programme batch CRs renamed to house-form CR-prefixed identifiers (mapping in the CR); content unchanged. The `ISS-CAT-02` mapping row was itself erroneous and is corrected by CR-ISS-CAT-10. |
| [CR-ISS-CAT-08](CR-ISS-CAT-08-cr-iss-cat-08.md) | Shard subdivision (R5 remedy, two-level shards) | Landed | Over-cap shard 'a' subdivided (two-character sub-shards); toolchain depth-3 shard walking; counts unchanged. |
| [CR-ISS-CAT-09](CR-ISS-CAT-09-cr-iss-cat-09.md) | Canonical admission wave (3025 records) | Landed | 3025 records promoted candidates/ -> canonical root; ladder completed; evidence preserved; canonical 3025, candidates 0. |
| [CR-ISS-CAT-10](CR-ISS-CAT-10-cr-iss-cat-10.md) | Register and changelog reconciliation | Landed (this PR) | Corrects the CR-ISS-CAT-07 renaming artifacts: restores CR-ISS-CAT-02 as the re-point CR's identifier, repairs the register table and broken links, unpicks CR-CR- double prefixes in three CR headers and two CHANGELOG references. No record or entity content changes. |

## Numbering

Series tag `CR-ISS-CAT-NN`, sequential. Cross-repo CRs that touch this
repository are recorded here with their home-repo identifier.

## Identifier corrections

CR-ISS-CAT-02 (platform service re-point and initial population) landed on
2026-11-12 under its sequential id. CR-ISS-CAT-07 renamed the programme
batch CRs to house-form identifiers but mapped `ISS-CAT-02` to
`CR-ISS-CAT-06`, colliding with the ingestion groundwork CR and producing
double-prefixed artifacts (`CR-CR-ISS-CAT-06` in this register and the
CHANGELOG, `CR-CR-ISS-CAT-0N` in three CR headers) plus broken links.
CR-ISS-CAT-10 restores `CR-ISS-CAT-02` as the canonical identifier of the
re-point CR; all other identifiers keep their house form.
