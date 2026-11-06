# My Little Chef — Testing Documentation

**Languages:** [[English|Testing-Documentation]] · [[한국어|Testing-Documentation-ko]]

**Team 15 · Iteration 3 candidate · 2026-10-22 · version 0.3**

## Revision history

| Version | Date | Changes |
| --- | --- | --- |
| 0.1–0.2 | 2026-10-20 | Iteration 2 methods, targets, measured integration results and future evaluation plan |
| 0.3 | 2026-10-22 | Restored contributor app behavior; PostgreSQL/OpenRouter/deployment checks; current results separated from historical integration results |
| 0.4 | 2026-11-03 | AI module evaluation record for the revision feature; vision evaluation still open |
| 0.5 | 2026-11-06 | Multi-frame vision evaluation record (method check) and the studies that left the app unchanged |

## 1. Scope, responsibility and schedule

The current candidate is [1962267](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/19622674c5f0bef9fa14ae57cf98386f94a95293) on [PR #12](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/12), targeting main. The PR is open. This exact candidate is deployed to the Oracle ARM development host; the main-triggered deployment path has not yet been exercised by merging this PR.

The app retains Hyeokjun's `88d3380` behavior, including `1edadc0` and `546c3a7` persistence/sorting, and Suhyeon's `89fc8ba` server filtering/revision. Android uses the original name-based `POST /recipes/recommend`; the existing ID-based server revision endpoint remains available. Added catalog/source endpoints, catalog-version headers, integrated original/AI UI and favorite-source restoration have been removed. They are not current test requirements.

| Planning item | Status |
| --- | --- |
| Component test-maintenance owners | Pending team confirmation |
| Client-layer numerical coverage targets | Pending; no prior agreed numerical targets confirmed |
| Required-check enforcement / hosted device scheduling | Pending team decision |
| Frozen AI evaluation and first results | Revision feature and vision (multi-frame, below the required size): recorded in section 3 |
| At least five frozen UAT stories and procedure | Due in Iteration 3; incomplete |
| UAT execution/results | Planned for Iteration 4 |
| Alpha/beta evaluation | Planned for Iteration 5 |

Existing test authorship identifies contributions, not an agreed ongoing maintenance assignment. Previously recorded coverage targets and measurements are retained in section 4; current measurements do not create retrospective targets.

## 2. Current unit and integration testing

### Methods and coverage scope

Server tests use pytest/TestClient, temporary SQLite, fake HTTP/provider transports and a disposable PostgreSQL 17 database. Android JVM tests use JUnit, Gson, coroutine testing and temporary DataStore; device tests use AndroidX/Compose. Normal verification makes no paid AI calls.

CI runs server lint/format, preserved-reference checks, pytest/coverage, Android lint/JVM/coverage/APKs, and a native ARM test/image-import job on PRs and main/feature pushes. Connected tests are local. The PostgreSQL integration test runs in the CI server job; a local run without TEST_DATABASE_URL skips it.

Server coverage measures `app`, `recipe_filtering` and `recipe_revision`. Research runners, DB import utilities, scripts and test support are outside that coverage denominator; their applicable assertions still run. Android JVM coverage is not UI acceptance coverage. Research tools reuse server modules and remain outside runtime images. The 28 contributor test files and protected requirements retain their recorded hashes.

### Results — candidate 1962267, 2026-10-22

| Check | Result |
| --- | --- |
| Hosted push CI | [39695064797](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/39695064797): server, Android and ARM passed |
| Hosted PR CI | [39695070254](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/39695070254): server, Android and ARM passed |
| Python, PostgreSQL-enabled suite | 193 tests + 106 subtests passed |
| Local Python without PostgreSQL | 192 passed, 1 skipped + 106 subtests; skipped test separately passed on disposable PostgreSQL 17 |
| Android JVM | 23 passed; lint, debug/cloudTest APK builds passed |
| S22 / Android 14 / API 34 | 7 passed, 1 opt-in paid cloud test skipped; 0 failures/errors |
| Contributor preservation | 28 test hashes and protected specification hashes unchanged |
| Current deployed candidate | /health and /ready returned 200; original name API returned recommendations; removed catalog/source paths returned 404 |

The seven device checks cover three upload preparation cases, three sort-menu cases and one mock photo → reviewed names → original recommendations/detail flow. They use the isolated `.cloudtest` package; the regular app package/data were preserved. The paid cloud test was skipped and supplies no new live-model quality result for this candidate.

### Current coverage measurements

Measured from the `server-reports` Cobertura XML and `android-reports` JaCoCo HTML artifacts of push CI [39695064797](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/39695064797). Android percentages below use the line counters, not JaCoCo's instruction-percentage column.

| Current scope | Measured coverage |
| --- | --- |
| Server runtime lines | 851/871 = 97.70% |
| Server runtime branches | 200/218 = 91.74% |
| Server combined lines + branches | 1051/1089 = 96.51% |
| Android JVM overall lines | 218/2495 = 8.74% |
| Android domain lines | 39/40 = 97.50% |
| Android local repository lines | 48/52 = 92.31% |
| Android ViewModel lines | 77/87 = 88.51% |

The coverage denominators changed with the restored app and infrastructure additions, so differences from section 4 do not alone establish a quality regression. No new numerical client target is inferred from these results. CI JUnit reports 299 successful records: 193 tests plus106 subtest records.

Current CI reports (1962267): coverage.py rounds its combined display to97%; Android JaCoCo shows instruction coverage separately from the line values above.

![Current server coverage](images/coverage-server-iter3.png)

![Current Android JVM coverage](images/coverage-android-iter3.png)

### Executable scenario map

| Behavior | Current evidence |
| --- | --- |
| Photo preparation, size/orientation/GPS handling, invalid image handling | Preserved UploadImageTest, UploadImageSizeTest and vision tests |
| Reviewed names → original name API → rendered recipe detail | IntegratedBackendFlowTest and server tests/recipes/test_app_flow.py |
| Fridge/profile/favorite ID persistence, sorting and ViewModel wiring | Preserved repository/domain/ViewModel tests and RepositoryReopenTest; original favorite behavior retained |
| Server ID filtering and revision statuses/failure scopes | Preserved recipes and experiments/revision tests |
| PostgreSQL init/refused re-init/reset/rollback/readiness | test_cloud.py with a disposable PostgreSQL instance |
| Snapshot across dataset replacement | PostgreSQL REPEATABLE READ assertion in test_cloud.py |
| OpenRouter payload and sanitized failure behavior | test_cloud.py fake transports; existing revision adapter tests |
| Local launcher and isolated endpoint/install routing | test_demo_launcher.py, test_demo_endpoint.py with real shell/importer and fake platform tools |
| APK selection, isolated package and install command behavior | test_android_install.py with fake platform tools |

Platform-tool tests do not operate a real phone. The S22 tests above provide separate device evidence. Earlier reset/rollback and live-provider probes describe their tested revisions; the latest candidate deployment checked readiness and original API behavior without a new production dataset reset or paid AI call.

### Reproduce from repository root

Requires uv/Python >=3.12, entry JDK21, Android SDK37 and the existing JDK25 daemon criteria. The matching private DB bundle is needed for the documented device/backend flow.

```sh
(cd server && uv sync --locked)
uv run --project server --locked pre-commit run --all-files
(cd server && uv run --locked pytest --cov --cov-report=term-missing --cov-report=xml --cov-report=html --junitxml=test-results.xml)
(cd android && sh ./gradlew lintDebug testDebugUnitTest createDebugUnitTestCoverageReport assembleDebug assembleCloudTest)
# With a separate mock backend, matching DB, and adb reverse tcp:8000 tcp:8000:
(cd android && sh ./gradlew -PcloudDeviceTest -PserverBaseUrl=http://127.0.0.1:8000/ -Pandroid.testInstrumentationRunnerArguments.notClass=com.example.mylittlechef.ExampleInstrumentedTest connectedCloudTestAndroidTest)
```

Use only a disposable test database for TEST_DATABASE_URL: that integration fixture recreates its recipe tables. The isolated package excludes the preserved ExampleInstrumentedTest because it asserts the original package name. The opt-in paid test skips unless enabled explicitly. See the [current source README](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/1962267/README.md) and [deployment instructions](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/1962267/deploy/README.md).

## 3. AI evaluation, acceptance and beta testing

### AI module evaluation — Iteration 3

The required formal evaluation remains incomplete: freeze at least 30 cases, references/judgment method and thresholds before evaluating; record model/settings/prompt/source versions, first measured results and metric-specific failure analysis. Exploratory samples, mock regression tests and one successful live response are not substitutes for this study. Detailed historical research is indexed in [[Research Records|Research-Records]].

#### Revision feature — evaluation record (2026-11-03)

**Goal.** Original: freeze at least 30 cases, references/judgment method and thresholds before evaluating, and record the first measured results with failure analysis. Revised for this record: measure token cost and response reliability of the compact, checked revision request against the original full-row request, with ingredient availability as the only correctness check. Revised-recipe quality, cooking safety and allergies are not evaluated (no human review, no judge run). Vision evaluation is unchanged and still open.

**Cases.** 72 generated cases (frozen before any run) and 60 held-out cases from a second seed with disjoint recipes. Each is one imported recipe and a single-person pantry in one of five strata: complete, seasoning missing, minor ingredient missing, dish-name ingredient missing, several missing (27 of 72 test cases and 17 of 60 held-out cases expect a refusal). Expected verdict: refuse when an ingredient named in the dish name is unavailable, otherwise revise. Assertions are automatic: ingredient ids against the available set, ingredient names still used in steps and tips, change-list consistency, step numbering, retained cooking steps; each checker was validated on inputs with known violations.

**Thresholds** (fixed before results, relative to the original request): input tokens ≤ 0.60×; id violations not more than 5 points above; format errors and consistency issues not more than 3 points above; false refusals and false accepts not more than 5 points above; safety-step retention not more than 2 points below; rejection of revision attempts ≤ 10%; latency and cost not above the original.

**Setup.** `google/gemini-2.5-flash-lite` through OpenRouter chat completions with structured outputs, temperature 0, two repeats per case, at most 4,096 completion tokens, compact-request prompt version 4, assumed seasonings = the ten in `assumed_seasonings.json`. Run through `recipe_revision.pipeline.revise_with_steps` with the default steps ("Default") and with the opt-in retry ("Default + retry"); "Before" is the request and check without the refusal and change-list steps. Commit: [cc5aa56](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/cc5aa56e2f6353960192649e30dbfc11a827fd4e). The case set, thresholds file and scoring scripts are not in the repository at this commit.

| Metric | Threshold | Default, test | Default, held-out | + retry, test | + retry, held-out |
| --- | --- | --- | --- | --- | --- |
| Input tokens vs original (ratio of medians) | ≤ 0.60 | 0.655 fail | 0.666 fail | 0.699 fail | 0.697 fail |
| Ids outside the available set, difference to original | ≤ +5 points | −71 pass | −74 pass | −71 pass | −74 pass |
| Format errors / consistency issues, upper bound of difference | ≤ +3 points | fail (+8.7) | fail (+8.6) | fail (+6.9) | fail (+7.0) |
| False refusal / false accept, upper bound of difference | ≤ +5 points | fail (+12.5) | fail (+18.2) | fail (+17.9) | fail (+25.6) |
| Safety-step retention, lower bound of difference | ≥ −2 points | pass | pass | pass | pass |
| Rejection of revision attempts | ≤ 10% | fail 17.1% | fail 17.8% | pass 5.3% | pass 8.6% |
| Latency / cost vs original | ≤ 1.0 | pass (0.83 / 0.87) | pass (0.92 / 0.96) | pass (0.83 / 0.81) | pass (0.89 / 0.94) |

Measured against the previous state (request and check only), the default steps cut model calls per request from 1.00 to 0.62 (test) and 0.72 (held-out), input tokens per request by 36% and 28%, and cost per request by 26% in both sets. False accepts fell from 11.1% and 23.5% to 0 because the refusal rule is the expected-verdict rule, so this is not independent evidence. Rejection of revision attempts stayed at 17%. The retry cut it to 5.3% and 8.6% and raised false refusals by 3.7 and 5.4 points.

**Failure analysis.** Of 56 rejected answers among 340 stored revisions from the development, tuning, test and held-out sets, 50% add an ingredient row that is not available, usually a seasoning with an invented id, 43% only name an unavailable ingredient in the steps and 7% do both. Deleting the invented row is safe for only 14% of rejected answers because the steps usually mention it. After a retry (13 retried answers on the test set, 14 on the held-out set), 4 and 4 became a revision, 5 and 4 a refusal and 4 and 6 were rejected again. False refusals were 5.0% (test) and 8.1% (held-out) with the default steps. The check does not detect ingredient names that appear in steps but not in the recipe or inventory (one held-out case). Consistency issues, mostly ingredient changes or removals without a matching step edit, were not reduced.

**Limits.** Cases are generated and not human-reviewed; the expected verdict follows the dish-name rule, not an independent judgment. One model, one run per setting, 72 + 60 cases, so intervals are wide. The 72-case set had been used for earlier comparisons; the held-out set is the cleaner check. No model-judge comparison was run.

#### Vision feature — multi-frame evaluation record (2026-11-04)

**Status.** A method check, not the required formal evaluation: about two independent fridges, below the 30 cases the course asks for. It shows the tooling works and gives a direction, not an accuracy claim.

**Question.** Does sending several frames from a short sweep recognise more ingredients than one photo, and which frame-selection rule is best?

**Data.** Six sweep clips and eleven single photos of real fridges, not stored in the repository. The answer key (generic ingredient names per scene) was drafted by one reviewer with a model's help; uncertain items were checked and removed, the rest was not independently verified. Clips of the same fridge count as one unit.

**Criteria** (fixed before results): recall ≥ 0.60; false recognition ≤ 0.30; mean fixes per scan ≤ 6; schema-valid ≥ 0.95. A rule beats another when the paired 95% interval excludes 0 and the difference is at least 0.10.

**Setup.** `google/gemini-2.5-flash-lite` through OpenRouter, frames re-encoded to 1024 px, JPEG quality 85. One call per frame, names merged by union. The model counts a fixed 258 input tokens per image.

| Rule | Recall | False recognition | Fixes per scan |
| --- | --- | --- | --- |
| One photo | 0.433 | 0.435 | 4.5 |
| Evenly spaced frames | 0.600 | 0.775 | 12.3 |
| Sharpest frame per time bin | 0.767 | 0.697 | 10.0 |
| Overlap groups | 0.600 | 0.783 | 12.8 |
| Overlap groups, stricter blur gate | 0.733 | 0.744 | 12.0 |
| Dense (about 2.5 frames/s) | 0.633 | 0.782 | 13.2 |

**Outcome against the criteria.** Several frames recognised more than one photo (overlap groups vs one photo: +0.18 recall, 95% interval +0.05 to +0.35, 3 wins, 0 losses, 3 ties over 6 clips). No rule met the false-recognition limit (0.74–0.78 against 0.30) and the ranking of the multi-frame rules was not stable; the answer key was drafted from nearly the same frames the time-bin rule selects, so that rule is not comparable. The result supports "more than one frame helps recall", not a choice of rule. The app uses the time-bin rule because overlap estimation failed for 62% of real frame pairs.

**Phone timing** (one phone, camera covered, so speed and plumbing only). Analysing a live 1280×720 stream at 30 fps takes 14.5 ms per frame (median; 24.7 ms p95) with no dropped frames; recording a clip and decoding it afterwards takes 124–173 ms per frame.

**Studies that left the app unchanged.** Each had its criteria fixed before the calls; all use the same six clips, so the same limits apply.

| Study | Result | Decision |
| --- | --- | --- |
| Prompt sentence against invented items on blank frames | Blank input fixed (20/20 empty answers); on real clips recall 0.579 → 0.471, false recognition 0.341 → 0.455 | Not adopted |
| Removing similar frames, or clustering them | No arm met the rule; the same arm moved by about 0.22 between frame sets, more than any difference between arms | Time bins kept |
| Cluster first, then split by time | Recall −0.06 to −0.09 and false recognition +0.05 to +0.07 against time bins | Not adopted |
| Embedding to map names to the recipe table | 77.0% of model names already match exactly or by synonym; no threshold kept wrong mappings at or below 2% | Not integrated |

Tooling, key, criteria and studies: `research/experiments/capture/` and `research/experiments/name_mapping/` (merged in [41b2b7c](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/41b2b7c7248894240d65974dbf8b2e06e65a5b09)).

Vision mock replays recorded candidates; revision mock returns a labeled refusal. Structural parsing success does not establish ingredient compliance, semantic revision quality or cooking/allergy safety. Current device checks therefore make no AI accuracy claim.

### Acceptance testing — plan in Iteration 3, results in Iteration 4

The plan is still incomplete: select and freeze at least five user stories, their acceptance scenarios, tester procedure and UAT method by the Iteration 3 deadline. Original requirements remain the reference. Independent UAT results are not available. A filmed user flow, existing-profile manual demo or mock connected test is integration evidence rather than independent UAT.

### Alpha/beta — Iteration 5

Alpha evaluation, prioritized fixes, external beta period, participants, telemetry and qualitative feedback remain future Iteration 5 work. No completed alpha/beta study is claimed. Record tested release, dates, participants, outcomes and issue/fix links when performed. The development cloud deployment is already available; deployment alone does not satisfy beta testing.

<details>
<summary>Historical Iteration2 results and coverage images</summary>

## 4. Historical Iteration 2 integration results — 236a605, 2026-10-20

These measurements belong to the earlier integration implementation, including features/tests subsequently removed. They are retained for comparison and do not describe the restored app. PR #11 was open when measured and was subsequently merged; the current open candidate is PR #12.

| Historical scope | Recorded target | Measured result |
| --- | --- | --- |
| Vision/API | 90% prior draft | 98.37% combined statement/branch |
| Server wiring | 60% prior draft | 93.59% combined |
| Runtime app/filtering/revision | 80% personal integration plan | 98% combined; 932/944 lines (98.73%); 187/198 branches (94.44%) |
| Android overall JVM | No confirmed predeclared numerical target | 13.66% lines; 34 tests |
| Android domain / local repositories | No confirmed predeclared numerical target | 97.50% / 92.31% lines |
| Recipe adapter / ViewModels | No confirmed predeclared numerical target | 81.74% / 87.69% lines |
| Connected device | Critical scenario outcomes | 10 passed |

Historical images: ![Iteration 2 server coverage](images/coverage-server-integrated.png)

![Iteration 2 Android JVM coverage](images/coverage-android-integrated.png)

Fresh clone `236a605` built a new environment, imported DB and APK without copying prior configuration/data/APK; dependency/tool caches were reused. Server 181 tests +106 subtests, JVM34 and connected10 passed with no failures/errors/skips. Android lint/assemble passed; 87 tasks included49 executed/38 up-to-date with build/configuration caches disabled. A second canonical-workspace repeat passed server/Android/runtime checks without operating the phone.

[Historical CI 39295503207](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/39295503207) passed both jobs. Downloaded JUnit contained287 successful records (181 tests +106 subtests). The 48 runtime file hashes matched the local artifact; its manifest identified test-merge `6e47a214`, not the feature commit.

Historical scenarios included catalog mapping/version checks, server favorite-source restoration, latest-response guards and original/AI toggling (RecipeContractTest, RecipeFlowTest, RecipeDetailFlowTest and test_catalog_flow.py). Those added features/tests are not current behavior. The same-build manual flow used an existing profile and restored the original DataStore afterward; it was not new-user UAT.

An earlier `999c79a` fresh clone failed on missing importer path arguments; `8ed22b3` added explicit paths and a launcher regression. A newly added UI assertion was corrected for exact text semantics and rerun. Contributor tests were preserved. Historical warnings included Starlette/httpx deprecation, SQLite ResourceWarnings and DataStore JVM Unsafe output; the final fresh server run recorded40 warnings. Mock/fresh/CI verification made no paid AI calls, and earlier live smoke did not establish semantic or food-safety validity.

</details>
