# Issue rules

The policy of record for working an issue in NIST-800-53-Profile. The org-wide working agreements are on the
beads board (`bd prime`); this file holds the flow and what a change must prove.

## Flow

1. Every piece of work has a GitHub issue and its imported card. Anyone may file an issue; the
   work happens on the card.
2. Plan on the card (what changes, why, the files, the impact) and wait for the owner's approval
   before changing anything.
3. Branch from `origin/main` as `<kind>/<issue>_<slug>` (`feature`, `fix`, `bug`, `chore` or `docs`).
4. Implement and verify (below), then ask the owner to test. Open the pull request only after the
   owner has tested, with `Closes #<n>`.
5. The owner merges. Close the card after the merge and push the board.

Changes that must reach every profile repository are filed once in sparc-validate, which manages the profile fleet.

## What a change must prove

- `cinc-auditor check` passes and loads the number of controls you expect: a profile that loads
  zero controls still validates.
- An exec against a real target or fixture shows the changed controls can fail. A control that
  only ever passes, skips or reports Not Applicable has not been shown to work; explain every skip.
- HDF output is produced and converted with the `hdf` CLI, not custom code.
- No scanner finding is suppressed, and no test is narrowed, without the owner's approval recorded
  with its reason.

## Triage

Every card gets a category, a priority and a matching label. The order is the same on every Risk
Sentinel board, so work that crosses repositories lines up the same way everywhere.

| Order | Category | Priority | Label |
| --- | --- | --- | --- |
| 1 | Security hygiene | P0 | `triage:1-security` |
| 2 | Bug fixes | P1 | `triage:2-bug` |
| 3 | Dependencies blocking other Risk Sentinel work | P2 | `triage:3-blocking` |
| 4a | Features that promote automation and machine-readable enablement | P3 | `triage:4a-automation` |
| 4b | All other features | P3 | `triage:4b-feature` |
| 5 | Tech debt and refactoring | P4 | `triage:5-debt` |
| 6 | Everything else | P4 | `triage:6-other` |

beads has five priority levels, so 4a and 4b share P3, and 5 and 6 share P4. The label keeps
the order within a level: 4a before 4b, and 5 before 6. A card's category says what kind of work it
is, not whether it can start; a blocked card keeps its category and carries the dependency.
