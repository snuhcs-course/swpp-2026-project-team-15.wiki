# Iteration 2 — Individual Contribution Records

[[Team report|AI-Collaboration-Report-Iteration-2]] · [[팀 보고서|AI-Collaboration-Report-Iteration-2-ko]] · [[Contributor prompt log|AI-Collaboration-Report-Iteration-2-Prompt-Log]]

These records consolidate supplied Iteration 2 samples. They describe the evidence available at this checkpoint, not a complete interaction history. Prompt wording is kept in the shared log to avoid duplicating long entries.

## Soohyun An

**Tool:** Codex (GPT-6 Luna, GPT-6.1 Sol)

### AI-assisted work

- Explored the project structure and separated planned work from implemented behavior before changes.
- Implemented and analyzed recipe-filtering experiments, including rules, match details, SQLite data loading, and E0–E2 comparisons.
- Used OpenSpec to specify AI Recipe Revision, then implemented reusable revision logic and experiment execution, structured results, failure handling, and E0–E3 cases.
- Integrated Filtering and Revision with the Recipe Server, maintained API compatibility, and worked through tests, lint, documentation, and prompt analysis.

### Prompt record and review

See the shared prompt log for supplied requests dated October 13–18. It includes analysis-only and documentation-only requests as well as implementation tasks. The supplied report credits compatibility checks, explicit failure categories, and edge-case tests as useful outcomes. Manual review removed an unused helper and added original ingredient names to experiment output for easier inspection. The garlic experiment request was clarified to keep the conditions identical except for garlic form.

## Hyeokjun Kweon

**Tool:** ChatGPT Codex; model version not specified in the supplied record.

Supplied prompt stages cover pantry and profile behavior (October 14), ingredient suggestions (October 17), local demo and sharing (October 19), and documentation and handover work (October 20). The records establish the requested AI assistance, but do not independently verify implementation authorship or completion. See Hyeokjun’s section in the shared prompt log; dates unavailable for individual messages remain unspecified.

## Jaehyuk Choi

**Tools:** Claude Code (Opus 5.5) for the October 11–14 prompts; Codex for an October 20 inspection and documentation session.

Supplied prompts cover backend-to-Android data connection for a local demo, API/schema and project structure choices, Wiki conventions, handover DAG work, and stale Markdown updates. The October 20 entries also describe integration execution and documentation/DAG correction. These prompt records do not establish individual source-code attribution. See Jaehyuk’s section in the shared prompt log for the supplied wording and dates.

### Additional evidence from Hyeokjun’s supplied report

The new report identifies Codex as GPT-6.1 Sol and describes Android client implementation beyond the previously recorded prompt topics: fridge/profile models, DataStore persistence, sorting, ViewModels, screens, autocomplete, ingredient recommendations, and server ingredient-ID integration. It cites commits `943360f`, `546c3a7`, `a3c3b50`, `8ec81b2`, `8d8c545`, and device integration check `ea66220`.

Hyeokjun reports a camera crash fixed manually and verified on a phone, an overgeneralized recommendation review, and a mistaken completion status while a persistence test remained unresolved. He estimates about one additional hour for debugging and review and did not measure time saved. See the prompt log for selected original wording. His next-iteration suggestions are device reproduction notes, pantry-item removal, and a recipe-feedback survey.
