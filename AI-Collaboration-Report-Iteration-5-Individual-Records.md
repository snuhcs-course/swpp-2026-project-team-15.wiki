# Iteration 5 — Individual Contribution Records

[[Team report|AI-Collaboration-Report-Iteration-5]] · [[팀 보고서|AI-Collaboration-Report-Iteration-5-ko]] · [[Contributor prompt log|AI-Collaboration-Report-Iteration-5-Prompt-Log]]

These records summarize the four contributors' AI-assisted work and review. Results describe the runs recorded in their reports.

## Soohyun An

**Tool:** Codex (GPT-6.1 Sol)

### AI-assisted work

Codex instrumented the revision evaluation runner with request checkpoints, budgets, provenance, and distinct records for logical calls and HTTP attempts. Soohyun chose the measurement scope, approved paid runs, and judged revised recipes. Work on an LLM judge also produced a comparator and blinded review worksheets. [Runner PR #27](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/27) · [Judge PR #28](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/28)

### Prompt record and review

Soohyun found that the tests repeated the implementation's mistaken treatment of HTTP 429 responses as retries. The correction separated the counters and kept reference validity independent. A later instruction limited new measurement to sample and attempt records. The report records no significant manual source edits. [Input prompts](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/AI-Collaboration-Report-Iteration-5-Prompt-Log#soohyun-an) · [Counter fix](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/7e68229)

## Hyeokjun Kweon

**Tool:** Codex

### AI-assisted work

Codex implemented Android changes for selection, undo, recipe refresh, and camera orientation, and ran regression checks. Hyeokjun specified that fridge tiles should stay in place on long press, that refresh should hide old cards and restore them on failure, and that both orientations should work during capture before returning to portrait review. [Client PR #30](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/30)

### Prompt record and review

Hyeokjun checked device behavior, supplied a screenshot of a misplaced tutorial highlight, and chose ingredient aliases and revision quality for alpha follow-up. Local comparisons used fixed responses to see how the validator handled a removed canned-corn ingredient reappearing under an alias. The original tester response was unavailable, so these replays establish validator behavior for the fixed cases. [Input prompts](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/AI-Collaboration-Report-Iteration-5-Prompt-Log#hyeokjun-kweon) · [Alpha follow-up PR #33](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/33)

## Ahyoon Choi

**Tool:** Codex (GPT-6)

### AI-assisted work

Codex added Compose previews and refined the fridge, recipe, and profile screens, navigation, and themes. Comparing the merge parents revealed that an added IconButton touch target changed recipe card layout. Ahyoon set the layout requirements and decided which changes to revert. [UI PR #34](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/34)

### Prompt record and review

Ahyoon redirected a failed Kotlin correction to the state variables in the source used by CI. Both Kotlin variants compiled after the correction. The contributor report separately records local DataStore test failures and contains no device-based visual checks. [Input prompts](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/AI-Collaboration-Report-Iteration-5-Prompt-Log#ahyoon-choi) · [CI at the submission checkpoint](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/47336988020)

## Jaehyuk Choi

**Tools:** Claude Code (Opus 5.5) and Codex

### AI-assisted work

Claude Code implemented consent-based crash, application-not-responding, and cooking events. Jaehyuk set the collection scope and reviewed the consent behavior and fields. He also used Claude Code to draft the beta plan and clarified its audience and measures. [Telemetry PR #31](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/31) · [Beta Testing Plan](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Beta-Testing-Plan)

### Prompt record and review

Jaehyuk asked Codex to verify the submission against the current source and to run a clean checkout. The emulator check used scripted responses at the alpha-fix checkpoint `4124662`. After the UI merge, the submission moved to `465f8b7`, with a separate CI run and deployment record. [Input prompts](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/AI-Collaboration-Report-Iteration-5-Prompt-Log#jaehyuk-choi) · [Alpha-fix PR #33](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/33) · [Submission checkpoint deployment](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/47337588133)
