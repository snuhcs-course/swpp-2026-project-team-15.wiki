# My Little Chef — Testing Documentation

**Team 15 · Updated December 13, 2026 · version 1.3**

**Field-beta evidence period:** December 7–11, 2026, KST. Verified against the log downloaded December 13.

**Beta build:** Version 1.0.1 (versionCode 2), source [465f8b7](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/465f8b773fba242122d1d0cb300bf6ff24f1c761)

| Evidence                        | Result                                                                                                                    |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Beta source checkpoint          | Server, Android and ARM CI passed. Oracle reported the same commit and returned ready.                                    |
| Automated tests                 | Server 1,258 passed, 1 skipped. Android JVM 190 passed.                                                                   |
| Emulator on the preceding build | 17 selected instrumentation tests passed across the Debug and CloudTest variants. A scripted end-to-end flow also passed. |
| UAT Cycle 2                     | 131 accepted, 5 rejected, 6 untested. Acceptance was 96.3% of executed steps.                                             |
| Alpha                           | Four testers, 17 unaided completions and 3 with difficulty across 20 tasks. Mean SUS 75.625/100.                          |
| Field beta                      | 351 events from eight opt-in installs across 25 sessions on version 1.0.1, December 7–11 KST.                             |

[Submission-build CI and artifacts](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/47336988020) · [Deployment run](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/47337588133)

**Revision history.** v0.1–0.8 introduced test plans, coverage, AI evaluation and UAT Cycle 1 (October 20–November 20). v0.9 added Cycle 2 and alpha (December 2). v1.0 corrected SUS and added the December 4 emulator results. v1.1 records the merged build and condenses historical evidence. v1.2 (December 13) adds the expanded Revision evaluation and Human–Judge comparison. v1.3 (December 13) replaces interim telemetry with verified results for the planned December 7–11 Beta period.

## 1. Test responsibility and schedule

CI runs server, Android and ARM checks on pull requests and on pushes to `main` or `feat/**`. The server job runs lint, type, integration-policy and pytest checks. The Android job runs lint, JVM tests and APK builds. The ARM job runs pytest and checks the runtime image. Device checks run separately when a device or emulator is available.

| Area                            | Recorded test contribution                                                                                                                                                                                        |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Android UI and state            | Hyeokjun Kweon, HE/UAT and alpha regression tests in [PR 30](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/30) and [PR 33](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/33). |
| Server and AI evaluation runner | Soohyun An, evaluator, model-client integration and checkpoints in [PR 27](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/27).                                                                   |
| Recognition and telemetry       | Jaehyuk Choi, multi-frame and usage-event tests in [PR 15](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/15) and [PR 31](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/31).   |
| UI redesign and compilation     | Ahyoon Choi, [PR 34](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/34). Main CI passed after merge.                                                                                             |

