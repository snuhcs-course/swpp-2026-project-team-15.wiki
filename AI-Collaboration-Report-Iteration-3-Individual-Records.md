# Iteration 3 — Individual Contribution Records

[[Team report|AI-Collaboration-Report-Iteration-3]] · [[팀 보고서|AI-Collaboration-Report-Iteration-3-ko]] · [[Contributor prompt log|AI-Collaboration-Report-Iteration-3-Prompt-Log]]

These records describe each contributor's AI-assisted work and review during Iteration 3. Input prompts are kept in the shared Wiki log. Test results refer to the runs at the referenced checkpoints.

## Soohyun An

**Tool:** Codex (GPT-6.1 Sol)

### AI-assisted work

- Generated refrigerator-and-chef-hat launcher artwork from an attached icon draft, with a light sage refrigerator and transparent background.
- Requested a separate green gradient background using `0xFF105E0F`, 1024×1024 outputs, and a composite of the foreground and background.
- Refined alignment by specifying the refrigerator as the reference rather than the tilted chef hat.

Android launcher resources were added in [c3b2f06](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/c3b2f06). The adaptive icon separates `ic_main_background` and `ic_main_foreground`, and the commit connects the normal and round launcher aliases in `AndroidManifest.xml`. A later client commit, [a3166e8](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/a3166e8), switches those references to `ic_launcher` and `ic_launcher_round`; the `ic_main` resources remain in the repository.

### Prompt record and review

