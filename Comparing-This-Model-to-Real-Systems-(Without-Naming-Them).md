**Purpose of This Page**

This page helps readers understand how the Civic Recall Pipeline compares to common characteristics of large-scale, real-world content ranking systems — without naming, accusing, or reverse-engineering any specific platform.

The goal is not exposure, but orientation: to make design choices legible by contrast.

⸻

**Scope and Limits of Comparison**

This comparison is structural, not empirical.
	•	It does not claim insight into proprietary systems
	•	It does not describe how any named platform operates
	•	It does not attempt behavioral prediction or inference

Instead, it highlights design patterns that are widely discussed in academic, regulatory, and policy literature.

⸻

**Key Areas of Difference**

_1. Recall vs. Engagement-Driven Candidate Selection_

This model
	•	Treats recall as a distinct, explicit stage
	•	Admits candidates via quotas and buckets
	•	Prioritizes inclusion of material public-interest submissions

Many real systems
	•	Blend recall with early ranking or prediction
	•	Use engagement proxies to determine visibility eligibility
	•	May exclude low-reach or low-prediction content before scoring

Implication
	•	In this model, being considered is a protected step
	•	In many systems, consideration itself may be conditional

⸻

_2. Narrow Exclusions vs. Broad Quality Filtering_

This model
	•	Applies exclusions only for high-confidence reasons
	•	Logs exclusions with explicit rules and explanations
	•	Avoids “quality” as a vague gating mechanism

Many real systems
	•	Use composite quality, safety, or integrity scores
	•	Apply thresholds that may be difficult to explain post hoc
	•	May exclude content without individual notice

Implication
	•	This model favors contestability over automation efficiency

⸻

_3. Transparent Scoring vs. Opaque Optimization_

This model
	•	Uses named, inspectable scoring factors
	•	Records all multipliers and demotions
	•	Avoids engagement or revenue optimization

Many real systems
	•	Optimize for multiple, often competing objectives
	•	Use learned representations or latent variables
	•	May not expose factor-level explanations

Implication
	•	This model prioritizes explainability over predictive power

⸻

_4. Audit Logs as First-Class Outputs_

This model
	•	Treats audit logs as primary artifacts
	•	Generates both machine-readable and human-readable records
	•	Assumes post-hoc review is expected, not exceptional

Many real systems
	•	Log extensively for internal purposes
	•	Do not expose decision trails externally
	•	Often lack user-facing explanations

Implication
	•	This model assumes accountability is a design requirement

⸻

**Why This Comparison Matters**

The purpose of this contrast is not to argue superiority, but to show that:
	•	alternative design choices are possible
	•	explainability does not require disclosure of trade secrets
	•	claims of “inevitable opacity” are often design preferences, not technical necessities

This repository exists to make those alternatives concrete.

⸻

**What This Page Is Not**
	•	❌ A critique of any named platform
	•	❌ A compliance checklist
	•	❌ A demand for identical implementation

It is a reference lens, not a judgment.

For questions reviewers may wish to ask when applying this comparison, see: [[Questions for Reviewers]]