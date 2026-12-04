# Iteration 4 — Individual Contribution Records

These records summarize the Iteration 4 AI-assisted work of Soohyun An, Hyeokjun Kweon, Ahyoon Choi, and Jaehyuk Choi. Prompt excerpts are selected examples, not complete logs. Test results retain their recorded attribution and scope.

[[Team report|AI-Collaboration-Report-Iteration-4]] · [[팀 보고서|AI-Collaboration-Report-Iteration-4-ko]] · [[Contributor prompt log|AI-Collaboration-Report-Iteration-4-Prompt-Log]]

## Soohyun An

**Tool:** Codex (GPT-6.1 Sol)

### AI-assisted work and human decisions

- Planned and implemented a staged crawler for about 500 quick, beginner-friendly and living-alone-oriented recipes. Soohyun set category quotas, decided that same-title candidates could be collected first and reviewed later, and required original records to remain available for deduplication review.
- Directed crawler behavior for DOM and JSON-LD use, empty fields, source tracking, retry and stop conditions, candidate replacement, resumable category quotas, and compact error records. Soohyun reviewed implementation details and requested changes where the plan or behavior did not match the intended process.
- Led recipe title normalization and duplicate review, retaining manual decisions in CSV and HTML review artifacts. Soohyun decided representative IDs, quality exclusions, ingredient mappings, and how unresolved candidates should be recorded. Codex generated and updated mappings and entity files under those decisions.
- Prepared recipe and image data for local validation and deployment. Soohyun requested read-only production comparisons, separate test environments, permission checks, and phase-by-phase release verification. The production environment was not to be changed without the stated checks and approvals.
- Analyzed the current Revision code and experiments for a static evaluation Runner. Codex helped specify the artifact contract, fixtures, resume behavior, request checkpoints and accounting, assumed staples, and separate parsing/structure metrics. Soohyun limited the change to the Runner and required the pre-request checkpoint to be tested for non-interference with Revision behavior.

### Representative clarifications

- Preserve original recipes even when separate IDs may represent the same dish; perform later review rather than discarding source data during collection.
- Replace a failed candidate, but stop and report after three consecutive recipe failures.
- Count a `request_prepared` request without a confirmed response against the HTTP-attempt budget.

### Error and correction

Codex replaced `socket.socket` with a function in `tools/recipe_entities/tests/test_build.py`. CI exposed that this broke `ssl` imports; the failure was reproduced on Python 3.13 and corrected in `be15f4d`. One failed CI run and a follow-up patch were recorded. Repair time was not recorded.

## Hyeokjun Kweon

**Tool:** Codex

### AI-assisted work and human decisions

- Turned Iteration 3 heuristic-evaluation feedback into staged Android changes: direct text and photo entry, undo for deleted ingredients and recognition candidates, side-by-side source photo and editable recognition results, ingredient synonym/processing relationships, recipe search and alternate recommendations, post-cooking inventory cleanup, and recipe-specific AI suggestions.
- Reviewed screenshots and working screens, then requested a fuller visual redesign for the fridge, recipe list/detail and onboarding. He specified icon-based selection of allergies, cooking tools and staples; a denser fridge; bottom sheets for text entry and recognition review; full-screen camera capture; a guided tour through real app tabs; and a short cold-launch animation. He also required existing data and interaction behavior to remain intact.
- Codex connected the requested behavior to existing ViewModels and repositories, prepared tests/device builds, and made follow-up fixes. Hyeokjun's report distinguishes his feature and interaction decisions from AI-authored code and checks.

### Reported verification

The Iteration 4 work record states that 132 JVM tests and 71 physical-device UI tests passed, with seven stored values preserved. It also describes a draft-dismissal defect found during device verification: isolated sheet tests passed, but typed text could be dismissed without confirmation. Codex fixed state observation and added two real-entry integration tests. These are recorded results and were not independently rerun for this report.

### Error and correction

