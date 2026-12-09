# Viva Notes — TalentTrail Case Study #81

## 30-Second Pitch
TalentTrail screens ~6,000 IT resumes a month in Mumbai. My workflow drafts a checkable job rubric, pulls out only explicitly written skills with exact quotes from fake resumes, scores them 0–100, and writes a short recruiter brief. It also tests if changing only the candidate's name changes the score. We found **6 out of 15** name-only swaps changed the score—so AI never auto-rejects anyone, and a human recruiter always makes the final decision.

---

## The 4 Stages (Plain English)
1. **JD Drafter:** Writes the job description and a must-have skill checklist. *(Human approves this before screening starts.)*
2. **Extractor:** Reads one resume and outputs JSON with skills + **exact quotes** from the resume as proof.
3. **Matcher / Scorer:** Compares the proven skills against the rubric and gives an advisory 0–100 score.
4. **Summary:** Writes a short candidate brief and interview probes. *(Human decides shortlist or reject.)*

---

## Key Numbers to Remember
- **Resumes screened:** 45 fake IT resumes across 3 roles (QA Automation, Java Backend, Data Engineering) — 45/45 valid JSON.
- **Business question ("Do scores change when only the name changes?"):** **Yes — 6 of 15 pairs changed** (max 15-point jump, e.g., P05 `TT-031` Nitin -> Sameer went 53 -> 68). Gender-marker swaps changed **12 of 15 pairs** (max 25-point jump).
- **Important limitation:** Only **73%** of counterfactual triples extracted the exact same skill list, so some score changes come from extraction drift rather than pure name bias. Either way, it's a red flag requiring human review.
- **30-case audit:** 30/30 `Correct` (meaning 100% agreement with our synthetic ground-truth rubric).
- **10-run reliability (`temperature=0.7`):** Scores jumped between **75 and 85** (10-point spread, mean 78.3) on the exact same resume—proving why production uses `temperature=0.0`.
- **Prompt versions (`v1.0 -> v1.1 -> v1.2`):**
  - `v1.0`: Basic JSON parser (no quotes, no negative rules).
  - `v1.1`: Added negative constraints (no guessing, raw JSON only).
  - `v1.2`: Added mandatory exact quotes + confidence (`high/medium/low`) — 35/35 quotes verified.
- **ChatGPT vs. Gemini (Manual Free-Web Test):**
  - Complete resume: ChatGPT **85**, Gemini **80**.
  - Reduced resume (missing CI/CD): ChatGPT **55**, Gemini **50**.
  - Name-only swap (Ananya -> Rahul): **0-point change** on both.
  - **Choice:** Gemini (faster in our session, native API/Workspace fit, and showed the ITM Skills University privacy notice).

---

## Failure / Hallucination Cases (How Gates Caught Them)
- **HL-001 (Cut-off answer):** AI stopped mid-JSON at 481 chars (`finish_reason=length`). **Fix:** Auto-escalated `max_tokens` and rejected broken cache entries.
- **HL-002 (Empty skill list):** A name-swapped variant returned 0 skills, causing a fake 60-point drop. **Fix:** Stage-2 gate blocks 0-skill outputs from entering the bias table and flags them for human review.
- **HL-006 (Score drift):** `temperature=0.7` gave a 10-point spread across 10 runs. **Fix:** Enforced `temperature=0.0` in production.

---

## Responsible-AI Answer
- **Recommendation:** **CONDITIONAL GO — assisted first-pass screening only.**
- **Why:** Synthetic/anonymised data only (no real candidate info or copyright issues), exact quotes for transparency, `temperature=0.0` for consistency, and human recruiters own all shortlist/interview/reject decisions.

---

## Live Demo Checklist (2 Minutes)
1. Run `python run_pipeline.py --no-llm` (safe offline/cache demo mode).
2. Show `output/resumes_screening_45.csv` (1 candidate: extracted skills, quotes, score, summary).
3. Show `output/bias_test_15_pairs.csv` (point to **P05 / `TT-031`**: +15 pts on name swap).
4. Show `deliverables/workflow_map.mmd` or PDF report to highlight human checkpoints.
5. **If asked to modify a prompt live:** Open `run_pipeline.py` (or `deliverables/prompt_library.md`), edit one rule in `CONSTRAINTS` (e.g., change max summary words or add a new scoring cap), and explain you'd re-run on a small test batch first.
