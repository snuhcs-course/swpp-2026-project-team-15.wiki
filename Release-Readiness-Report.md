# Release Readiness Report

**My Little Chef · Team 15 · Interim report · Updated December 13, 2026**

**Field-beta evidence cutoff:** December 9, 2026, 16:20 KST.

**December 13 update:** Added completed offline Revision evaluation results.

## 1. Executive Summary and Release Decision

The field beta runs December 7–11 KST on ONE Store version **1.0.1** (versionCode **2**). The evaluated Android source commit is [`465f8b773fba242122d1d0cb300bf6ff24f1c761`](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/465f8b773fba242122d1d0cb300bf6ff24f1c761). The release build used 1.0.1 version metadata with that source. The production server reported the same commit at the evidence cutoff. In-class and invited tester counts await the participation records. [ONE Store](https://m.onestore.co.kr/v2/ko-kr/app/0001013254) · [[Beta Testing Plan|Beta-Testing-Plan]]

**Provisional decision: No-Go for wider release.** Continue the invited beta. Both measured app workflows exceeded the 500 ms target, there was no usage evidence for recipe revision or cooking mode, and the current exposure cannot establish reliability. Reassess after the full beta and the controlled AI evaluation.

## 2. Quantitative Telemetry Analysis

The production telemetry summary uses app events received from December 7 at 00:00 KST through the cutoff, filtered to version 1.0.1. It covers 90 events from two opt-in installs observed across two install-days. [Telemetry definitions and summary code](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/465f8b773fba242122d1d0cb300bf6ff24f1c761/research/experiments/telemetry)

| Metric | Target | Interim result |
| --- | --- | --- |
| ANR rate | <1% of eligible install-days | No ANR reports across two observed install-days. Android 11+ exposure is unknown for this sample. |
| Crash reports | Review and resolve or explain each crash | Zero received reports. Crash and ANR records depend on the app being reopened. |
| Response time | <500 ms | Recognition median 2,749 ms, p95 3,584 ms (n=7). Dish list median 6,618 ms, p95 7,642 ms (n=6). Both had zero observations under 500 ms. Revision n=0. |
| Ingredients added → successful dish list | ≥90% of eligible sessions | 2/3 (66.7%). |
| Successful dish list → recipe opened | ≥70% of eligible sessions | 1/3 (33.3%). |
| Cooking completion | ≥50% of testers complete a dish | 0/2 observed installs completed a dish. The tester denominator awaits participation records. |
| Server errors | ≤2% | 0/64 matched API requests returned 5xx. The request log includes all client versions. |

Each workflow rate uses session events and their order. App response times are client measurements and use a nearest-rank p95. Matched API requests had a median of 119.5 ms and a p95 of 8,374 ms. That server series uses a separate, version-mixed population.

| Feature | Uses | Feature | Uses |
| --- | ---: | --- | ---: |
| Photo or video recognition | 7 | Typed ingredient additions | 0 |
| Suggested ingredient additions | 9 | Pantry staple additions | 2 |
| Dish list | 6 | Dish opened | 2 |
| Recipe view | 2 | AI recipe revision | 0 |
| Cooking mode started | 0 | Video playback | 1 |
| Favorite added | 2 | Favorite removed | 0 |

The final comparison will add survey results, return usage on December 10–11 and any recognition or revision outcomes recorded after the cutoff.

## 3. App-Specific AI Quality Evaluation

**Recipe revision.** An earlier controlled run covered 36 fixed cases. All 36 responses met the schema. The validator accepted 21/27 non-refusal replies (77.8%) against that experiment's 85% gate. Refusal recall was 9/12 (75.0%) against its 80% gate. In a separate post-alpha scripted case, a response that reintroduced an unavailable ingredient under an alias was rejected. The current beta window contains zero revision events. The planned quality target is 90% with human–judge agreement of at least 80%. **December 13 offline update:** 768 recipe–inventory combinations were executed, with 638 revised/refused responses evaluated by Gemini and GPT. Human–Judge agreement on 96 reviewed responses was 74.1% and 83.1%, respectively. Recipe Pass on 185 matched valid revised responses was 76.8% and 23.8%, below the 90% target. [Evaluation results and limitations](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Testing-Documentation#recipe-revision). [Controlled cases](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/465f8b773fba242122d1d0cb300bf6ff24f1c761/research/experiments/dish_revision) · [Alias regression](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/33)

**Ingredient recognition.** A method check from roughly two independent fridge scenes found multi-frame recall of 60.0–76.7%, with false recognition of 69.7–78.3% and 10.0–13.2 edits per scan. False recognition and correction effort exceeded the planned limits of 30% and six edits. Seven field recognition uses show engagement. Their correctness needs reviewed ground truth or tester feedback. The planned 30-scene evaluation requires independently checked labels. [[Testing Documentation|Testing-Documentation]]

## 4. Defects, Regression Evidence, and Test Readiness

| Finding | Status at cutoff | Evidence |
| --- | --- | --- |
| Tour highlight offset and inconsistent missing-ingredient indicators | Fixes merged. Candidate-build device retest remains open. | PR #33 includes tour and mushroom regressions. |
| Camera permission recovery | Open. Verify deny, retry, grant and gallery on the released APK. | Four Cycle 2 camera steps were rejected. The earlier emulator build covered the gallery path after denial. |
| Wrong or overly broad recognition candidates | Open quality risk. | Alpha observations and the controlled recognition check. |
| Boundary scrolling and haptics in the recognition sheet | Open reproduction on 1.0.1. | PR #32 closed without merge. |

Server, Android and ARM CI passed at the evaluated source commit. The server passed 1,258 tests with one skipped and Android passed 190 JVM tests. The separate scripted end-to-end and 17 selected instrumentation checks ran on the earlier `4124662` build. Review channel feedback for any critical or major defects and record the evidence used to close each one. [Candidate CI](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/47336988020) · [PR #33](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/33) · [PR #32](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/32) · [[Testing Documentation|Testing-Documentation]]

## 5. Final Readiness Assessment and Hypothetical Action Plan

1. **Core workflow and deployment.** Retest camera permission recovery and the fridge-to-recipe flow on the released APK on representative devices. Record the binary, server commit, reproduction steps and results. Close confirmed critical or major issues after a verified regression check.
2. **Performance and reliability.** Measure client and server times separately by feature and report sample sizes and tail latency. Track Android 11+ exposure and review any received crash or ANR reports. Compare the full-period results with the published targets.
3. **AI quality.** Run the reviewed recognition set, record its model and dataset versions, and compare Human review with the Judge. Use the [completed Revision evaluation](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Testing-Documentation#recipe-revision) to prioritize ingredient-form handling, stale instructions, explanation accuracy, and output-length failures. Retain examples of failed outputs and their user impact.
4. **Privacy and usability.** Verify that disabling usage reporting stops transmission. Review tester feedback and SUS results, then confirm the fixes on the same app version before revising the release decision.
