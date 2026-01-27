**This page documents the evolution of design decisions within the civic-recall-pipeline reference model.**

The purpose of this log is to:
	•	record why design choices were made,
	•	make changes traceable over time,
	•	and support review, critique, and comparison.

This is a living document. Entries are descriptive, not justificatory.

⸻

**Versioning Philosophy**

The project follows conceptual versioning, not feature velocity.

Version numbers reflect:
	•	clarity of structure,
	•	stability of core principles,
	•	and completeness of documentation.

They do not indicate production readiness.

⸻

**v0.1 — Initial Public Reference Release**

Status: Current
Date: Initial public release

Scope

Version 0.1 establishes a minimal, inspectable reference model for a civic-content ranking pipeline.

It intentionally prioritises:
	•	legibility over performance,
	•	explicit structure over optimisation,
	•	auditability over automation complexity.

⸻

**Core Design Decisions Introduced in v0.1**

_1. Explicit Stage Separation_
The pipeline is decomposed into four named stages:
	•	Recall
	•	Eligibility
	•	Scoring
	•	Ranking

This separation was introduced to avoid:
	•	conflation of exclusion with ranking,
	•	ambiguity around where decisions occur,
	•	and post-hoc rationalisation of outcomes.

⸻

_2. Recall as a Distinct Concept_
Recall is treated as a separate admission stage, distinct from eligibility or ranking.

This decision reflects the observation that:
	•	many systems implicitly suppress material before scoring,
	•	such suppression is often invisible to reviewers,
	•	and entry itself is a consequential decision.

Recall in this model does not imply endorsement or amplification.

⸻

_3. Narrow Eligibility Exclusions_
Eligibility exclusions are limited to high-confidence categories (e.g. spam, legal prohibition).

This constraint was adopted to:
	•	reduce discretionary exclusion,
	•	make exclusions explainable,
	•	and preserve material for contextualisation where possible.

⸻

_4. Transparent Scoring with Named Factors_
Scoring uses explicit factors and optional multipliers.

This design choice:
	•	avoids opaque composite scores,
	•	allows reviewers to see trade-offs,
	•	and supports reconstruction of outcomes.

Engagement-based metrics are intentionally excluded in v0.1.

⸻

_5. Audit-First Architecture_
Audit outputs are treated as first-class artifacts, not debug traces.

Each stage produces:
	•	a machine-readable audit log entry,
	•	with a corresponding human-readable explanation.

This decision reflects the project’s emphasis on post-hoc review.

⸻

_6. Human-Readable Summary Generation_
Alongside raw logs, v0.1 includes a plain-language audit summary.

This was introduced to ensure:
	•	non-technical reviewers can assess outcomes,
	•	explanations are not limited to engineers,
	•	and auditability extends beyond raw data access.

⸻

**Design Decisions Explicitly Deferred**

The following topics are intentionally out of scope for v0.1:
	•	Machine-learning models
	•	Personalisation or behavioural prediction
	•	Real-time moderation workflows
	•	Scale, latency, or cost optimisation
	•	User interface design
	•	Legal compliance claims

Deferral is documented to avoid implicit assumptions.

⸻

**Known Limitations (v0.1)**
	•	The model is illustrative, not comprehensive.
	•	Scoring factors are simplified.
	•	No appeal workflow is implemented beyond logging.
	•	No adversarial testing is included.
	•	Governance structures are not encoded.

These limitations are acknowledged by design.

⸻

**Planned Directions (Non-Binding)**

Future versions may explore:
	•	Expanded documentation and examples
	•	Alternative recall bucket designs
	•	Comparative scoring schemes
	•	Appeal and review workflows
	•	Versioned policy mappings
	•	Formal test fixtures for audit review

No roadmap implies obligation or endorsement.

⸻

**Change Discipline**

All future changes should document:
	•	what changed,
	•	why it changed,
	•	and what assumptions were affected.

Breaking conceptual changes should increment the minor version.

⸻

**Closing Note**

This change log exists to make design evolution visible, not to present the model as final or authoritative.

The repository is intended to support:
	•	examination,
	•	comparison,
	•	and informed discussion about how civic information systems can be structured.
