# AI Collaboration Report - Iteration 2

**Period:** 2026-10-11 to 2026-10-20  
**Tools:** Codex (GPT-6 Luna, GPT-6.1 Sol); Claude Code (Opus 5.5, Jaehyuk)

**Evidence note:** Prompt records are selected contributor-supplied inputs, not complete conversation exports. Dates and authorship are stated only where supplied.

## 1. Where AI was used

Soohyun used Codex for recipe-filtering metrics and rules, local SQLite experiments and reports, AI Revision design and implementation, E0–E3 experiments, result analysis, and FastAPI integration. Hyeokjun supplied Codex prompts for pantry/profile and ingredient-suggestion UX, local demo and sharing, and documentation and handover work. Jaehyuk supplied Claude Code prompts about backend-to-Android integration, API/schema and project structure decisions, and Wiki/DAG work. These records establish AI assistance but do not verify line-level implementation authorship for Hyeokjun or Jaehyuk. See the [individual records](AI-Collaboration-Report-Iteration-2-Individual-Records) and [prompt log](AI-Collaboration-Report-Iteration-2-Prompt-Log) for scope and supplied wording.

## 2. Prompt history

The shared prompt log preserves selected contributor wording. Soohyun’s supplied records span October 13–18; Jaehyuk’s span October 11–14 and October 20; Hyeokjun’s stages are dated October 14, 17, 19, and 20. Coverage is not asserted as complete.

## 3. What AI did well

- Filtering work separated reusable pure-Python logic from SQLite experiment execution and produced rule comparisons and match-detail outputs.
- Revision work translated agreed constraints into OpenSpec artifacts, structured inputs and outputs, failure handling, and E0–E3 experiment cases.
- During server integration, AI identified compatibility concerns and proposed preserving the existing name-based endpoint alongside the new API. It also helped define explicit failure categories and tests, and expanded filtering edge-case coverage.
- Clarifying that the garlic conditions must share all other inventory items corrected an earlier mismatch between the proposed experiment conditions.

## 4. Hallucinations and errors

The supplied report records no significant hallucinations or errors for the integration work. This is a contributor assessment, not an independent audit of all sessions. Manual review found an unused helper and improved experiment output by adding original ingredient names so results were easier to inspect. These are recorded as review corrections, not model hallucinations.

## 5. Prompt revisions

The initial garlic-candidate request led to different inventory additions for the two conditions. The revised instruction required identical recipes and inventory except for whole versus minced garlic, with other additions shared. The final E2/E3 setup follows that controlled comparison.

## 6. Manual fixes and why

A reviewer removed `_reason_for_decision()` after confirming it had no callers with a project-wide search. Original ingredient names were also added to experiment output to make results easier to review; this required changes in more locations than expected. Both decisions relied on repository context and human review.

## 7. Takeaway for Iteration 3

Break AI-assisted implementation into smaller, reviewable tasks and use OpenSpec task definitions to constrain changes. Keep experiment inputs controlled and outputs traceable to original data.