See [[Soohyun's input prompts|AI-Collaboration-Report-Iteration-3-Prompt-Log#soohyun-an]] for the November 3 session. The requests progress from color and transparency to background generation, dimensions, alignment, and compositing. After asking for centered artwork, Soohyun specified refrigerator-based alignment and then noted that it still looked off-center.

## Hyeokjun Kweon

**Tool:** Codex (GPT-6.1 Sol)

### AI-assisted work

- Implemented inventory deletion and bulk selection, local persistence, recommendation refresh after inventory changes, and arrival/alphabetical/category sorting.
- Drafted category, icon, and background-color mappings for 560 ingredients and connected Android vector icons to ingredient displays.
- Updated onboarding layout, ingredient badges, and light/dark themes with system and user selection.
- Connected the current name-based recipe list and ID-based AI revision API, including repeat requests, session caching, original/revised display, and regression tests.

Code includes `FridgeViewModel.kt`, `IngredientPresentation.kt`, `CloudRecipeRevisionSession.kt`, and `CloudRecipeRevisionTest.kt` in [a3166e8](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/a3166e8). Tests cover inventory identity and order, stale responses, repeat AI requests, list-error independence, and quantity preservation when responses are merged.

### Prompt record and review

See [[Hyeokjun's input prompts|AI-Collaboration-Report-Iteration-3-Prompt-Log#hyeokjun-kweon]] for November 2–3. Hyeokjun developed the initial ideas and icon categories, decided the sorting options, and reviewed and adjusted the generated mapping draft. The three-mode sorting clarification added arrival order explicitly; `FridgeAddedOrderTest.kt` checks that retained ingredients keep their positions across pantry edits and repository reloads.

Codex repaired calls to an unavailable local API, a revision button that stayed disabled after success, ordinary-list errors that blocked AI requests, and missing quantities during response merging. At the recipe-interaction checkpoint, 95 Android JVM tests and seven phone recipe-UI tests passed. A separate live-server list check passed and displayed 20 recipes. Build and lint succeeded, with zero lint errors, 36 warnings, and one hint. The corrected PR #18 CI passed server, Android, and ARM checks; the server result was 281 passed and two skipped. These results belong to separate runs and are not added together. Time savings were not measured.

Codex also changed the protected `FridgeInventoryTest.kt`, causing the policy check to fail. [9b0ce06](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/9b0ce06) restores the original and moves the added case to `FridgeBulkRemovalTest.kt`. AI review and rendering found a button-color pairing with 2.5435:1 contrast; Codex changed the paired theme colors. A UI test failed to compile because `DpRect.center` did not exist; Codex replaced it with averaged bounds. These errors required follow-up edits and verification; repair time was not recorded.

Hyeokjun corrected autocomplete errors and adjusted code after AI implementation. He checked layout, recipe requests, and server connectivity on a phone and revised the requested menu position. Codex performed the protected-test, contrast, and API-property repairs above.

## Ahyoon Choi

**Tool:** Codex. Code annotations identify GPT-6 Luna Medium for configuration and GPT-6 for the new static-image tests.

### AI-assisted work

- Replaced custom environment-file parsing with `python-dotenv`, preserving process-environment precedence.
- Updated tool dependency configuration and CI commands; pytest and Ruff are in the final `dev` dependency group.
- Moved recipe-image storage defaults to `server/static/images/recipes` and updated server mounting, tool configuration, Docker, and Compose settings. Removed BlurHash generation and its dependency.
- Expanded offline tests for models, cache, configuration, search, sheets, processing, and asset mapping, plus server static-image path and response tests.

Related commits are [77ede59](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/77ede59), [26df420](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/26df420), [d66be20](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/d66be20), and [f02c996](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/f02c996). These follow-up changes are on `feat/iter3-recipe-server`, beyond the `41b2b7c` main checkpoint.

### Prompt record and review

See [[Ahyoon's input prompts|AI-Collaboration-Report-Iteration-3-Prompt-Log#ahyoon-choi]] for November 3 and 6. The download-removal request initially left the boundary between automatic downloads and browser previews unclear. Ahyoon narrowed it to automatic download code and separately requested removal of BlurHash.

The seven tool-test modules mock HTTP and waits to exercise cache reuse, forced refresh, retries, and quota handling offline. Processing tests cover EXIF rotation, supported extensions, reprocessing, and attribution merging. Server tests check the default directory and the bytes and content type served through `/recipe-images`.

Codex first added checks to protected `server/tests/test_main.py`; `scripts/check_integration_policy.py` rejected the change. [69bfa66](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/69bfa66) restores that file and moves the checks to `test_recipe_image_static.py`. Another generated test called `mkdir` on an existing `tmp_path`; removing the redundant call resolved its failure.

After corrections, Ahyoon recorded 50 tools tests and three server image-related checks passing. The new static-image module itself contains two test functions. The full server run had nine failures: eight from missing `sh` on Windows and one temporary-CSV permission error that passed on an individual rerun. This was not a clean full-server pass. Corrections required reruns and follow-up commits; repair time was not recorded.

## Jaehyuk Choi

**Tools:** Claude Code (Opus 5.5, Sonnet 5.5), October 26–November 6.

### AI-assisted work

- Planned recognition research around short refrigerator sweeps, frame quality, upload size, and on-device selection.
- Implemented time-bin frame selection and multi-image recognition support in the Android client and server.
- Developed compact recipe-revision requests, ingredient-availability checks, dish-name prescreening, configurable seasoning assumptions, and an optional retry with feedback.
- Added research runners, case manifests, scoring/checking code, and regression tests for the recognition and revision changes.

The changes are in [PR #14](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/14), [PR #15](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/15), and [PR #19](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/19). `SweepSelector.kt` selects the sharpest frame in each time bin and applies a median-based blur gate. `server/recipe_revision/pipeline.py` connects prescreening, model calls, post-checking, optional retry, and completion of change lists. These files identify Claude Code assistance and Jaehyuk's review in their attribution comments.

### Prompt record and review

See [[Jaehyuk's input prompts|AI-Collaboration-Report-Iteration-3-Prompt-Log#jaehyuk-choi]] for the report-period selections. Jaehyuk refined the research scope from general revision improvements to token efficiency and robustness, requested local experiments, and required configurable seasoning assumptions. He also asked for experiments before deciding whether to integrate ingredient-name embeddings.

`test_multi_image.py` checks multi-view provider calls, deduplication, compatibility with single-image requests, and request limits. `test_revision_steps.py` checks prescreen refusal without a model call and rejection of invalid revisions. `test_revision_retry.py` checks that retry is disabled by default and makes at most one additional call when enabled. These tests establish implemented checks, not measured live-model quality.