Standing component maintenance ownership, the new-code test policy and branch-protection enforcement still need team confirmation. The [team schedule](https://docs.google.com/spreadsheets/d/1yPhCE9JO4yCT3sBmM0J7XwLPChvMKI4ER1keE1YTvek/edit?gid=1533464390) tracks release and test work.

## 2. Unit and integration testing

**Plan.** Use pytest and pytest-cov for the server, with FastAPI's test client and fixture-based providers for external calls. Android uses JUnit, coroutine test dispatchers, JaCoCo and Compose instrumentation. The reported Android targets cover domain rules, local storage and ViewModels. UI interaction and camera behavior are assessed with instrumentation. Third-party library implementations and fixture code are outside the coverage scope.

**December 4 results at 465f8b7.** Server coverage combines statements and branches from the hosted coverage XML. Android uses JaCoCo line counts. The 95% server and domain targets cover core logic. Local storage and ViewModel targets reflect the original team plan.

| Component          | Covered / eligible | Result | Target     |
| ------------------ | -----------------: | -----: | ---------- |
| Server, combined   |      2,048 / 2,126 | 96.33% | 95%, met   |
| Android domain     |          497 / 500 | 99.40% | 95%, met   |
| Android local data |          127 / 178 | 71.35% | 85%, below |
| Android ViewModel  |          600 / 702 | 85.47% | 90%, below |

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

**Plan and setup.** Evaluate execution performance and response quality on **128 frozen server recipes × six synthetic inventories = 768 combinations**, initially once each. Inventory records presence, not quantity. This is an offline Revision test, not recommendation ranking or actual cooking. Targets follow the [Beta Testing Plan](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Beta-Testing-Plan).

Baseline code `a2fd094` used OpenRouter `google/gemini-2.5-flash-lite` at temperature 0 with a 4,096-token cap. Direct Gemini `gemini-3.5-flash-lite` and OpenAI `gpt-6-luna` judged identical saved responses using the same [binary A–E rubric](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/27de11f/docs/reviews/revision-evaluation-rubric-v1.md). Recipe Pass requires all applicable criteria to pass. Refusals use A only.

**Human reference.** Soohyun An labeled a fixed-seed, inventory-stratified sample of 100 Gemini-valid responses without using Judge scores for selection. Four defective sources were excluded, leaving **96 responses: 56 revised and 40 refused**. Judge scores were compared with these Human labels.

**Results · December 10, 2026, summarized December 13.** After rerunning 25 transport failures, outcomes for the same 768 combinations were **197 revised, 441 refused, 23 unchanged and 107 failed**.

| Execution metric | Target | Result |
| --- | --- | --- |
| Processing latency, p50 / p95 | - | 2.671 / 9.034 s, 483 initial model-invoking cases |
| Validation failures | ≤10% | 75/768 (9.8%), met |
| All execution failures | - | 107/768 (13.9%) |

Latency includes preparation, validation and re-asks, excluding checkpoint persistence and separate reruns. The other 285 initial cases required no model call.

| Quality measure | Target | Gemini | GPT |
| --- | --- | --- | --- |
| Human–Judge Pass/Fail agreement | ≥80% | 235/317 (74.1%), below | 266/320 (83.1%), met |
| Binary correlation, MCC | - | 0.243 | 0.637 |
| Recipe Pass · matched revised responses | ≥90% | 142/185 (76.8%), below | 44/185 (23.8%), below |

Both Judges evaluated 638 revised/refused responses. Gemini produced 14 invalid judgments, including 12 revised cases, leaving **185 jointly valid revisions** for comparison. Agreement and MCC use jointly scored A–E items, excluding N/A. Invalid judgments are not counted as Revision failures. Human Recipe Pass was **21/56 (37.5%)**. Different Judge settings, Gemini-valid sampling and a single Human evaluator limit generalization.

**Failures and follow-up.** Failures comprised 75 validation failures, 31 output-length errors and one API/transport error. Human review found stale instructions, ingredient-form mismatches and inaccurate explanations. A six-case paired prompt pilot showed no demonstrated improvement and was not adopted.

**Methods and evidence:** [execution performance](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/27de11f/docs/reviews/revision-performance-en.md) · [Human sampling and Judge comparison](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/27de11f/docs/reviews/revision-judge-comparison-en.md) · [Judge-rated quality](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/27de11f/docs/reviews/revision-quality-en.md) · [commands and provider settings](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/27de11f/research/experiments/revision_evaluation/README.md) · [pilot](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/27de11f/docs/reviews/revision-improvement-pilot-ko.md). The [full setup and supplementary A–D analysis](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Testing-Documentation/6c5d2531b166dedfaceb440b6851a16a4d452fa9#recipe-revision) remain in the prior Wiki revision. Raw recipes, observations and Human labels are not public, so full reproduction requires the retained artifacts.

**Earlier frozen evaluation.** A separate committed 36-case set produced 36/36 schema-valid replies, validator acceptance of 21/27 (77.8%, below 85%), refusal recall of 9/12 (75.0%, below 80%), and median latency of 1.4 s (within 8 s). [Frozen cases, original thresholds and historical results](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Testing-Documentation/bc5f2c484b80678c93967570e2dab422a3ff1c1f#recipe-revision).

### Ingredient recognition

**Plan.** Score recall, false recognition, edits per scan and valid output against reviewed ingredient lists. The preset gates are ≥0.60, ≤0.30, ≤6 and ≥0.95, respectively. [Methods and experiment scripts](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/41b2b7c7248894240d65974dbf8b2e06e65a5b09/research/experiments/capture/recognition/README.md).

**Results.** The November 4 method check used six clips and eleven photos from about two independent fridge scenes with partially reviewed labels. Single-photo recall was 0.433 and false recognition was 0.435. Multi-frame recall was 0.600–0.767, with false recognition of 0.697–0.783 and 10.0–13.2 fixes per scan. Every measured arm exceeded the false-recognition limit. A representative frozen set of 30 cases and cross-checked labels remain pending. The published [Beta Testing Plan](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Beta-Testing-Plan) records the intended collection.

## 4. Acceptance and usability testing

**Plan.** The five frozen stories and 11 Given/When/Then criteria are in Requirements and Specifications. Exercise scan correction, inventory changes, recommendations, recipe detail and AI revision. Record the device, build, expected and observed outcome, and remaining failures. The UAT workbook records results by tester and step.

| Round                 | Evidence                                                      | Follow-up                                                                                                                                                                                                              |
| --------------------- | ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cycle 1 · November 16 | 71/71 executed stages accepted on a Galaxy S22.               | Clarify duplicate feedback and photo wait-time expectations. [Workbook](https://docs.google.com/spreadsheets/d/1J7aPDev5ue1Ab3ggGa_JhIbkcWJWh0sTdccf44wXyJQ/edit).                                                     |
| Cycle 2 · November 23 | Two Galaxy S23 testers. 131 accepted, 5 rejected, 6 untested. | Four rejected camera-permission steps and one fridge manage-mode step. See the accompanying workbook and UAT analysis. [Workbook](https://docs.google.com/spreadsheets/d/1pGaCDLnEFAsU4gy25Qosk47YvPtdDBLL0ZCNYGV9fLo) |

HE/UAT changes added review and undo paths, a clearer recipe-refresh state, and cooking guidance. [PR 30](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/30). The [December 4 redesign](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/34) refines layout, search, sorting, profile and light/dark styling. The latest verification is automated. A device-based visual pass for the redesign remains open. See the linked earlier Wiki revision for the detailed HE and Cycle 1 record.

## 5. Alpha and field beta

**Alpha plan and results.** Four classmates performed five scenarios each on November 30 and in follow-up. The [worksheets](https://docs.google.com/spreadsheets/d/149xTnKHheNgp9XNTl23Kj0brH697m1kXTgNaBGz86h0/edit) record 17 unaided completions, 3 with difficulty and 0 blocked. Responses of 62.5, 75, 82.5 and 82.5 give a SUS mean of 75.625, correcting the December 2 figure of 76.25. Tested build hashes were unrecorded.

| Finding                                                        | Follow-up                                                                                                                                 |
| -------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Misaligned tour highlight and inconsistent missing ingredients | PR 33 and emulator regressions cover tour alignment and the mushroom recipe example.                                                      |
| Broad recognition categories and incorrect candidates          | Test approved, representative scenes with checked labels.                                                                                 |
| Repeat scrolling and haptics at a sheet boundary               | Reproduce on the release candidate. [PR 32](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/32) was closed without merge. |

**Field beta.** December 7–11 KST on ONE Store 1.0.1. The verified log records **351 events from eight opt-in installs and 25 sessions**.

| Measure                                 | Target                           | Result                                           |
| --------------------------------------- | -------------------------------- | ------------------------------------------------ |
| Ingredient entry → successful dish list | ≥90%                             | 8/12 (66.7%), below                              |
| Successful dish list → recipe opened    | ≥70%                             | 8/11 (72.7%), met                                |
| Revision failures                       | ≤10%                             | 1/9 (11.1%), above                               |
| Installs recording cooking completion   | ≥50% of testers                  | 2/8 installs; tester denominator unverified      |
| Received crash / ANR reports            | ANR <1% of eligible install-days | 0 / 0; Android 11+ exposure unknown              |
| Server 5xx / matched API requests       | ≤2%                              | 0/195, met; requests include all client versions |

Median / nearest-rank p95 client response times were **3,506 / 4,565 ms** for recognition (n=24), **6,273 / 10,590 ms** for dish lists (n=18), and **2,607 / 4,292 ms** for Revision (n=9). All three medians exceeded 500 ms. First ingredient → successful dish list took a median 79.8 s among eight completed sessions, meeting the three-minute target.

Exposure is nine KST install-days. Zero ANR reports do not establish the <1% target. Revision outcomes were six revised, two refused and one failed.

**Beta feedback.** Testers found recognition and ingredient entry convenient, and reported AI-suggestion display and scrolling issues. The [Release Readiness Report](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Release-Readiness-Report) summarizes these reports, verification status and remaining risks. [Beta Testing Plan](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Beta-Testing-Plan)

[Earlier Wiki revision](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Testing-Documentation/e6991c854b2885a25ed67156918d59e3db66e845)
