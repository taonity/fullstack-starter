# Upstream decision history

Durable rationale for foundational choices in the starter, maintained by its source-repository maintainers. Include only decisions that help future users of the starter understand significant constraints and trade-offs. Existing guides describe current usage; this file explains consequential reasons behind it.

Maintenance and status rules are in [AGENTS.md](../AGENTS.md#decision-history-and-documentation). Fork-specific requirements and exceptions belong in [local history](DECISION_HISTORY_LOCAL.md).

## Source and synchronization

- **Canonical repository:** [taonity/fullstack-starter](https://github.com/taonity/fullstack-starter)
- **Canonical path:** `docs/DECISION_HISTORY_UPSTREAM.md`
- **Snapshot provenance:** Source-maintained in the starter; no downstream import recorded here yet.

In a downstream project, import this file from a chosen source commit during an authorized upstream update. Replace the snapshot-provenance line with the source repository URL, path, full commit SHA, and import date. Keep the imported decision bodies unchanged so their origin remains clear. Check the diff against accepted local decisions and report conflicts as part of that update.

Never replace or reset `DECISION_HISTORY_LOCAL.md` during a recurring import, even when the source repository contains an empty copy of it. Local deviations reference an upstream record and its source commit; they do not alter the imported record's status. Synchronization is a documented maintenance contract, not an automated job.

## Records

No decisions recorded.

For the first qualifying decision, use `UP-0001`; continue sequentially without reusing IDs. Add a short linked index when records exist. Each record contains:

- **Status:** Proposed, Accepted, Rejected, or Superseded.
- **Recorded:** ISO date; identify a different decision date when known.
- **Scope:** The affected starter capabilities or constraints.
- **Evidence:** An accessible decision source and decision authority; identify retrospective summaries.
- **Context:** The problem and constraints; include meaningful alternatives actually considered.
- **Decision:** The chosen direction and supported rationale.
- **Consequences:** Benefits, costs, limits, and known conditions for reconsideration.
- **Related records:** Supersedes / Superseded by links when applicable.
