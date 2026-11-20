# My Little Chef — Testing Documentation

**Languages:** [[English|Testing-Documentation]] · [[한국어|Testing-Documentation-ko]]

**Team 15 · Iteration 4 · 2026-11-20 · version 0.8**

## Revision history

| Version | Date       | Changes                                                                                                                                   |
| ------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| 0.1–0.2 | 2026-10-20 | Iteration 2 methods, targets, measured integration results and future evaluation plan                                                     |
| 0.3     | 2026-10-22 | Restored contributor app behavior; PostgreSQL/OpenRouter/deployment checks; current results separated from historical integration results |
| 0.4     | 2026-11-03 | AI module evaluation record for the revision feature; vision evaluation still open                                                        |
| 0.5     | 2026-11-06 | Updated Iteration 3 CI results, coverage measurements, AI evaluations, and the Iteration 4 UAT plan.                                      |
| 0.6     | 2026-11-20 | Added the Iteration 3 heuristic-evaluation findings and Iteration 4 usability changes, remaining issues, and evidence limits.              |
| 0.7     | 2026-11-20 | Aligned the current automated-test checkpoint with 1fb701d and retained Iteration 3 metrics as historical results.                         |
| 0.8     | 2026-11-20 | Added UAT Cycle 1 outcomes, acceptance readout, evidence limits, and follow-up actions.                                                     |

## 1. Test Responsibility & Schedule

The current implementation and automated CI results in this document use the Iteration 4 checkpoint [1fb701d](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/1fb701dac7875af43f6d35ce7af8094649a7bd45) (2026-11-20), matching the Design Documentation and Requirements and Specifications. Detailed Iteration 3 test counts and coverage remain below as historical results from [41b2b7c](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/41b2b7c7248894240d65974dbf8b2e06e65a5b09); they are not presented as measurements of the Iteration 4 code. Deployment and connected-device verification are reported separately.

The app retains Hyeokjun's `88d3380` behavior, including `1edadc0` and `546c3a7` persistence/sorting, and Suhyeon's `89fc8ba` server filtering/revision. Android uses the original name-based `POST /recipes/recommend` and integrates the ID-based `POST /recipes/recommendations` for explicitly requested AI recipe revisions. The app displays revision availability and supports original/AI comparison in recipe details. Removed catalog/source endpoints, catalog-version headers, and favorite-source restoration remain outside the current test requirements.

| Planning item                          | Status                                                                                    |
| -------------------------------------- | ----------------------------------------------------------------------------------------- |
| Component test-maintenance owners      | Pending team confirmation; test contributions are identified below                        |
| New-code testing policy                | Not formally confirmed; existing PRs include component tests alongside feature changes    |
| CI execution schedule                  | On every PR and pushes to `main` or `feat/**`; see the Iteration 4 run below             |
| Pre-merge required checks              | CI is configured, but mandatory enforcement is not verified                               |
| Connected-device testing               | Run locally; hosted device scheduling remains undecided                                   |
| UAT execution/results                  | Cycle 1 completed 2026-11-16; follow-up actions and Cycle 2 are pending                   |
| Alpha/beta evaluation                  | Planned for Iteration 5                                                                   |
| Frozen AI evaluation and first results | Revision feature and vision (multi-frame, below the required size): recorded in section 3 |

### Test Contributors by Component

