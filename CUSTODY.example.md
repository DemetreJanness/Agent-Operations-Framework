# Shared custody ledger — template

Keep one owner-controlled source of truth for each project. Every change has one task owner; a single integration authority controls accepted baselines. Separate working copies are encouraged for parallel work. A named review authority independently verifies material changes; reviewers may be assigned by domain under the same acceptance policy. No builder independently approves their own material change.

| Change ID | Parent/child charter + revision | Task owner | Source baseline | Bounded paths / dependency | Candidate revision | Reviewer + evidence | Integration status | Recovery |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

Statuses: Proposed, Assigned, Candidate, Review required, Accepted, Integrated, Blocked. Acceptance is not permission to release. Before integrating, compare candidate baseline to current accepted revision. Resolve overlap explicitly; rebase or merge on a recoverable copy, then retest affected behavior. Do not replace an accepted baseline directly with an unreviewed sibling patch. Preserve approved history, predecessor revision, verification and ownership. Never force push or fabricate receipts.

## Contribution receipt
- Human author/contributor (if substantive, and with consent to public attribution):
- Actual contributing agent:
- Platform:
- Actual model/effort or Unknown:
- Reviewer (if actual):
- Approver (separate from authorship):
- Source files and evidence:
- Git author and committer as actually recorded:
- Verified co-author trailers only where the host and identities support them:
