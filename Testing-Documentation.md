# My Little Chef — Testing Documentation

**Languages:** [[English|Testing-Documentation]] · [[한국어|Testing-Documentation-ko]]

**Team 15 · Iteration 3 candidate · 2026-10-22 · version 0.3**

## Revision history

| Version | Date | Changes |
| --- | --- | --- |
| 0.1–0.2 | 2026-10-20 | Iteration 2 methods, targets, measured integration results and future evaluation plan |
| 0.3 | 2026-10-22 | Restored contributor app behavior; PostgreSQL/OpenRouter/deployment checks; current results separated from historical integration results |

## 1. Scope, responsibility and schedule

The current candidate is [1962267](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/19622674c5f0bef9fa14ae57cf98386f94a95293) on [PR #12](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/12), targeting main. The PR is open. This exact candidate is deployed to the Oracle ARM development host; the main-triggered deployment path has not yet been exercised by merging this PR.

The app retains Hyeokjun's `88d3380` behavior, including `1edadc0` and `546c3a7` persistence/sorting, and Suhyeon's `89fc8ba` server filtering/revision. Android uses the original name-based `POST /recipes/recommend`; the existing ID-based server revision endpoint remains available. Added catalog/source endpoints, catalog-version headers, integrated original/AI UI and favorite-source restoration have been removed. They are not current test requirements.

| Planning item | Status |
| --- | --- |
| Component test-maintenance owners | Pending team confirmation |
| Client-layer numerical coverage targets | Pending; no prior agreed numerical targets confirmed |
| Required-check enforcement / hosted device scheduling | Pending team decision |
| Frozen AI evaluation and first results | Due in Iteration 3; incomplete |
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
