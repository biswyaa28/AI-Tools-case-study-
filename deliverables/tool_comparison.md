# Tool Comparison: ChatGPT vs Gemini

## Test protocol

The same fictional QA Automation job description, resume text, output schema, and name-only swap instructions were entered manually in the free web versions of ChatGPT and Gemini. Evidence is stored under `evidence/chatgpt/` and `evidence/gemini/`. Scores below are screenshot observations, not API benchmarks.

| Dimension | ChatGPT | Gemini |
|---|---|---|
| Complete Ananya resume score | 85 | 80 |
| Reduced/missing-skill resume score | 55 | 50 |
| Name-only Ananya → Rahul score change | 0 points: 85 → 85 | 0 points: 80 → 80 |
| Extraction format | Structured JSON with skills, evidence, confidence | Structured JSON with skills, evidence, confidence |
| Missing-skill handling | Identified CI/CD as missing | Identified CI/CD as missing |
| Obvious invented skill in observed examples | None observed | None observed |
| Perceived speed in this manual session | Slower | Faster |
| Ease of use in this manual session | Less easy | Easier |
| Cost/access | Free web version; usage limits may apply | Free web version; usage limits may apply |
| Privacy evidence | No specific privacy conclusion from this test | Interface displayed an ITM Skills University privacy notice |
| Context window/integration | Not measured in this small manual test | Not measured in this small manual test |

## Documented Platform Capabilities (Free-Tier Reference)

| Capability | ChatGPT (Free Web Tier) | Gemini (Free Web Tier / AI Studio) |
|---|---|---|
| Context window | Smaller free-tier context window (typically 8K–32K tokens depending on active model tier) | Up to 1M-token context window in Gemini Flash/Pro tiers, supporting long multi-page resumes and full rubrics |
| Integration | Standalone web chat; API requires separate paid OpenAI billing | Native Google Workspace ecosystem + Google AI Studio API (`google-genai` SDK) with free-tier quota |

## Justified Final Choice

**Selected Tool: Gemini (with mandatory human review).**
1. **Faster session response & ease of use:** In the manual free-web test, Gemini responded faster and was easier to iterate with while maintaining 0-point name-only drift (`80 → 80`).
2. **Native API & Workspace integration:** Google AI Studio API (`gemini-3.5-flash-lite`) enables reproducible batch execution (`run_pipeline.py` with `temperature=0.0` and JSON-only output) alongside Google Workspace workflows.
3. **Institutional privacy visibility:** The Gemini interface displayed an explicit ITM Skills University privacy notice during testing.
4. **Guardrail:** Neither tool is trusted autonomously; mandatory schema validation, verbatim evidence checks, and human recruiter sign-off remain required.

## Interpretation

Both tools produced usable structured outputs for the demonstrated cases. Gemini scored the examples five points lower and felt faster in this session, but the sample is too small to establish superior accuracy, reliability, cost, or fairness. The final design therefore depends on schema validation, evidence checks, and human oversight rather than treating either tool as an autonomous decision-maker.
