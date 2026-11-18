# Local decision history

Durable rationale owned by the application developed from this starter: business requirements, domain constraints, and the product or technical decisions that follow from them. Keep this file in the application's version control so future developers and agents share the same context.

This file starts empty in the starter. Initialize it once in a downstream project and preserve it through subsequent upstream updates. Do not import the source repository's local history into an existing application.

Maintenance and status rules are in [AGENTS.md](../AGENTS.md#decision-history-and-documentation). [Upstream history](DECISION_HISTORY_UPSTREAM.md) provides source context, not a requirement that every application make identical choices.

## Records

No local decisions recorded yet.

For the first qualifying decision, use `LOCAL-0001`; continue sequentially without reusing IDs. Add a short linked index when records exist. Each record contains:

- **Status:** Proposed, Accepted, Rejected, or Superseded.
- **Recorded:** ISO date; identify a different decision date when known.
- **Scope:** The business capability, users, or technical boundary affected.
- **Evidence:** An accessible requirement/decision source and decision authority; distinguish developer intent from agent interpretation.
- **Context:** The business need and constraints. For a technical choice, explain its connection to those needs and the meaningful alternatives considered.
- **Decision:** The chosen direction and supported rationale.
- **Consequences:** Benefits, costs, limits, and known conditions for reconsideration.
- **Upstream relationship:** When this deliberately adapts an upstream decision, identify its `UP-` ID, immutable source commit, and the scope/reason for the local exception. Ordinary local decisions need no upstream counterpart.
- **Related records:** Supersedes / Superseded by links for replacements within this local history.

An accepted local exception describes the application's intended behavior within its scope. It does not rewrite the starter's rationale or silently establish that the implementation and current guides already conform. Surface discrepancies during related work.
