# My Little Chef — Testing Documentation

**Team 15 · Beta evidence through December 9, 2026, 16:20 KST**

**Beta build:** Version 1.0.1 (versionCode 2), source [465f8b7](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/465f8b773fba242122d1d0cb300bf6ff24f1c761)

| Evidence | Result |
| --- | --- |
| Beta source checkpoint | Server, Android and ARM CI passed. Oracle reported the same commit and returned ready. |
| Automated tests | Server 1,258 passed, 1 skipped. Android JVM 190 passed. |
| Emulator on the preceding build | 17 selected instrumentation tests passed across the Debug and CloudTest variants. A scripted end-to-end flow also passed. |
| UAT Cycle 2 | 131 accepted, 5 rejected, 6 untested. Acceptance was 96.3% of executed steps. |
| Alpha | Four testers, 17 unaided completions and 3 with difficulty across 20 tasks. Mean SUS 75.625/100. |
| Field beta through December 9, 16:20 KST | 90 events from two opt-in installs using 1.0.1. Final feedback and measurements cover December 7–11. |

[Submission-build CI and artifacts](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/47336988020) · [Deployment run](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/47337588133)

**Revision history.** v0.1–0.8 introduced test plans, coverage, AI evaluation and UAT Cycle 1 (October 20–November 20). v0.9 added Cycle 2 and alpha (December 2). v1.0 corrected SUS and added the December 4 emulator results. v1.1 records the merged build and condenses historical evidence.

## 1. Test responsibility and schedule

CI runs server, Android and ARM checks on pull requests and on pushes to `main` or `feat/**`. The server job runs lint, type, integration-policy and pytest checks. The Android job runs lint, JVM tests and APK builds. The ARM job runs pytest and checks the runtime image. Device checks run separately when a device or emulator is available.

| Area | Recorded test contribution |
| --- | --- |
| Android UI and state | Hyeokjun Kweon, HE/UAT and alpha regression tests in [PR 30](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/30) and [PR 33](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/33). |
| Server and AI evaluation runner | Soohyun An, evaluator, model-client integration and checkpoints in [PR 27](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/27). |
| Recognition and telemetry | Jaehyuk Choi, multi-frame and usage-event tests in [PR 15](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/15) and [PR 31](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/31). |
| UI redesign and compilation | Ahyoon Choi, [PR 34](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/34). Main CI passed after merge. |