| Component                                                       | Recorded Test Contributor | Evidence                                                                                                                                                   |
| --------------------------------------------------------------- | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Android inventory, persistence and UI                           | Hyeokjun Kweon            | [PR #13](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/13), [PR #18](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/18) |
| Server filtering, AI revision, integration and deployment tests | Jaehyuk Choi              | [PR #12](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/12), [PR #14](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/14) |
| Video recognition and evaluation tests                          | Jaehyuk Choi              | [PR #15](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/15), [PR #19](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/19) |
| Recipe images and crawler tooling                               | Ahyoon Choi               | [PR #17](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/17)                                                                               |

Existing test authorship identifies contributions, not an agreed ongoing maintenance assignment. At checkpoint `1fb701d`, CI ran server, Android and ARM checks on pull requests and pushes to `main` or `feat/**`; there was no separate tools job. Connected-device tests run locally. Mandatory pre-merge enforcement and ongoing test ownership remain subject to team confirmation.

## 2. Unit & Integration Testing

### Plan - Methods and Coverage Scope

At the current checkpoint, automated server tests use pytest and emit coverage/JUnit reports; Android JVM tests use JUnit and generate JaCoCo coverage; CI also builds the debug and cloudTest APKs and runs the server suite in a native ARM image. This checkpoint uses JSON and in-memory runtime data and has no PostgreSQL integration service.

At checkpoint `1fb701d`, CI ran server lint/format, mypy, integration-policy checks, pytest/coverage and server packaging; Android lint, JVM tests, coverage generation and debug/cloudTest APK builds; and native ARM pytest, Docker image build and runtime-import checks. This checkpoint has no PostgreSQL service or database-backed runtime. Connected-device tests remain local. The successful run and its server/Android report artifacts are linked in the current results below.

The detailed server coverage denominator (`app`, `recipe_filtering`, and `recipe_revision`) and contributor-test counts below belong to the historical Iteration 3 checkpoint. Iteration 4 generated coverage artifacts, but this document does not report a verified numeric total or reuse the earlier denominator. Android JVM coverage remains separate from UI acceptance testing.

Previously recorded coverage targets and measurements are retained in the historical results appendix; current measurements do not create retrospective targets. Coverage targets were formally confirmed in Iteration 3, referencing Google's Code Coverage Best Practices and considering the project's scope and architecture. The targets are 95% for server combined coverage, 95% for Android domain, 85% for local repositories, and 90% for ViewModels.

These targets were set after the current measurements and apply to subsequent iterations. Overall Android JVM coverage has no numerical target because it includes Jetpack Compose UI code not fully exercised by JVM tests; UI behavior is tested separately.

### Results — Iteration 4 checkpoint (2026-11-20, [1fb701d](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/1fb701dac7875af43f6d35ce7af8094649a7bd45))

GitHub Actions check runs for this exact commit completed successfully. The CI run provides `server-reports` and `android-reports` artifacts; the workflow summary does not publish test totals or coverage percentages, so Iteration 3 numbers below are not carried forward.

| Check | Result and evidence |
| --- | --- |
| Server | **Pass.** Ruff lint/format, mypy, integration-policy check, pytest with coverage/JUnit reports, and server packaging. [Server job](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/44735312313/job/136285093270) |
| Android | **Pass.** `lintDebug`, `testDebugUnitTest`, coverage report generation, and debug/cloudTest APK builds. [Android job](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/44735312313/job/136285092741) |
| ARM | **Pass.** Server pytest on native ARM, Docker image build, and runtime import smoke check. [ARM job](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/44735312313/job/136285093001) |
| Deployment | **Pass.** The verified `main` revision was deployed. This is deployment evidence, not an additional test suite. [Deployment job](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/44735823488/job/136286817290) |

The run also retained [server and Android report artifacts](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/44735312313). No connected-device test or live-model quality evaluation is claimed for this checkpoint.

### Historical automated results — Iteration 3 (2026-11-06, [41b2b7c](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/41b2b7c7248894240d65974dbf8b2e06e65a5b09))

| Check                            | Result                                                                                                                                                          |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Hosted push CI                   | [42075864285](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/42075864285): server, Android and ARM passed; tools job skipped           |
| Hosted PR CI                     | [42073535860](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/42073535860): passed (pre-merge revision)                                 |
| Python, PostgreSQL-enabled suite | 364 passed, 4 skipped                                                                                                                                           |
| Native ARM suite                 | 363 passed, 5 skipped + 106 subtests; Docker image build passed                                                                                                 |
| Android JVM                      | Tests and coverage generation passed; lint, debug/cloudTest APK builds passed                                                                                   |
| Automated deployment             | [42076323660](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/42076323660): readiness failed (HTTP 503); previous image/config restored |

The seven device checks performed on the 2026-10-22 candidate [1962267](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/19622674c5f0bef9fa14ae57cf98386f94a95293) cover three upload preparation cases, three sort-menu cases and one mock photo → reviewed names → original recommendations/detail flow. They use the isolated `.cloudtest` package; the regular app package/data were preserved. The paid cloud test was skipped and provided no live-model quality evidence. Connected-device tests have not been verified for the latest `main` revision.

### Historical Coverage Measurements — Iteration 3

Measured from the `server-reports` Cobertura XML and `android-reports` JaCoCo HTML artifacts of push CI [42075864285](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/42075864285). Android percentages below use the line counters, not JaCoCo's instruction-percentage column.

| Current scope                         | Target | Measured coverage  | Status |
| ------------------------------------- | ------ | ------------------ | ------ |
| Server runtime statements             | -      | 1337/1360 = 98.31% | -      |
| Server runtime branches               | -      | 357/380 = 93.95%   | -      |
| Server combined statements + branches | 95%    | 1694/1740 = 97.36% | Met    |
| Android JVM overall lines             | N/A    | 915/3711 = 24.66%  | N/A    |
| Android domain lines                  | 95%    | 135/138 = 97.83%   | Met    |
| Android local repository lines        | 85%    | 62/78 = 79.49%     | Below  |
| Android ViewModel lines               | 90%    | 358/404 = 88.61%   | Below  |

Local repository and ViewModel coverage remain below the newly established targets. Additional tests will focus on persistence, error handling, and state transitions in subsequent iterations.

The coverage denominators changed with subsequent feature additions, so differences from the historical Iteration 2 results do not alone establish a quality regression. The component-level targets were formally confirmed after these measurements and will apply to subsequent iterations. CI JUnit reports 470 successful records (364 tests and 106 subtest records), with 4 skipped.

The Iteration 3 CI reports for [41b2b7c](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/41b2b7c7248894240d65974dbf8b2e06e65a5b09) show coverage.py rounding its combined display to 97%; Android JaCoCo shows instruction coverage separately from the line values above. These are historical measurements, not Iteration 4 coverage.

![Current server coverage](images/coverage-server-iter3-final.png)

![Current Android JVM coverage](images/coverage-android-iter3-final.png)

### Historical Tested Scenarios — Iteration 3

| Behavior                                                                                                                    | Current evidence                                                                                                                                                                                    |
| --------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Photo preparation, size/orientation/GPS handling, invalid image handling, multi-image recognition                           | Preserved `UploadImageTest`, `UploadImageSizeTest` and vision tests, including `test_multi_image.py`                                                                                                |
| Reviewed names → original name API → rendered recipe detail                                                                 | IntegratedBackendFlowTest and server tests/recipes/test_app_flow.py                                                                                                                                 |
| Fridge/profile/favorite ID persistence, sorting, inventory deletion, pantry settings and ViewModel wiring                   | Preserved repository/domain/ViewModel tests and `RepositoryReopenTest`, plus `FridgeDeletionPersistenceTest`, `FridgeDeletionTest` and `PantryIntegrationTest`; original favorite behavior retained |
| Server ID filtering, revision limits, retries, seasoning assumptions and revision statuses/failure scopes                   | Preserved recipes and experiments/revision tests, including `test_revision_retry.py`, `test_revision_settings.py` and `test_seasoning_policy.py`                                                    |
| Android explicit AI revision requests, original/revised recipe state, refusal and retry handling, stale-response prevention | `CloudRecipeRevisionTest` and `RecipeRevisionSessionTest`                                                                                                                                           |
| Video frame selection, sharpness checks and multi-frame handling                                                            | `FrameSharpnessTest`, `SweepFilesTest`, and `SweepSelectorTest`                                                                                                                                     |
| PostgreSQL init/refused re-init/reset/rollback/readiness                                                                    | test_cloud.py with a disposable PostgreSQL instance                                                                                                                                                 |
| Snapshot across dataset replacement                                                                                         | PostgreSQL REPEATABLE READ assertion in test_cloud.py                                                                                                                                               |
| OpenRouter payload and sanitized failure behavior                                                                           | test_cloud.py fake transports; existing revision adapter tests                                                                                                                                      |
| Local launcher and isolated endpoint/install routing                                                                        | test_demo_launcher.py, test_demo_endpoint.py with real shell/importer and fake platform tools                                                                                                       |
| APK selection, isolated package and install command behavior                                                                | test_android_install.py with fake platform tools                                                                                                                                                    |

Platform-tool tests do not operate a real phone. The S22 tests reported in the Results subsection provide separate historical device evidence. Earlier reset/rollback and live-provider probes describe their tested revisions; the latest `main` deployment failed its readiness checks (HTTP 503) and restored the previous image/configuration. No connected-device test results or paid live-model evaluation for the latest `main` revision are reported here.

### Historical Reproduction — Iteration 3

Requires uv, Python ≥ 3.12, JDK 21 as the initial Java environment, Android SDK 37, and JDK 25 as specified by the committed Gradle daemon criteria. The matching private DB bundle is needed for the documented device/backend flow.

```sh
(cd server && uv sync --locked)
uv run --project server --locked pre-commit run --all-files
(cd server && uv run --locked pytest --cov --cov-report=term-missing --cov-report=xml --cov-report=html --junitxml=test-results.xml)
(cd android && sh ./gradlew lintDebug testDebugUnitTest createDebugUnitTestCoverageReport assembleDebug assembleCloudTest)
# With a separate mock backend, matching DB, and adb reverse tcp:8000 tcp:8000:
(cd android && sh ./gradlew -PcloudDeviceTest -PserverBaseUrl=http://127.0.0.1:8000/ -Pandroid.testInstrumentationRunnerArguments.notClass=com.example.mylittlechef.ExampleInstrumentedTest connectedCloudTestAndroidTest)
```

Use only a disposable PostgreSQL 17 test database for `TEST_DATABASE_URL`: that integration fixture recreates its recipe tables. Without `TEST_DATABASE_URL`, the PostgreSQL integration test is skipped. The isolated package excludes the preserved ExampleInstrumentedTest because it asserts the original package name. The opt-in paid test skips unless enabled explicitly. See the [repository README](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/41b2b7c7248894240d65974dbf8b2e06e65a5b09/README.md) and [deployment instructions](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/41b2b7c7248894240d65974dbf8b2e06e65a5b09/deploy/README.md).

## 3. AI Evaluation

### Evaluation Overview

Recipe revision and ingredient recognition were evaluated in Iteration 3. The revision evaluation used 72 test cases and 60 held-out cases to assess request efficiency and rule compliance. The recognition evaluation compared single- and multi-frame approaches, but its results remain provisional due to the limited number of independent scenes. Both evaluations have documented methods, thresholds, results and failure analyses; however, the evaluation materials were committed after the reported runs. Earlier exploratory studies are indexed in [[Research Records|Research-Records]]; Iteration 3 evaluation details are documented in the subsections below and their linked repository records.

#### Revision feature — evaluation record (2026-11-03)

**Goal.** Original: freeze at least 30 cases, references/judgment method and thresholds before evaluating, and record the first measured results with failure analysis. Revised for this record: measure token cost and response reliability of the compact, checked revision request against the original full-row request, with ingredient availability, response consistency, and limited safety-step retention checks. Revised-recipe quality, cooking safety and allergies are not evaluated (no human review, no judge run). Vision evaluation is documented separately and remains provisional.

**Cases.** 72 generated cases (frozen before the final evaluation runs) and 60 held-out cases from a second seed with disjoint recipes. Each is one imported recipe and a single-person pantry in one of five strata: complete, seasoning missing, minor ingredient missing, dish-name ingredient missing, several missing (27 of 72 test cases and 17 of 60 held-out cases expect a refusal). Expected verdict: refuse when an ingredient named in the dish name is unavailable, otherwise revise. Assertions are automatic: ingredient ids against the available set, ingredient names still used in steps and tips, change-list consistency, step numbering, retained cooking steps; each checker was validated on inputs with known violations.

**Thresholds** (fixed before results, relative to the original request): input tokens ≤ 0.60×; id violations not more than 5 points above; format errors and consistency issues not more than 3 points above; false refusals and false accepts not more than 5 points above; safety-step retention not more than 2 points below; rejection of revision attempts ≤ 10%; latency and cost not above the original.

**Setup.** `google/gemini-2.5-flash-lite` through OpenRouter chat completions with structured outputs, temperature 0, two repeats per case, at most 4,096 completion tokens, compact-request prompt version 4, assumed seasonings = the ten in `assumed_seasonings.json`. Run through `recipe_revision.pipeline.revise_with_steps` with the default steps ("Default") and with the opt-in retry ("Default + retry"); "Before" is the request and check without the refusal and change-list steps. Commit: [cc5aa56](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/cc5aa56e2f6353960192649e30dbfc11a827fd4e). The case set, thresholds file and scoring scripts are not in the repository at this commit; they were subsequently added under `research/experiments/revision_input/` and are available in `41b2b7c`.

| Metric                                                        | Threshold   | Default, test      | Default, held-out  | + retry, test      | + retry, held-out  |
| ------------------------------------------------------------- | ----------- | ------------------ | ------------------ | ------------------ | ------------------ |
| Input tokens vs original (ratio of medians)                   | ≤ 0.60      | 0.655 fail         | 0.666 fail         | 0.699 fail         | 0.697 fail         |
| Ids outside the available set, difference to original         | ≤ +5 points | −71 pass           | −74 pass           | −71 pass           | −74 pass           |
| Format errors / consistency issues, upper bound of difference | ≤ +3 points | fail (+8.7)        | fail (+8.6)        | fail (+6.9)        | fail (+7.0)        |
| False refusal / false accept, upper bound of difference       | ≤ +5 points | fail (+12.5)       | fail (+18.2)       | fail (+17.9)       | fail (+25.6)       |
| Safety-step retention, lower bound of difference              | ≥ −2 points | pass               | pass               | pass               | pass               |
| Rejection of revision attempts                                | ≤ 10%       | fail 17.1%         | fail 17.8%         | pass 5.3%          | pass 8.6%          |
| Latency / cost vs original                                    | ≤ 1.0       | pass (0.83 / 0.87) | pass (0.92 / 0.96) | pass (0.83 / 0.81) | pass (0.89 / 0.94) |

Measured against the previous state (request and check only), the default steps cut model calls per request from 1.00 to 0.62 (test) and 0.72 (held-out), input tokens per request by 36% and 28%, and cost per request by 26% in both sets. False accepts fell from 11.1% and 23.5% to 0 because the refusal rule is the expected-verdict rule, so this is not independent evidence. Rejection of revision attempts stayed at 17%. The retry cut it to 5.3% and 8.6% and raised false refusals by 3.7 and 5.4 points.

**Failure analysis.** Of 56 rejected answers among 340 stored revisions from the development, tuning, test and held-out sets, 50% add an ingredient row that is not available, usually a seasoning with an invented id, 43% only name an unavailable ingredient in the steps and 7% do both. Deleting the invented row is safe for only 14% of rejected answers because the steps usually mention it. After a retry (13 retried answers on the test set, 14 on the held-out set), 4 and 4 became a revision, 5 and 4 a refusal and 4 and 6 were rejected again. False refusals were 5.0% (test) and 8.1% (held-out) with the default steps. The check does not detect ingredient names that appear in steps but not in the recipe or inventory (one held-out case). Consistency issues, mostly ingredient changes or removals without a matching step edit, were not reduced.

**Limits.** Cases are generated and not human-reviewed; the expected verdict follows the dish-name rule, not an independent judgment. One model, one run per setting, 72 + 60 cases, so intervals are wide. The 72-case set had been used for earlier comparisons; the held-out set is the cleaner check. No model-judge comparison was run.

Reproduction instructions: [Revision evaluation README](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/41b2b7c7248894240d65974dbf8b2e06e65a5b09/research/experiments/revision_input/README.md).

#### Vision feature — multi-frame evaluation record (2026-11-04)

**Status.** A method check, not the required formal evaluation: about two independent fridges, below the 30 cases the course asks for. It shows the tooling works and gives a direction, not an accuracy claim.

**Question.** Does sending several frames from a short sweep recognise more ingredients than one photo, and which frame-selection rule is best?

**Data.** Six sweep clips and eleven single photos of real fridges, not stored in the repository. The answer key (generic ingredient names per scene) was drafted by one reviewer with a model's help; uncertain items were checked and removed, the rest was not independently verified. Clips of the same fridge count as one unit.

**Criteria** (fixed before results): recall ≥ 0.60; false recognition ≤ 0.30; mean fixes per scan ≤ 6; schema-valid ≥ 0.95. A rule beats another when the paired 95% interval excludes 0 and the difference is at least 0.10.

**Setup.** `google/gemini-2.5-flash-lite` through OpenRouter, frames re-encoded to 1024 px, JPEG quality 85. One call per frame, names merged by union. The model counts a fixed 258 input tokens per image.

| Rule                               | Recall | False recognition | Fixes per scan |
| ---------------------------------- | ------ | ----------------- | -------------- |
| One photo                          | 0.433  | 0.435             | 4.5            |
| Evenly spaced frames               | 0.600  | 0.775             | 12.3           |
| Sharpest frame per time bin        | 0.767  | 0.697             | 10.0           |
| Overlap groups                     | 0.600  | 0.783             | 12.8           |
| Overlap groups, stricter blur gate | 0.733  | 0.744             | 12.0           |
| Dense (about 2.5 frames/s)         | 0.633  | 0.782             | 13.2           |

**Outcome against the criteria.** Several frames recognised more than one photo (overlap groups vs one photo: +0.18 recall, 95% interval +0.05 to +0.35, 3 wins, 0 losses, 3 ties over 6 clips). No rule met the false-recognition limit (0.435–0.783 against 0.30) and the ranking of the multi-frame rules was not stable; the answer key was drafted from nearly the same frames the time-bin rule selects, so that rule is not comparable. The result supports "more than one frame helps recall", not a choice of rule. The app uses the time-bin rule because overlap estimation failed for 62% of real frame pairs.

**Phone timing** (one phone, camera covered, so speed and plumbing only). Analysing a live 1280×720 stream at 30 fps takes 14.5 ms per frame (median; 24.7 ms p95) with no dropped frames; recording a clip and decoding it afterwards takes 124–173 ms per frame.

**Studies that left the app unchanged.** Each had its criteria fixed before the calls; all use the same six clips, so the same limits apply.

| Study                                                  | Result                                                                                                          | Decision       |
| ------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- | -------------- |
| Prompt sentence against invented items on blank frames | Blank input fixed (20/20 empty answers); on real clips recall 0.579 → 0.471, false recognition 0.341 → 0.455    | Not adopted    |
| Removing similar frames, or clustering them            | No arm met the rule; the same arm moved by about 0.22 between frame sets, more than any difference between arms | Time bins kept |
| Cluster first, then split by time                      | Recall −0.06 to −0.09 and false recognition +0.05 to +0.07 against time bins                                    | Not adopted    |
| Embedding to map names to the recipe table             | 77.0% of model names already match exactly or by synonym; no threshold kept wrong mappings at or below 2%       | Not integrated |

Tooling, key, criteria and studies: `research/experiments/capture/` and `research/experiments/name_mapping/` (merged in [41b2b7c](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/41b2b7c7248894240d65974dbf8b2e06e65a5b09)).

Vision mock replays recorded candidates; revision mock returns a labeled refusal. Structural parsing success does not establish ingredient compliance, semantic revision quality or cooking/allergy safety. Current device checks therefore make no AI accuracy claim.

Reproduction instructions: [Multi-frame recognition evaluation README](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/41b2b7c7248894240d65974dbf8b2e06e65a5b09/research/experiments/capture/recognition/README.md).

## 4. Usability Improvements

### Iteration 3 heuristic evaluation follow-up (Iteration 4)

The Iteration 3 heuristic evaluation identified the issues below. The Iteration 4 changes reported by the team address seven areas. “Implemented” records a delivered UI or behavior change; it does not by itself establish that usability improved in a follow-up study.

| HE finding | Iteration 4 change and outcome | Remaining issue / evidence limit |
| --- | --- | --- |
| 1. Unrelated photos could produce ingredient candidates, with little indication that results were unreliable. | Comparing the source photo with recognition candidates was added, helping users inspect the result before confirming it. | No evidence was provided for image-relevance validation, calibrated confidence guidance, or a repeat recognition-accuracy study. |
| 2. Ingredient names were shown without showing what in the photo had been recognized. | The source photo and candidate list can now be reviewed together. | Bounding boxes or highlighted image regions were not included, so the exact visual evidence for each candidate remains unclear. |
| 3. Manual entry was difficult to find; users also wanted to add several ingredients at once. | Direct ingredient entry is accessible from the fridge screen. Multi-ingredient entry already existed. | No task-completion timing or follow-up discoverability result was supplied. |
| 4. Accidental deletion required users to re-enter ingredients. | An undo action was added after deleting ingredients in the fridge and ingredient-entry flow. | Undo success rate and the duration/visibility of the undo action were not measured in a follow-up evaluation. |
| 5. Synonyms and processed forms did not reliably match, and some recommendations were impractical or poorly suited to the target users. | Ingredient synonyms and processing relationships were added; this addresses cases such as egg/eggs and green onion/chopped green onion. | Coverage of the ingredient mapping and recommendation usefulness were not independently measured. Handling of unregistered ingredients and catalog quality remain open. |
| 6. AI suggestions, their effect, progress feedback, and cancellation were unclear. | AI suggestions are available per recipe, so the user can request them in the context of that recipe. | A visual guide, clearer explanation and progress/cancel behavior were not confirmed by the supplied change list. Their usability remains unverified. |
| 7. Refreshing recommendations did not help users find different or personally selected recipes. | Recipe search and a way to request other recommendations were added. | Search success, recommendation diversity, and users’ ability to find a target recipe were not measured. |
| 8. Cooking did not update inventory; expiry dates and quantities were not managed. | A post-cooking flow was added to clean up ingredients used for a completed recipe. | Expiry warnings and quantity/stock tracking remain unresolved. |
| 9. Technical explanations and long recipe copy cluttered screens; large text caused button wrapping. | No corresponding copy or layout change was included in the supplied list. | Concise copy and button/text sizing still need review. |
| 10. Common functions were buried under the plus button; long-press deletion and help were hard to discover. | Direct entry from the fridge improves access to manual ingredient addition; per-recipe suggestions also put that action in context. | Other plus-menu functions, long-press discoverability, and an always-available visual guide remain unresolved. |
| 11. Error messages did not explain why an action failed or provide a direct recovery path. | No corresponding error/recovery change was included in the supplied list. | Error explanations and actionable recovery paths remain open. |

**Evaluation result and evidence.** The team reports that the seven listed changes are present in the [Iteration 4 implementation checkpoint](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/1fb701dac7875af43f6d35ce7af8094649a7bd45). No post-change heuristic evaluation, participant count, task success rate, completion time, or severity re-rating was provided. Therefore this document reports implementation follow-up, not demonstrated usability gains. The next evaluation should repeat the affected tasks with representative users, record errors and task completion, and check the unresolved items above.

## 5. Acceptance Testing

### Earlier UAT plan — Iteration 3

This was the prior plan. Cycle 1 used the nine requirement groups in the attached workbook; its actual results are reported below.

**Scope and method.** UAT is based on the five key user stories (US-02, US-03, US-04, US-06, and US-08) and their 11 acceptance criteria defined in the finalized [[Requirements and Specifications|Requirements-and-Specifications]] (v0.7).

UAT will use scenario-based, black-box testing on an Android device connected to a configured backend with a known recipe database. Testers will execute the procedures below using predefined inputs and evaluate the observed behavior against each acceptance criterion. Controlled recognition responses and AI revision outcomes may be used to reproduce success and failure scenarios; these do not establish live-model accuracy.

**Test preparation.** Before execution, record the app commit, device/Android version, backend configuration, initial inventory and test inputs. Prepare recipes with known available and missing ingredients, valid recognition candidates, and controllable recognition/AI failure responses.

| Story / AC                                                      | Acceptance scenario and tester procedure                                                                                                                                                                                                         |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **US-02 — Review Recognized Ingredients**                       |                                                                                                                                                                                                                                                  |
| AC1 — Review and Correct Recognition Results                    | 1. Capture or select a photo or video containing ingredients.<br>2. Review the recognition results.<br>3. Remove an incorrect item and manually add a missing item.<br>4. Save and verify that the finalized list is reflected in the inventory. |
| AC2 — Handle Recognition Failure                                | 1. Simulate a recognition failure or empty result.<br>2. Verify that the app offers retry or manual entry.<br>3. Retry recognition or manually add an ingredient and verify that the user can continue.                                          |
| **US-03 — Manage Ingredient Inventory**                         |                                                                                                                                                                                                                                                  |
| AC1 — Add Ingredients and Prevent Duplicates                    | 1. Add an ingredient manually or through confirmed recognition.<br>2. Attempt to add the same ingredient again.<br>3. Verify that the inventory shows the ingredient without unintended duplicates.                                              |
| AC2 — Delete Ingredients and Reflect Changes in Recommendations | 1. Register several ingredients.<br>2. Select one or more and confirm deletion.<br>3. Verify their removal.<br>4. Request recommendations and verify that the updated inventory is used.                                                         |
| AC3 — Configure Commonly Available Ingredients                  | 1. Open the commonly available ingredients settings during onboarding or in the profile.<br>2. Select ingredients and seasonings and save.<br>3. Verify that the selected items are reflected in the inventory.                                  |
| **US-04 — Find Recipes Using Available Ingredients**            |                                                                                                                                                                                                                                                  |
| AC1 — Recommend Recipes Based on Available Ingredients          | 1. Register a known set of ingredients.<br>2. Request recipe recommendations.<br>3. Verify that the displayed recipes take the registered ingredients into account.                                                                              |
| AC2 — Display Missing Ingredients                               | 1. Prepare an inventory missing ingredients required by a known recipe.<br>2. Request recommendations.<br>3. Verify that the missing ingredients are identified in the recommendation results.                                                   |
| **US-06 — View Recipe Details**                                 |                                                                                                                                                                                                                                                  |
| AC1 — Display Recipe Details                                    | 1. Open a recommended recipe's detail screen.<br>2. Verify that the required ingredients, quantities, specified servings, cooking steps and missing ingredients are displayed.                                                                   |
| **US-08 — Request and Review AI Recipe Suggestions**            |                                                                                                                                                                                                                                                  |
| AC1 — Request AI Recipe Suggestions                             | 1. Prepare a known inventory and open a recipe.<br>2. Request an AI suggestion.<br>3. Verify that the AI suggestion reflects the current inventory and that a successfully revised recipe is identifiable.                                       |
| AC2 — Compare Original Recipes and AI Suggestions               | 1. Prepare a recipe with a valid AI suggestion.<br>2. Open its detail screen.<br>3. Verify that the original recipe and AI suggestion can be distinguished and reviewed.                                                                         |
| AC3 — Handle AI Suggestion Failure                              | 1. Simulate an unavailable or invalid AI suggestion.<br>2. Verify that the app communicates the failure or unavailability.<br>3. Verify that the original recipe remains available and unchanged.                                                |

**Evaluation and reporting.** Each acceptance criterion will be marked **Pass** when its expected behavior is observed, **Fail** when the behavior contradicts the criterion, or **Blocked** when a prerequisite prevents execution. Record the tester, execution date, environment, input, expected and observed results, supporting evidence, and any identified defects. Automated integration tests and developer demonstrations do not substitute for UAT results.

### Results — Iteration 4

#### Cycle 1 — 2026-11-16

**Method and traceability.** Scenario-based, on-device UAT was recorded in the completed workbook on a Samsung S22 by Kim Min-jae (TA). The app build/commit and backend version were not recorded in the source sheet. The workbook contains Given/When/Then steps, tester outcomes, satisfaction ratings and three comments; it contains no screenshots, screen recordings or device/server logs. The completed copy adds a cell-level evidence trace without inventing attachments: [Iteration 4 UAT Cycle 1 workbook](Iteration-4-UAT-Cycle-1-Completed.xlsx).

**Outcome.** All 71 executed project scenarios were marked **Accepted**; zero were marked Rejected or Blocked. The two `Not Tested` entries are example “Initiating App” rows in the template and are outside the project UAT scope. Mean satisfaction was **3.92/5** (65 ratings of 4 and 6 ratings of 3). The sheet has no formal acceptance-criterion IDs, so results below are reported at its requirement-group level.

| Requirement group in workbook | Executed | Accepted | Rejected | Mean satisfaction / 5 |
| --- | ---: | ---: | ---: | ---: |
| Manage Cooking Constraints | 15 | 15 | 0 | 3.93 |
| Insert Ingredients via Text Input | 11 | 11 | 0 | 3.91 |
| Insert Ingredients via Photo | 10 | 10 | 0 | 3.90 |
| Insert Ingredients via Video | 5 | 5 | 0 | 4.00 |
| Delete Ingredients via App Screen Interaction | 14 | 14 | 0 | 4.00 |
| Get Available Recipes | 3 | 3 | 0 | 4.00 |
| Get AI-Personalized Recipe Recommendations | 3 | 3 | 0 | 3.00 |
| Manage Favorite Recipes | 8 | 8 | 0 | 4.00 |
| Get Recommended Ingredients | 2 | 2 | 0 | 4.00 |

**Acceptance readout.** All scenarios executed in the nine workbook requirement groups met their recorded expected results. No executed scenario failed. The two example rows were not tested and are not project acceptance criteria. This is a Cycle 1 scenario-level result, not proof that every formal Iteration 4 requirement was covered: the workbook does not map cases to formal AC IDs, record the tested build, or attach direct visual/log evidence.

**Findings and follow-up.** The evaluator noted that cases were too easy and needed more detailed steps. Specific comments asked whether a minimum selection count is needed for the cooking-constraints flow, requested an explicit notice when an already-added ingredient is entered again, and asked what latency SLO applies to photo recognition. The AI-personalized recommendation scenarios had the lowest satisfaction (3.00/5), although all three were accepted. No severity was assigned because there were no rejected cases.

Before Cycle 2, clarify the minimum-selection behavior, decide and specify duplicate-entry feedback, define and measure the recognition latency SLO, and expand cases with edge conditions and failure/recovery paths. Add formal AC IDs and record the app/backend build plus screenshots or logs. Run Cycle 2 against a named build, then close or schedule remaining work. The [Project Management schedule](Project-Management) tracks this follow-up; owners and due dates remain for the team to assign.

## 6. Alpha/beta — Iteration 5

Alpha evaluation, prioritized fixes, external beta period, participants, telemetry and qualitative feedback remain future Iteration 5 work. No completed alpha/beta study is claimed. Record tested release, dates, participants, outcomes and issue/fix links when performed. The development cloud deployment is already available; deployment alone does not satisfy beta testing.

<details>
<summary>Historical Iteration2 results and coverage images</summary>

### Historical Iteration 2 integration results — 236a605, 2026-10-20

These measurements belong to the earlier integration implementation, including features/tests subsequently removed. They are retained for comparison and do not describe the restored app. PR #11 was open when measured and was subsequently merged; PR #12 was also subsequently merged.

| Historical scope                    | Recorded target                           | Measured result                                                 |
| ----------------------------------- | ----------------------------------------- | --------------------------------------------------------------- |
| Vision/API                          | 90% prior draft                           | 98.37% combined statement/branch                                |
| Server wiring                       | 60% prior draft                           | 93.59% combined                                                 |
| Runtime app/filtering/revision      | 80% personal integration plan             | 98% combined; 932/944 lines (98.73%); 187/198 branches (94.44%) |
| Android overall JVM                 | No confirmed predeclared numerical target | 13.66% lines; 34 tests                                          |
| Android domain / local repositories | No confirmed predeclared numerical target | 97.50% / 92.31% lines                                           |
| Recipe adapter / ViewModels         | No confirmed predeclared numerical target | 81.74% / 87.69% lines                                           |
| Connected device                    | Critical scenario outcomes                | 10 passed                                                       |

Historical images: ![Iteration 2 server coverage](images/coverage-server-integrated.png)

![Iteration 2 Android JVM coverage](images/coverage-android-integrated.png)

Fresh clone `236a605` built a new environment, imported DB and APK without copying prior configuration/data/APK; dependency/tool caches were reused. Server 181 tests +106 subtests, JVM34 and connected10 passed with no failures/errors/skips. Android lint/assemble passed; 87 tasks included49 executed/38 up-to-date with build/configuration caches disabled. A second canonical-workspace repeat passed server/Android/runtime checks without operating the phone.

[Historical CI 39295503207](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/39295503207) passed both jobs. Downloaded JUnit contained287 successful records (181 tests +106 subtests). The 48 runtime file hashes matched the local artifact; its manifest identified test-merge `6e47a214`, not the feature commit.

Historical scenarios included catalog mapping/version checks, server favorite-source restoration, latest-response guards and original/AI toggling (RecipeContractTest, RecipeFlowTest, RecipeDetailFlowTest and test_catalog_flow.py). Those added features/tests are not current behavior. The same-build manual flow used an existing profile and restored the original DataStore afterward; it was not new-user UAT.

An earlier `999c79a` fresh clone failed on missing importer path arguments; `8ed22b3` added explicit paths and a launcher regression. A newly added UI assertion was corrected for exact text semantics and rerun. Contributor tests were preserved. Historical warnings included Starlette/httpx deprecation, SQLite ResourceWarnings and DataStore JVM Unsafe output; the final fresh server run recorded40 warnings. Mock/fresh/CI verification made no paid AI calls, and earlier live smoke did not establish semantic or food-safety validity.

</details>
