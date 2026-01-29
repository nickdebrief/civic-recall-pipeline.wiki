What This Reference Model Does — and Does Not — Attempt to Solve

This page outlines the deliberate design trade-offs and known limitations of the civic-recall-pipeline reference model.

This page complements the structural description in [[Reading the Pipeline]].

The intent is to clarify scope, not to claim completeness.

⸻

**Simplicity as a Design Choice**

The pipeline is intentionally simple.

This serves several purposes:
	•	to make decision stages legible,
	•	to reduce interpretive ambiguity,
	•	and to allow non-technical reviewers to follow outcomes.

The trade-off is that the model does not attempt to capture:
	•	real-world scale,
	•	production constraints,
	•	or high-throughput optimisation.

⸻

**Determinism vs Adaptivity**

The reference pipeline favours explicit, deterministic stages over adaptive or self-modifying behaviour.

Benefits:
	•	predictable outcomes,
	•	stable audit traces,
	•	easier review.

Limitations:
	•	reduced responsiveness to changing contexts,
	•	no learning or dynamic re-weighting,
	•	no automatic correction of bias.

This choice reflects a prioritisation of inspectability over optimisation.

⸻

**Transparency vs Performance**

Highly transparent systems often incur performance costs.

This model assumes:
	•	full logging,
	•	stage-by-stage traceability,
	•	and retained decision context.

In real systems, such practices may:
	•	increase storage requirements,
	•	add processing overhead,
	•	or slow decision throughput.

These trade-offs are not optimised away here.

⸻

**Rule Explicitness vs Flexibility**

Rules in the pipeline are explicit and narrowly defined.

This reduces:
	•	interpretive discretion,
	•	undocumented exceptions,
	•	and silent overrides.

However, it also limits:
	•	contextual nuance,
	•	discretionary judgment,
	•	and case-by-case flexibility.

The model shows how rules can be made explicit, not how all judgment should be mechanised.

⸻

**Absence of Enforcement Logic**

The pipeline records and explains decisions but does not enforce:
	•	rights,
	•	remedies,
	•	or corrective action.

Enforcement mechanisms are considered external to the model.

This separation is intentional, reflecting the distinction between:
	•	making decisions visible and
	•	deciding what should happen next.

⸻

**Human Oversight Is Assumed, Not Implemented**

The model assumes the existence of:
	•	human review,
	•	institutional oversight,
	•	or external accountability processes.

It does not simulate:
	•	reviewer workflows,
	•	escalation paths,
	•	or dispute resolution procedures.

These are treated as governance concerns rather than pipeline logic.

⸻

**No Claims About Real-World Compliance**

This reference model does not claim compliance with:
	•	specific legal frameworks,
	•	regulatory regimes,
	•	or policy obligations.

It is designed to be compatible with review and oversight practices, not to substitute for them.

Any mapping to legal or policy requirements is left to the reader.

⸻

**Known Gaps**

The model does not address:
	•	adversarial behaviour,
	•	coordinated manipulation,
	•	content authenticity verification,
	•	or jurisdiction-specific obligations.

These omissions are intentional to preserve clarity of the core pipeline concepts.

⸻

**Why These Trade-Offs Matter**

Every accountability system embodies trade-offs.

By making these trade-offs explicit, the reference model:
	•	avoids overclaiming,
	•	invites critical evaluation,
	•	and encourages informed adaptation.

The purpose is not to present an ideal system, but a readable one.

**Closing Note**

Limitations do not undermine the value of a reference model.

They define its boundaries.

This page exists to ensure that the boundaries of the civic-recall-pipeline are clear, deliberate, and reviewable.

Next: [[Comparing This Model to Real Systems (Without Naming Them)]]