Standing component maintenance ownership, the new-code test policy and branch-protection enforcement still need team confirmation. The [team schedule](https://docs.google.com/spreadsheets/d/1yPhCE9JO4yCT3sBmM0J7XwLPChvMKI4ER1keE1YTvek/edit?gid=1533464390) tracks release and test work.

## 2. Unit and integration testing

**Plan.** Use pytest and pytest-cov for the server, with FastAPI's test client and fixture-based providers for external calls. Android uses JUnit, coroutine test dispatchers, JaCoCo and Compose instrumentation. The reported Android targets cover domain rules, local storage and ViewModels. UI interaction and camera behavior are assessed with instrumentation. Third-party library implementations and fixture code are outside the coverage scope.

**December 4 results at 465f8b7.** Server coverage combines statements and branches from the hosted coverage XML. Android uses JaCoCo line counts. The 95% server and domain targets cover core logic. Local storage and ViewModel targets reflect the original team plan.

| Component | Covered / eligible | Result | Target |
| --- | ---: | ---: | --- |
| Server, combined | 2,048 / 2,126 | 96.33% | 95%, met |
| Android domain | 497 / 500 | 99.40% | 95%, met |
| Android local data | 127 / 178 | 71.35% | 85%, below |
| Android ViewModel | 600 / 702 | 85.47% | 90%, below |

The server CI suite skipped one OpenCV-dependent test. That test passed separately at [4124662](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/4124662aeac1dbb03c6c11d65eb0427713b27cfb) with the optional dependency. The merge from 4124662 changed Android UI files. Prioritize storage recovery and ViewModel state transitions to close the coverage gaps.

![Server CI coverage report](images/server-coverage.png)

![Android CI JaCoCo report](images/android-coverage.png)

**Reproduce** with Python 3.13 and JDK 21, using the configured Android SDK.

```sh
(cd server && uv sync --locked && uv run --locked pytest --cov --cov-report=xml -rs)
(cd android && sh ./gradlew lintDebug testDebugUnitTest createDebugUnitTestCoverageReport assembleDebug assembleCloudTest)
```

**Emulator evidence at 4124662.** Eleven Debug checks, two alpha regressions and four camera checks passed on Android 16 / API 36. The first Debug camera run timed out. The four camera tests passed on CloudTest with camera permission granted and the matching rotation host. In a separate local client–server flow, the tester denied camera access, chose a synthetic gallery photo, removed one candidate and saved rice and green onion. The recommendation and detail both marked mushroom as missing. The scripted revision was refused, the original recipe remained available and 12 client usage events reached the local server. Production AI quality remains to be measured.

## 3. AI module testing

### Recipe revision

**Plan.** [36 frozen cases](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/465f8b773fba242122d1d0cb300bf6ff24f1c761/research/experiments/dish_revision/cases.json) cover 12 recipes and three inventory states per recipe. Check the response schema, ingredient and source-row constraints, correct refusal, and latency. The [evaluation record](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/465f8b773fba242122d1d0cb300bf6ff24f1c761/research/experiments/dish_revision) records the runner and fixed settings. The first run used Gemini 2.5 Flash Lite at temperature 0, with cases and thresholds fixed at `feda56e` before results at `b98d33f`.

| Frozen metric | Threshold | Recorded result |
| --- | ---: | --- |
| Schema-valid replies | ≥95% | 36/36, met |
| Post-check pass among non-refusals | ≥85% | 21/27 (77.8%), below |
| Wrongful refusals on revise cases | ≤10% | 0/24, met |
| Refusal recall | ≥80% | 9/12 (75.0%), below |
| Refusal precision | ≥90% | 9/9, met |
| Median latency | ≤8 s | 1.4 s, met |

**Follow-up.** Earlier generated test and holdout sets (72 and 60 cases) showed that retries reduced check rejection to 5.3% and 8.6%; token and consistency targets remained unmet. [Previous evaluation and reproduction](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/41b2b7c7248894240d65974dbf8b2e06e65a5b09/research/experiments/revision_input/README.md). The [runner PR](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/27) records one authorized live smoke. [PR 33](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/33) added scripted regressions for unavailable ingredients, alias equivalence, and omitted ingredients that reappear in instructions. A current representative live evaluation and human validation of the judge remain pending.

### Ingredient recognition

**Plan.** Score recall, false recognition, edits per scan and valid output against reviewed ingredient lists. The preset gates are ≥0.60, ≤0.30, ≤6 and ≥0.95, respectively. [Methods and experiment scripts](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/41b2b7c7248894240d65974dbf8b2e06e65a5b09/research/experiments/capture/recognition/README.md).

**Results.** The November 4 method check used six clips and eleven photos from about two independent fridge scenes with partially reviewed labels. Single-photo recall was 0.433 and false recognition was 0.435. Multi-frame recall was 0.600–0.767, with false recognition of 0.697–0.783 and 10.0–13.2 fixes per scan. Every measured arm exceeded the false-recognition limit. A representative frozen set of 30 cases and cross-checked labels remain pending. The published [Beta Testing Plan](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Beta-Testing-Plan) records the intended collection.

## 4. Acceptance and usability testing

**Plan.** The five frozen stories and 11 Given/When/Then criteria are in Requirements and Specifications. Exercise scan correction, inventory changes, recommendations, recipe detail and AI revision. Record the device, build, expected and observed outcome, and remaining failures. The UAT workbook records results by tester and step.

| Round | Evidence | Follow-up |
| --- | --- | --- |
| Cycle 1 · November 16 | 71/71 executed stages accepted on a Galaxy S22. | Clarify duplicate feedback and photo wait-time expectations. [Workbook](https://docs.google.com/spreadsheets/d/1J7aPDev5ue1Ab3ggGa_JhIbkcWJWh0sTdccf44wXyJQ/edit). |
| Cycle 2 · November 23 | Two Galaxy S23 testers. 131 accepted, 5 rejected, 6 untested. | Four rejected camera-permission steps and one fridge manage-mode step. See the accompanying workbook and UAT analysis. |

HE/UAT changes added review and undo paths, a clearer recipe-refresh state, and cooking guidance. [PR 30](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/30). The [December 4 redesign](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/34) refines layout, search, sorting, profile and light/dark styling. The latest verification is automated. A device-based visual pass for the redesign remains open. See the linked earlier Wiki revision for the detailed HE and Cycle 1 record.

## 5. Alpha and field beta

**Alpha plan and results.** Four classmates performed five scenarios each on November 30 and in follow-up. The [worksheets](https://docs.google.com/spreadsheets/d/149xTnKHheNgp9XNTl23Kj0brH697m1kXTgNaBGz86h0/edit) record 17 unaided completions, 3 with difficulty and 0 blocked. Responses of 62.5, 75, 82.5 and 82.5 give a SUS mean of 75.625, correcting the December 2 figure of 76.25. Tested build hashes were unrecorded.

| Finding | Follow-up |
| --- | --- |
| Misaligned tour highlight and inconsistent missing ingredients | PR 33 and emulator regressions cover tour alignment and the mushroom recipe example. |
| Broad recognition categories and incorrect candidates | Test approved, representative scenes with checked labels. |
| Repeat scrolling and haptics at a sheet boundary | Reproduce on the release candidate. [PR 32](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/32) was closed without merge. |

**Field beta.** December 7–11 on ONE Store 1.0.1. The December 9 snapshot records 90 events from two opt-in installs. The [[Release Readiness Report|Release-Readiness-Report]] gives the interim reliability, latency and workflow results. The final testing record will include tester feedback and verified defect retests. [[Beta Testing Plan|Beta-Testing-Plan]]

[Earlier Wiki revision](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Testing-Documentation/e6991c854b2885a25ed67156918d59e3db66e845)
