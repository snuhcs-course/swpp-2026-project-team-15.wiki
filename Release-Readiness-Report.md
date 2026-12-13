# Release Readiness Report

**My Little Chef · Team 15 · Updated December 13, 2026**

**Field-beta evidence period:** December 7–11, 2026, KST.

**December 13 update:** Verified full-period Beta telemetry and added channel feedback.

## 1. Executive Summary and Release Decision

The field beta ran December 7–11 KST on ONE Store version **1.0.1** (versionCode **2**). The evaluated Android source commit is [`465f8b773fba242122d1d0cb300bf6ff24f1c761`](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/465f8b773fba242122d1d0cb300bf6ff24f1c761). The release build used 1.0.1 version metadata with that source. The production server reported the same commit at the December 9 check. Four in-class testers participated. Telemetry recorded eight opt-in installations. [ONE Store](https://m.onestore.co.kr/v2/ko-kr/app/0001013254) · [Beta Testing Plan](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Beta-Testing-Plan)

**Release assessment: Conditionally ready for limited release.** Beta feedback did not identify an app-wide blocker, and testers used recognition, ingredient entry and recipe recommendations. Repeated-refusal and empty AI-suggestion screens remain unresolved in specific paths. Response-time and some workflow and offline AI-quality targets were missed. These limitations require follow-up before broader release.

## 2. Quantitative Telemetry Analysis

The production telemetry summary covers December 7–11 KST by server receipt time, filtered to app version 1.0.1. It records **351 events from eight opt-in installs across 25 sessions and nine KST install-days**, verified against the log downloaded December 13. [Telemetry definitions and summary code](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/465f8b773fba242122d1d0cb300bf6ff24f1c761/research/experiments/telemetry)

| Metric                                   | Target                                   | Result                                                                                                                                                                                  |
| ---------------------------------------- | ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ANR rate                                 | <1% of eligible install-days             | No ANR reports across nine KST install-days. Android 11+ exposure is unknown for this sample.                                                                                           |
| Crash reports                            | Review and resolve or explain each crash | Zero received reports. Crash and ANR records depend on the app being reopened.                                                                                                          |
| Response time                            | <500 ms                                  | Recognition median 3,506 ms, p95 4,565 ms (n=24). Dish list median 6,273 ms, p95 10,590 ms (n=18). Revision median 2,607 ms, p95 4,292 ms (n=9). All three medians exceeded the target. |
| Ingredients added → successful dish list | ≥90% of eligible sessions                | 8/12 (66.7%), below.                                                                                                                                                                    |
| Successful dish list → recipe opened     | ≥70% of eligible sessions                | 8/11 (72.7%), met.                                                                                                                                                                      |
| Revision failures                        | ≤10% of requests                         | 1/9 (11.1%), above. Six revised, two refused, one failed.                                                                                                                               |
| Cooking completion                       | ≥50% of testers complete a dish          | 2/8 observed installs recorded cooking completion. The tester denominator awaits participation records.                                                                                 |
| Server errors                            | ≤2%                                      | 0/195 matched API requests returned 5xx. The request log includes all client versions.                                                                                                  |

Each workflow rate uses session events and their order. App response times are client measurements and use a nearest-rank p95. Matched API requests had a median of 120 ms and a p95 of 7,285 ms. That server series uses a separate, version-mixed population. Cooking completion events do not verify actual cooking success.

| Feature                        | Uses | Feature                    | Uses |
| ------------------------------ | ---: | -------------------------- | ---: |
| Photo or video recognition     |   24 | Typed ingredient additions |    1 |
| Suggested ingredient additions |   16 | Pantry staple additions    |    6 |
| Dish list                      |   19 | Dish opened                |   15 |
| Recipe view                    |   15 | AI recipe revision         |    9 |
| Cooking mode started           |    7 | Video playback             |    1 |
| Favorite added                 |    4 | Favorite removed           |    0 |

No separate SUS survey was conducted during beta testing. The small opt-in sample limits generalization.

## 3. App-Specific AI Quality Evaluation

### Recipe revision

The expanded offline evaluation executed **768 recipe–inventory combinations**. Gemini and GPT evaluated 638 completed revised/refused responses.

| Measure | Target | Gemini | GPT |
| --- | --- | --- | --- |
| Human–Judge agreement · 96 reviewed responses | ≥80% | 74.1%, below | 83.1%, met |
| Recipe Pass · 185 jointly valid revised responses | ≥90% | 76.8%, below | 23.8%, below |

Recipe Pass requires every applicable A–E criterion to pass. [Evaluation results and limitations](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Testing-Documentation#recipe-revision)

**Earlier controlled evaluation · 36 cases**

| Measure | Target | Result |
| --- | --- | --- |
| Schema validity | ≥95% | 36/36 (100%), met |
| Validator acceptance · non-refusal replies | ≥85% | 21/27 (77.8%), below |
| Refusal recall | ≥80% | 9/12 (75.0%), below |

A separate post-alpha regression verified rejection of an unavailable ingredient reintroduced under an alias. [Controlled cases](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/465f8b773fba242122d1d0cb300bf6ff24f1c761/research/experiments/dish_revision) · [Alias regression](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/33)

### Ingredient recognition

The method check used roughly **two independent fridge scenes**.

| Multi-frame measure | Target | Result |
| --- | --- | --- |
| Recall | ≥60% | 60.0–76.7%, met in the method check |
| False recognition | ≤30% | 69.7–78.3%, above |
| Correction effort | ≤6 edits per scan | 10.0–13.2, above |

Recognition accuracy on Beta inputs was not measured. [Testing Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Testing-Documentation)

## 4. Defects, Regression Evidence, and Test Readiness

| Finding                                                              | Status at cutoff                                                                                                                            | Evidence                                                                                                              |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Tour highlight offset and inconsistent missing-ingredient indicators | Fixes merged. A tester reported alignment improved in steps 1–3, with slight overlap remaining in step 4. Device verification remains open. | PR #33 includes tour and mushroom regressions.                                                                        |
| Camera permission recovery                                           | Open. Verify deny, retry, grant and gallery on the released APK.                                                                            | Four Cycle 2 camera steps were rejected. The earlier emulator build covered the gallery path after denial.            |
| Wrong or overly broad recognition candidates                         | Open quality risk.                                                                                                                          | Alpha observations and the controlled recognition check.                                                              |
| Boundary scrolling and haptics in the recognition sheet              | Testers still report vibration and screen shaking. Reproduction remains open.                                                               | Beta feedback. PR #32 closed without merge.                                                                           |
| AI-suggestion display                                                | Tester reports need reproduction.                                                                                                           | Cooking start can reopen a refused suggestion. Another tester reported an empty suggestion when tuna was unavailable. |

Server, Android and ARM CI passed at the evaluated source commit. The server passed 1,258 tests with one skipped and Android passed 190 JVM tests. The separate scripted end-to-end and 17 selected instrumentation checks ran on the earlier `4124662` build. [Candidate CI](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/47336988020) · [PR #33](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/33) · [PR #32](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/32) · [Testing Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Testing-Documentation)

Testers found recognition and ingredient entry convenient. They also reported label-orientation and categorization limitations. Requested improvements include greater recommendation variety and easier correction of ingredient availability.

## 5. Final Readiness Assessment and Hypothetical Action Plan

Limited release is supported by observed use of the core workflow and tester feedback. This does not establish that all release criteria are met. Before broader release, verify the impact of the reported AI-suggestion issues, complete device retests and reassess the unmet targets.

1. **Core workflow and deployment.** Reproduce AI-suggestion display issues and retest camera permission recovery and the fridge-to-recipe flow on the released APK on representative devices. Record the binary, server commit, reproduction steps and results. Close confirmed critical or major issues after a verified regression check.
2. **Performance and reliability.** Measure client and server times separately by feature and report sample sizes and tail latency. Track Android 11+ exposure and review any received crash or ANR reports. Compare the full-period results with the published targets.
3. **AI quality.** Run the reviewed recognition set, record its model and dataset versions, and compare Human review with the Judge. Use the [completed Revision evaluation](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Testing-Documentation#recipe-revision) to prioritize ingredient-form handling, stale instructions, explanation accuracy, and output-length failures. Retain examples of failed outputs and their user impact.
4. **Privacy and usability.** Verify that disabling usage reporting stops transmission. Confirm fixes on the same app version and collect a follow-up SUS survey before revising the release decision.
