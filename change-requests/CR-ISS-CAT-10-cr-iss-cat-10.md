# CR-ISS-CAT-10: Register and Changelog Reconciliation

**Status**: Landed (this PR)
**Layer**: Catalog governance (CR records)
**Owner**: Emmanuel A. Otchere
**Date**: 2026-12-03
**Trigger**: CR-ISS-CAT-07 renamed the programme batch CRs to house-form identifiers, but its mechanical application produced artifacts: the mapping row `ISS-CAT-02` to `CR-ISS-CAT-06` collided with the ingestion groundwork CR and double-prefixed the re-point CR as `CR-CR-ISS-CAT-06` in the CR index and the CHANGELOG; the CR index table was left with rows appended after the Numbering section (outside the table), four rows linked nonexistent files, and the ingestion groundwork row kept a stale Proposed status; three CR headers carry the double prefix `CR-CR-ISS-CAT-0N`. Landed CRs are immutable; corrections are recorded by later PRs (BC-01A renumbering precedent, same precedent CR-ISS-CAT-07 itself used).
**Carrier**: Single PR on feature branch `cr-iss-cat-10-register-reconciliation`. PR review, not direct push.
**Lands against**: `main`

## 1. What this CR does

Corrects the CR-ISS-CAT-07 renaming artifacts, documentation only:

| Artifact | Correction |
|---|---|
| CR index row `CR-CR-ISS-CAT-06` linking the nonexistent `CR-CR-ISS-CAT-06-platform-service-repoint-and-initial-population.md` | Row restored to `CR-ISS-CAT-02` linking the landed `CR-ISS-CAT-02-platform-service-repoint-and-initial-population.md` |
| CR index rows for CR-ISS-CAT-03 through 09 appended after the Numbering section (outside the table) | All rows rebuilt into the single index table, in landing order |
| CR index links for CR-ISS-CAT-03, 04, 05 and 06 pointing at nonexistent `*-iss-cat-0N.md` files | Links point at the landed files `CR-ISS-CAT-0N-cr-iss-cat-0N.md` |
| Ingestion groundwork row (CR-ISS-CAT-06) status `Proposed (this PR)` | Status corrected to `Landed` |
| Headers `# CR-CR-ISS-CAT-03/04/05` in three CR documents | Double prefix removed; the two batch titles also drop a legacy ellipsis character (D-005) |
| CHANGELOG references `CR-CR-ISS-CAT-06` (re-point heading and the CR-ISS-CAT-01 gating note) | Restored to `CR-ISS-CAT-02` |

The re-point CR keeps its landed identifier `CR-ISS-CAT-02`; the CR-ISS-CAT-07
mapping row for `ISS-CAT-02` was itself erroneous (it collided with the
ingestion groundwork CR-ISS-CAT-06) and is recorded here as superseded.
Records, entities, schemas, scripts, gates and the CATALOG index are not
touched: the CATALOG description already cites `CR-ISS-CAT-02`, which this CR
restores as the consistent reference.

## 2. NOT-List

- No changes to record or entity content, schemas, gates, workflows, the
  metamodel pointer, or CATALOG.yaml (open_change_requests stays 0; every CR
  head parses as a closed status).
- No renumbering beyond restoring the landed `CR-ISS-CAT-02` identifier;
  all other CR identifiers keep their house form.
- Historical commit messages keep their original form; the corrected file
  names and index rows are the canonical reference.
- CR-ISS-CAT-07's own body is left as landed; this CR is the correction
  record.

## 3. Acceptance criteria

1. The CR index is a single well-formed table; every link target exists on
   disk; no `CR-CR-` double-prefixed identifier remains anywhere outside the
   CR-ISS-CAT-10 record and its index/CHANGELOG notes, which quote the
   artifact as part of the correction audit trail.
2. The CHANGELOG references the re-point CR as `CR-ISS-CAT-02` in both places
   that previously read `CR-CR-ISS-CAT-06`, and carries a CR-ISS-CAT-10
   entry.
3. All six catalog gates plus the authorship gate stay green; the CATALOG
   freshness parity check passes unchanged.