The initial visual implementation did not fully match the reviewed design: onboarding was inconsistent, the fridge was too sparse, and entry presentation differed from the mockup. Hyeokjun specified the missing behavior and Codex revised the UI. A real input flow later exposed the draft-dismissal issue described above. Repair time was not recorded.

## Ahyoon Choi

**Tool:** Codex

### AI-assisted collaboration through dialogue

- Directed Iteration 4 revisions to Requirements and Specifications and Design Documentation, including the YouTube recipe-collection database, functional and nonfunctional requirements, version history, and the relationship between the prebuilt recipe catalog and AI revision.
- Asked to integrate user-flow material into Requirements and Specifications, reflect changes shown in Android screens, merge API references into Design Documentation, and remove obsolete Iteration 2 and standalone Wiki pages plus their navigation references.
- Provided the Iteration 3 heuristic-evaluation findings and identified implemented usability changes. Codex incorporated these and the UAT Cycle 1 results, acceptance readout, findings, evidence limitations, and follow-up schedule into Testing Documentation and the local project schedule.
- Clarified that the After UAT analysis was a separate deliverable, requested evaluator details be removed from the analysis and workbook, and later asked for both artifacts to be deleted. Codex adjusted the Wiki references and removed the separate artifacts.

### Representative prompt clarifications

- “요리 DB는 사전에 구축되어 있는 거잖아” corrected the description of the recipe catalog and AI revision responsibilities.
- “user flow 페이지 없애고, side bar 등 user flow 페이지 참조하는 애들에서도 없애줘.” made the page-removal scope explicit.
- “테스트 도큐먼트는 After~ 페이지 없이도 독립적으로 충분한 내용이 있어야 함.” required UAT analysis to remain complete within Testing Documentation.
- “즉 기여자 3명이 나와야 함” clarified that the report should name all three contributors, including Ahyoon Choi.

### Attribution and scope

The Cycle 1 UAT figures in Testing Documentation describe the recorded evaluator's run. Ahyoon directed how those results should be documented; Ahyoon and Codex did not conduct that UAT as part of the documentation conversation.

## Jaehyuk Choi

**Tool:** Claude Code (Sonnet 5.5, then Opus 5.5)

### AI-assisted work and human decisions

- Replaced the recipe database for the ONE Store release. Jaehyuk fixed the architecture: the phone builds the ingredient list, the server lets the model choose from a stored list of 128 dish names, stored YouTube links are only re-checked for playability at serving time, and the phone shows cards. Claude Code implemented it in [PR #25](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/25) (merged as [1fb701d](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/1fb701d)).
- Directed research-first changes: each issue was reproduced, measured and only then fixed, without fixed pass/fail thresholds. Examples are closed answer choices ([5c6313e](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/5c6313e)), the 36-dish cap ([842b12a](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/842b12a)), recipes structured from the videos ([f59f931](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/f59f931)) and the re-implemented revision ([bc0fb22](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/bc0fb22), [2828d4a](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/2828d4a)).
- Set the merge rule for #24 (Hyeokjun's screens, the new server's data), the scope cuts (drop Shorts, Korean input first) and approved pushes, the server migration to port 80 and the kept auto-deploy ([1e24f05](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/1e24f05)).

### Representative clarifications

- “magicnumber로 판단기준세우지말고 다 수치 보고 해석해” — report all numbers and interpret them instead of pass/fail thresholds.
- “UI는 혁준님 것을 우선하되, 서버동작이 달라져 지원 불가능것만 제외하고, …” — keep Hyeokjun's UI; hide only what the new server cannot support.

### Error and correction

Labels described as hand labels were made by the AI agent, and a "run-to-run variation" claim was really a prompt-variant effect; an independent review caught both and the records were corrected ([58e8121](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/58e8121)). AI edits to hash-protected contributor tests were restored ([98c22b1](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/98c22b1), [77968cb](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/77968cb)). Jaehyuk did not edit code by hand; repair time was not recorded.
