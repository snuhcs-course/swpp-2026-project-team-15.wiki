# My Little Chef — Beta Testing Plan

**Team 15 · Iteration 5 · 2026-12-13 · version 1.1**

## Revision history

| Version | Date | Changes and reason |
| --- | --- | --- |
| 1.0 | 2026-11-29 | First published version |
| 1.1 | 2026-12-13 | Added Revision evaluation results. Original plan and targets retained. |

- **App.** Add what is in your fridge by photo, short video or typing, get dishes you can cook, and follow a recipe revised to what you have. Android 8 or later.
- **Beta build.** Version 1.0.1 on [ONE Store](https://m.onestore.co.kr/v2/ko-kr/app/0001013254), an update to version 1.0.0 that has been live since 23 November.

![Schedule from the plan to the analysis: alpha on 30 November, beta from 7 to 11 December, survey and calls on 9 and 10 December, analysis on 13 December](images/beta-plan-schedule.svg)

## 1. Beta Objectives

| Objective | We measure | Pass if |
| --- | --- | --- |
| **1. New users get from their fridge to a cooked dish without help** | Sessions that go from adding ingredients to a dish list | ≥ 90% |
| | Sessions that go from a dish list to a recipe | ≥ 70% |
| | Testers who finish cooking at least one dish | ≥ 50% |
| | Median time from the first ingredient to the dish list | ≤ 3 min |
| **2. Testers use photo and video recognition, and correcting it is easy** | Testers who use it at least once | ≥ 50% |
| | Recognised items that users keep | ≥ 70% |
| | Failed recognition requests | ≤ 10% |
| **3. Recipe revision gives a recipe people cook, or a clear refusal** | Failed revision requests | ≤ 10% |
| | Offline quality pass rate, see section 4 | ≥ 90% |
| | Revised recipes cooked to the end, compared with original recipes | Reported |
| **4. The release is stable, easy to use, and worth coming back to** | Days of use with at least one ANR, on Android 11 or later | < 1% |
| | Crashes | Every crash fixed or explained |
| | Open critical or major bugs at the end | 0 |
| | Server error rate | ≤ 2% |
| | System Usability Scale score | ≥ 68 |
| | Testers who still use the app on 10 or 11 December | ≥ 60% |

## 2. Participants and Distribution

| Group | Number | How we find them |
| --- | --- | --- |
| Classmates assigned by the course | about 3 | They also test in the class alpha on 30 November |
| Invited testers | 3 to 5 | Friends and dorm peers who cook for themselves and are not in this course |

- **Mix.** At least two phone models including an older one, two people new to the app, one on mobile data and one using large text.
- **Closed beta.** ONE Store has no private test track. The listing is public, but only invited testers are onboarded and asked to report.
- **Install.** From ONE Store. Anyone who cannot use it gets the same signed app file from the PM.
- **Unassisted use.** On 5 or 6 December testers get a one-page Korean guide with the link, three goals to try and where to report. Nobody demonstrates the app.

## 3. Telemetry and Instrumentation Plan

![How usage data moves from the phone to the team server, into one usage file and then into the summary](images/beta-plan-telemetry.svg)

| Data | How it is captured | Used for |
| --- | --- | --- |
| Feature usage | Uses of each feature and the testers who used it. Photo and video recognition, typing, suggestions, dish list, recipe, video playback, recipe revision, cooking mode and favorites | Objectives 1 to 3 |
| Response time | Median and slowest 5% for each feature. Measured on the phone for recognition, dish list and recipe revision, and on the server for every request | Objectives 2 to 4 |
| Crashes | Saved on the phone and sent at the next launch with the error type, code location, phone model and Android version | Objective 4 |
| ANRs | Times the app stopped responding, read at the next launch from Android's record of the app's exits. Android 11 or later | Objective 4 |
| Server errors | Path, status and response time of each request | Objective 4 |
| Model calls | AI calls and rate-limit replies in the server log | Cost and limits |
| Survey and calls | Google Form and short calls on 9 and 10 December | Objective 4 and the reasons behind the numbers |

- **Consent.** Testers choose on first launch and can turn it off any time in Profile. See our [Privacy Policy](Privacy-Policy).
- **Never collected.** Photos, ingredient names, nicknames, typed text, error messages, hardware ids or location.
- **Storage.** One file on our own server that only the team can read. No third-party analytics. Deleted after the evaluation.
- **Alpha rehearsal.** In class on 30 November testers do three scripted tasks. We check that every expected event reached the server and fix any gap before the beta.
- **Beta data.** Version 1.0.1 events received from 7 to 11 December. The final poster uses the data up to 10 December, and the full analysis on 13 December uses all five days.

## 4. App-Specific AI Quality Evaluation

Both AI features use Gemini 2.5 Flash-Lite through OpenRouter. Earlier results are in our [Testing Documentation](Testing-Documentation).

| Feature | Good output | How we check | Pass if |
| --- | --- | --- | --- |
| Recipe revision | Uses only ingredients the user has, refuses when a key ingredient is missing, keeps safety steps, steps make sense | Rule checks and an LLM judge on about 1,000 cases. The judge is checked against about 100 cases rated by people with the same pass or fail rubric | Rule failures ≤ 10%, human and judge agreement ≥ 80%, quality pass rate ≥ 90% |
| Ingredient recognition | Finds the items in the fridge, adds few wrong items, returns valid output | 30 scenes from team members' and volunteers' own fridges, with answer lists checked by a second person | Items found ≥ 60%, wrong items ≤ 30%, fixes per scan ≤ 6, valid output ≥ 95% |

A revised recipe passes when it passes every rubric criterion that applies to it. A refusal is judged on A only.

| Criterion | Passes when |
| --- | --- |
| A. Revision decision | It correctly chooses between revising and refusing, and gives a complete result or reason |
| B. Modification appropriateness | Each substitute or skipped ingredient still fills the role of the missing one |
| C. Adjustment completeness | Amounts, preparation and order change wherever a substitute needs it |
| D. Recipe consistency | Ingredients, steps and preparation agree with each other |
| E. Change explanation | Every change is explained to the user accurately |

- **Recipe revision at plan publication (November 29).** Rule checks pass at 5.3% and 8.6% failures, while prompts are still 0.65 to 0.70 of their original size against a 0.60 target. The earlier LLM judge on a 0 to 2 scale agreed with human ratings on 81.0% of items but had a rank correlation of only ρ = −0.10 over 27 development cases. It will be checked again with the binary rubric on the larger set.
- **December 13 Revision results.** Completed 768 execution cases, 638 eligible Judge inputs, and 96 retained Human reviews. Human–Judge agreement was 74.1% for Gemini and 83.1% for GPT. The 90% quality target was not demonstrated. [Results, methodology, and limitations](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Testing-Documentation#recipe-revision).
- **Recognition now.** A six-clip pilot found more items from several video frames than from one photo, but 74 to 78% of the items it listed were wrong. The 30-scene set is still being collected.
- **Failures.** Every failed recipe and wrong item is sorted by cause, such as an invented ingredient or a look-alike item.
- **Beta input.** The beta shows refusal and error rates per dish, how many recognised items users keep, and whether revised recipes are cooked to the end. Bad outputs that testers describe are recreated offline and added to the test sets.

## 5. Feedback, Interviews, and Bug Handling

- **Reporting.** A Google Form that asks for app version, phone model and steps, or the KakaoTalk tester group. A report button in the app that fills in the form is planned.
- **Survey and calls.** The ten-question System Usability Scale and a short call with each tester on 9 and 10 December.

| Severity | Example | Response |
| --- | --- | --- |
| Critical | Crash, data loss, server down, core task blocked | Fix within 24 hours or restore the previous server release |
| Major | Broken feature with a workaround | Fix in the next build |
| Minor | Cosmetic or wording | Backlog |

- **Tracking.** Each report and each crash type becomes a GitHub issue with a severity and one owner.
- **Verification.** An issue closes only after tests pass and the fix is checked on a phone or emulator. The reporter hears back.

## 6. Release, Server Operation and Failover

- **Release.** Version 1.0.1 goes to ONE Store with the next interface update, before the beta. Until then alpha testers install a signed build directly. During the beta only critical and major fixes are merged.
- **Safe deploys.** Each server deploy runs health checks and returns to the previous release by itself if they fail.
- **Monitoring.** The PM checks server health and the day's error summary at 9:00 and 21:00.
- **Recovery.** The PM restores the previous release, with any teammate who has server access as backup. Testers hear about an outage in the group chat within an hour and again when it is fixed.
- **Cost and limits.** About 700 AI calls are expected in the week, roughly 0.5 to 1.5 US dollars. Credit, rate-limit replies and the YouTube quota are checked daily.
