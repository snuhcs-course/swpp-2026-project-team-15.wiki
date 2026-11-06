# AI Collaboration Report - Iteration 3

**Period:** 2026-10-26 to 2026-11-06
**Tools:** Codex (GPT-6.1 Sol: Soohyun, Hyeokjun; GPT-6 Luna, GPT-6: Ahyoon); Claude Code (Opus 5.5, Sonnet 5.5: Jaehyuk).

**Evidence note:** Prompt records are selected contributor-supplied inputs, not complete conversation exports. Dates and authorship are stated only where supplied.

## 1. Where AI was used

- **Launcher artwork — Soohyun, Codex (GPT-6.1 Sol):** Generated and refined the refrigerator-and-chef-hat icon and background. Android resources were added in [c3b2f06](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/c3b2f06); a later client change switched the active launcher reference.
- **Android UI and recipe integration — Hyeokjun, Codex (GPT-6.1 Sol):** Inventory deletion/persistence, ingredient icons/sorting, themes, recipe API wiring, AI revision requests/cache, and regression tests. Files include `FridgeViewModel.kt`, `IngredientPresentation.kt`, and `CloudRecipeRevisionSession.kt` ([a3166e8](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/a3166e8)).
- **Recipe images and tests — Ahyoon, Codex:** Pixabay configuration/processing, static image serving, and offline tests in `tools/crawlers/pixabay/` and `server/tests/test_recipe_image_static.py` ([d66be20](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/d66be20), [f02c996](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/f02c996)). These follow-up changes are on `feat/iter3-recipe-server`, beyond the `41b2b7c` main checkpoint.
- **Recognition and revision — Jaehyuk, Claude Code (Opus 5.5, Sonnet 5.5):** Research planning, multi-frame capture/upload, compact revision requests and validation, experiments, tests, and documentation in `domain/sweep/`, `server/recipe_revision/`, and `research/experiments/` ([PR #14](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/14), [PR #15](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/15), [PR #19](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/19)).
- **Human decisions:** Hyeokjun developed the initial ideas and ingredient-icon categories and decided the sorting behavior.

## 2. Prompt history

Selected input prompts:

- Soohyun, 11-03 (icon-generation session): “냉장고 기준으로 가운데 정렬해줘. 셰프 모자의 정렬은 신경쓰지말고.”
- Hyeokjun, 11-02: “총 정렬은 3가지. 추가순(식재료를 추가한 순서대로 정렬), 가나다순, 분류순.”
- Ahyoon, 11-06: “서버 스태틱 이미지 저장소를 server/recipe_images/images가 아니라 server/static/images/recipes로 바꿔줘. 관련해서 env 기본 값이나, 서버쪽 연결이나, 등등 다 바꿔줘.”
- Jaehyuk, 11-02: “naive함에 대한 token-efficient한 개선판 + robustness만 원한거긴한데”

See the [[prompt log|AI-Collaboration-Report-Iteration-3-Prompt-Log]] for additional input prompts and the [[individual records|AI-Collaboration-Report-Iteration-3-Individual-Records]] for each contributor's work and review details.

## 3. What AI did well

- **Bulk asset mapping and client integration:** Codex drafted category, icon, and background-color mappings for 560 ingredients from Hyeokjun's design direction. He reviewed and adjusted the draft. Codex also helped repair API wiring, repeated revision requests, and quantity preservation. At that client checkpoint, 95 JVM tests and seven phone recipe-UI tests passed ([client work record](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/a3166e8/docs/ai-collaboration/iteration-3/hyeokjun-ui-prompts-2026-11-03.md)).
- **Offline image-tool tests:** Codex separated Pixabay tests into seven modules covering configuration, cache, search, models, sheets, processing, and asset mapping. Mocked HTTP and waits enabled offline retry and quota tests. After corrections, 50 tools tests passed ([f02c996](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/f02c996)).
- **Research and evaluation:** Claude Code helped Jaehyuk implement multi-frame recognition and recipe revision, build fixed case sets, and define checkers and comparison criteria. Together they compared improvements and failed thresholds in the [revision evaluation](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/41b2b7c/research/experiments/revision_input/README.md).

## 4. Hallucinations and errors

- **Protected tests changed:** Codex added checks to Hyeokjun's `FridgeInventoryTest.kt` and Ahyoon's `server/tests/test_main.py`, although the integration policy required preserving those files. Policy checks caught the changes. The originals were restored and the new checks moved to separate modules ([9b0ce06](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/9b0ce06), [69bfa66](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/69bfa66)).
- **Invalid API and unreadable colors:** Compilation caught Codex's nonexistent `DpRect.center`; it fixed the test using averaged bounds. AI review and a rendered regression also found a button-color pairing with only 2.5435:1 contrast. Codex corrected the semantic color pair ([client work record](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/a3166e8/docs/ai-collaboration/iteration-3/hyeokjun-ui-prompts-2026-11-03.md)).
- **Test setup error:** A generated tools test called `mkdir` on an existing `tmp_path` directory. The first run failed; removing the redundant call allowed the tests to pass.

These errors required follow-up edits and reruns; repair time was not recorded.

## 5. Prompt revisions

Hyeokjun clarified the inventory sorting request on November 2:

- **Before:** “냉장고 섹션에서 각 식재료별 아이콘 반영이랑, 각 분류별 식재료 정렬 및 가나다순 정렬이 가능하게 해줘.”
- **After:** “총 정렬은 3가지. 추가순(식재료를 추가한 순서대로 정렬), 가나다순, 분류순.”
- **Why it worked:** Naming all three modes and defining arrival order clarified the sorting options. Codex added a regression test to check that pantry edits preserve existing ingredients' arrival order across repository reloads ([FridgeAddedOrderTest.kt](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/a3166e8/android/app/src/test/java/com/example/mylittlechef/data/local/FridgeAddedOrderTest.kt)).

## 6. Manual fixes and why

Hyeokjun corrected autocomplete errors and adjusted code after AI implementation. He checked layout and recipe requests on a phone and revised the requested menu position. Codex handled the protected-test, contrast, and `DpRect.center` repairs described above.

## 7. Takeaway for Iteration 4

- State protected files, API contracts, and expected behavior before asking AI to implement changes.
- Check generated UI on a phone and record who made each correction and why.
