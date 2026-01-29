**How to Interpret This Reference Model**

This page explains how to read the civic-recall-pipeline reference implementation and how its components relate to one another.

The pipeline is intentionally simple. Its purpose is not to optimise outcomes, but to make decision structure visible.

⸻

**Conceptual Overview**

The pipeline models a generic decision flow used by many civic or public-interest information systems:

Submission → Recall → Eligibility → Scoring → Ranking → Output

Each stage is explicit, logged, and inspectable.

The key design principle is that no material decision happens implicitly.

⸻

**Stage 1 — Submission**

A submission represents any item of information entering the system, such as:
	•	a report,
	•	a complaint,
	•	a document,
	•	a public-interest disclosure,
	•	or contextual material relevant to accountability.

At this stage, no judgment is made about quality, importance, or impact.
The system records only that the submission exists.

⸻

**Stage 2 — Recall**

Recall determines whether a submission enters the candidate set for further consideration.

This stage answers a narrow question:

Is this item eligible to be considered at all?

In the reference model:
	•	recall admission is rule-based,
	•	exclusions are explicit,
	•	and every exclusion is logged with a reason.

Recall is intentionally separated from ranking to avoid silent suppression.

⸻

**Stage 3 — Eligibility Filtering**

Eligibility applies narrow, predefined rules to submissions that have entered recall.

Examples include:
	•	completeness checks,
	•	scope boundaries,
	•	clearly defined exclusions (e.g. spam or duplication).

Crucially:
	•	eligibility rules are documented,
	•	they are applied consistently,
	•	and they are distinct from subjective judgment.

⸻

**Stage 4 — Scoring**

Scoring assigns structured signals to eligible submissions.

In the reference model, scoring is deliberately simple and transparent.
It exists to illustrate that scoring can be logged and explained, even when simplified.

Scores do not remove content from the system.
They only influence ordering.

⸻

**Stage 5 — Ranking**

Ranking orders submissions for presentation or further review.

The model demonstrates that:
	•	ranking is a separate decision from recall,
	•	demotion is not exclusion,
	•	and ordering decisions can be audited after the fact.

Ranking logic is visible and inspectable.

⸻

**Stage 6 — Output & Audit**

The output stage produces:
	•	a ranked list,
	•	a machine-readable audit log,
	•	and a plain-language summary of decisions taken at each stage.

This allows an external reviewer to answer questions such as:
	•	Why was this included?
	•	Why was this ranked here?
	•	Which rule applied?
	•	At what stage did a decision occur?

⸻

**Design Emphasis**

This pipeline is designed to show that:
	•	visibility decisions can be decomposed,
	•	discretion can be bounded,
	•	and accountability does not require disclosure of proprietary systems.

The model prioritises clarity over sophistication.

⸻

**How to Use This Model**

Readers may use this repository to:
	•	compare it against existing systems,
	•	test alternative rule sets,
	•	discuss accountability trade-offs,
	•	or teach system design principles.

It is intentionally incomplete and adaptable.

**Important Note**

This pipeline is a reference artifact, not a normative standard.

Different systems may reasonably adopt different rules or priorities.
What matters here is that decisions are explicit, reviewable, and documented.

For how these stages are reviewed after execution, see [[Audit Outputs & Review]]