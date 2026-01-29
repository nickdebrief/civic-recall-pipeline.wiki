**Making Decisions Inspectable After the Fact**

This page describes how the civic-recall-pipeline produces audit outputs and how those outputs are intended to be read and reviewed.

The goal is not real-time intervention, but post-hoc accountability.

⸻

**Purpose of Audit Outputs**

Audit outputs exist to answer a simple set of questions:
	•	What decisions were made?
	•	When were they made?
	•	By which rule or stage?
	•	With what effect on the submission?

The reference model assumes that accountability most often occurs after a decision has taken place.

⸻

**Types of Audit Outputs**

The pipeline produces two complementary forms of audit output:
	1.	Machine-readable logs
	2.	Human-readable summaries

Each serves a different audience and purpose.

⸻

**Machine-Readable Audit Log**

The machine-readable audit log records:
	•	the submission identifier,
	•	the sequence of stages applied,
	•	the outcome at each stage,
	•	any rule or threshold invoked,
	•	timestamps for each decision.

This log is designed to be:
	•	structured,
	•	consistent,
	•	and suitable for automated analysis or aggregation.

It enables reviewers to identify patterns such as:
	•	repeated exclusions,
	•	stage-specific bottlenecks,
	•	or rule interactions over time.

⸻

**Human-Readable Audit Summary**

The human-readable summary translates the audit log into plain language.

It is intended for:
	•	non-technical reviewers,
	•	journalists,
	•	oversight bodies,
	•	and affected submitters.

A typical summary answers:
	•	Was the submission admitted to recall?
	•	If not, why?
	•	If so, how was it scored or ranked?
	•	Which stage determined the outcome?

The summary prioritises clarity over completeness.

⸻

**Reviewability by Design**

The pipeline is structured so that:
	•	each stage produces a trace,
	•	no outcome occurs without a recorded reason,
	•	and silence is not treated as a valid outcome.

Review does not require access to:
	•	internal models,
	•	proprietary algorithms,
	•	or platform-specific infrastructure.

Only the documented rules and their application are required.

⸻

**Distinguishing Review from Appeal**

This reference model distinguishes between:
	•	Review — examining what occurred and why
	•	Appeal — challenging whether a decision should stand

The pipeline itself supports review by producing evidence.
Appeal mechanisms are outside the scope of this repository.

⸻

**Systemic vs Individual Review**

Audit outputs support two levels of analysis:

Individual Review

Focused on a single submission and its decision path.

Systemic Review

Focused on aggregate behaviour across many submissions, such as:
	•	exclusion rates,
	•	rule usage frequency,
	•	or stage-level effects.

Both are considered valid and necessary forms of accountability.

⸻

**Design Constraints**

The audit layer is intentionally constrained:
	•	it does not judge correctness,
	•	it does not enforce outcomes,
	•	it does not prescribe remedies.

Its function is to make judgment possible by others.

⸻

**Why Post-Hoc Audit Matters**

Many accountability gaps can arise from explicit decisions, but from:
	•	silent exclusions,
	•	opaque prioritisation,
	•	or untraceable rule interactions.

This model demonstrates that even simplified systems can produce audit artifacts sufficient for meaningful external review.

⸻

**Closing Note**

Auditability is treated here as a structural property, not a discretionary feature.

If a decision affects visibility, ranking, or inclusion,
then the path to that decision should be reconstructible.

This page describes one way to make that reconstruction possible.

This page assumes familiarity with the pipeline stages described in [[Reading the Pipeline]].

Next: [[Design-Trade‐Offs-&-Limitations]]
