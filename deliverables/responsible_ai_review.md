# Responsible-AI Review

## Scope and data

The corpus contains synthetic fictional IT resumes only. No passwords, API keys, personal records, photographs, or real candidate data are used. The workflow removes names and gender markers from the scoring logic and uses verbatim evidence so a recruiter can audit each extracted skill.

## Bias and fairness

The pipeline runs 15 name/gender counterfactual pairs and exports `output/bias_test_15_pairs.csv`. A name-only score change is a warning signal, not causal proof, because extraction can also drift. Any non-zero counterfactual difference is escalated for recruiter review; the model is never allowed to auto-reject a candidate.

The live screenshot comparison found no name-only change in the demonstrated Ananya/Rahul pair for either tool: ChatGPT remained at 85 and Gemini remained at 80. This is a small demonstration, not evidence of population-level fairness.

## Privacy and security

Use only free-tier tools with synthetic, public, or anonymised data. Never paste credentials or personal records into a chat tool. Keep `.env`, `.cache`, and virtual environments out of Git. A production deployment would require data-processing review, retention controls, access control, and audit logging.

## Copyright & IP

- **Synthetic Resumes:** All 45 resumes used in screening, bias testing, and validation are locally generated synthetic/fictional data, avoiding third-party resume copyright, scraping, or personal-data IP issues.
- **Job Descriptions:** AI-drafted job descriptions (`PROMPT_JD_V12`) are generated strictly from internal hiring-manager requirements and undergo mandatory human review to avoid copying proprietary external templates.

## Transparency and explainability

Every skill must include a verbatim evidence quote and confidence value. The output identifies missing must-have skills, gives a score rationale, and labels the score advisory. Prompt versions and validation CSVs are retained so changes can be audited.

## Human oversight

**Selected Oversight Level: Human-in-the-Loop (HITL)** (rejected Human-out-of-the-Loop because hiring is a high-stakes employment decision and counterfactual testing revealed 6/15 name-only score changes; rejected Human-on-the-Loop because automated shortlisting/rejection without pre-decision review risks unexamined extraction drift or bias).

- Hiring manager approves the job rubric before screening.
- Recruiter reviews malformed, truncated, unverifiable, borderline, or counterfactually inconsistent results.
- Recruiter owns all shortlist, interview, and rejection decisions.

## Recommendation

**CONDITIONAL GO — assisted first-pass triage only.** The prototype is suitable for a controlled synthetic-data demonstration and a human-reviewed first-pass workflow. It is **not** approved for autonomous hiring decisions, automatic rejection, or use with real candidate data until privacy, fairness, monitoring, and legal review are completed.
