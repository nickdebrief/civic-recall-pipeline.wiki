**A guide for regulators, journalists, policy reviewers, and oversight bodies**

⸻

**Purpose**

This guide is designed for readers who want to understand what this repository demonstrates without reading all code or documentation.

No technical background is required.

⸻

**Minute 0–5: Orientation**

Read
	•	README → Overview
	•	README → For press & regulators

Goal
	•	Understand what the project claims to be
	•	Understand what it explicitly does not claim

Ask:

Is this presented as a reference model rather than a description of a real system?

⸻

**Minute 5–10: The Pipeline Shape**

Read
	•	README → Pipeline Stages
	•	View the 4-stage diagram (Recall → Eligibility → Scoring → Ranking → Audit Log)

Goal
	•	Understand the separation of stages
	•	Note where exclusions happen (and where they do not)

Ask:

Where does the system decide who gets considered?

⸻

**Minute 10–15: Auditability**

Read
	•	/docs/ → example audit log (JSON)
	•	/docs/ → audit summary (plain English)

Goal
	•	See how individual decisions are recorded
	•	Confirm that every outcome has an explanation

Ask:

Could an external reviewer reconstruct what happened to a single submission?

⸻

**Minute 15–20: Design Intent**

Read
	•	Wiki → Design Trade-Offs & Limitations
	•	Wiki → Status & Intended Use

Goal
	•	Understand what the model intentionally leaves out
	•	Confirm that simplicity is deliberate, not accidental

Ask:

What values are being optimized here — and which are not?

⸻

**Minute 20–25: Comparison Context**

Read
	•	Wiki → Comparing This Model to Real Systems

Goal
	•	Situate the model relative to common industry practices
	•	Note differences without assuming claims about real platforms

Ask:

Are the contrasts framed structurally rather than accusatorily?

⸻

**Minute 25–30: Oversight Questions**

Read
	•	Wiki → Questions for Reviewers

Goal
	•	Use the repository as a thinking aid
	•	Apply its questions to other systems under review

Ask:

If a real system could not answer these questions, why not?

⸻

**What You Should Have After 30 Minutes**

You should be able to say:
	•	what the model demonstrates
	•	what problems it is addressing
	•	what kinds of accountability artifacts it produces
	•	what questions it raises for real-world systems

You are not expected to agree with it.

You are expected to understand it.

Begin with Reading the Pipeline for a concrete walk-through of the model.

⸻

**Closing Note for Reviewers**

This repository is not an argument.
It is an example.

Its value lies in making certain design choices visible, discussable, and reviewable — especially in domains where such choices are often hidden behind complexity or scale.

Next: [[Reading the Pipeline]]
