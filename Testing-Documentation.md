# My Little Chef — Testing Documentation

**Languages:** [[English|Testing-Documentation]] · [[한국어|Testing-Documentation-ko]]

**Team 15 · Iteration 2 implementation candidate · 2026-10-20 · version 0.2**

## Document Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 0.1 | 2026-10-20 | Separate testing page with implemented coverage scope, commands, final candidate/CI/device results and limits |
| 0.2 | 2026-10-20 | Explicit responsibility, plan/results and future evaluation sections; linked research details without changing recorded targets/results |

## 1. Test Responsibility and Schedule

This page records the Iteration 2 test methods, measured integration results and limitations for the Android app and server. Results refer to the verified feature-branch candidate, not merged main.

### Plan

Component test-maintenance ownership and client-layer numerical targets have not been fully confirmed by the team. Existing authorship is not substituted for an agreed maintenance assignment. No new owner, retrospective target or merge-policy commitment is invented here.

### Current execution and remaining decisions

The existing CI runs server and Android checks on pull requests and main pushes. Connected device checks are local. Required-check enforcement and hosted UI scheduling are not established by these measurements; test-maintenance ownership and the policy for feature authors to add tests remain team decisions.

## 2. Unit and Integration Testing

### Plan

Use pytest/TestClient, temporary SQLite, mock providers and fake transports for server behavior; JUnit/Gson/coroutines-test and temporary DataStore for local Android state; AndroidX/Compose for device integration. External providers are isolated in normal tests. Every PR and main push runs server lint/format/tests and Android lint/JVM/coverage/build. Connected tests use a separate local mock backend and authorized device; they are not in hosted CI.

Coverage includes app, recipe_filtering and recipe_revision. Research runners, importer utilities, test support, generated/platform code and third-party dependencies are excluded from server runtime coverage; their applicable tests still run. All automatic Python assertions are under server/tests. The explicit live checker under tests/manual is not auto-collected.

Existing work attribution locates the tests: Jaehyuk's API/detection work, Hyeokjun's Android persistence/sorting and Suhyeon's filtering/revision. Existing schedule entries do not fully establish long-term maintenance ownership for every new integration test; this page does not invent a team assignment.

#### Reproduce from repository root

Requires uv/Python>=3.12, entry JDK21, Android SDK37 and the existing Gradle daemon criteria (JDK25). Device run used S22/Android14/API34. The separate private560-ingredient DB bundle is required for the real backend/device flow; it is not redistributed here. Both providers are mock, keys empty, for ordinary verification.

```sh
(cd server && uv sync --locked)
uv run --project server --locked pre-commit run --all-files
(cd server && uv run --locked pytest --cov --cov-report=term-missing --cov-report=xml --cov-report=html --junitxml=test-results.xml)
(cd android && sh ./gradlew --no-configuration-cache --no-build-cache lintDebug testDebugUnitTest createDebugUnitTestCoverageReport assembleDebug)
# Start the documented mock backend with the matching DB; configure adb reverse8000:
(cd android && sh ./gradlew --no-configuration-cache --no-build-cache connectedDebugAndroidTest)
```

See the source [README](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/236a605/README.md) for launcher/import instructions and the distinction between mock and live providers.

### Results — 2026-10-20

#### Plan versus results

Earlier vision/API90% and wiring60% targets and the personal combined-runtime80% integration target are retained below. Numerical client-layer coverage goals were not present in the supplied prior plan, so client measurements are not presented as having met a retrospectively invented target. Overall JVM line coverage does not measure full UI acceptance.

| Component | Recorded target | Actual result |
| --- | --- | --- |
| Vision/API | 90% prior draft | 98.37% combined statement/branch |
| Server wiring | 60% prior draft | 93.59% combined |
| Runtime app/filtering/revision | 80% personal integration plan | 98% combined;932/944 lines(98.73%);187/198 branches(94.44%) |
| Android overall JVM | No predeclared numerical target available | 13.66% lines;34 tests passed |
| Android domain / local repositories | No predeclared numerical target available | 97.50% /92.31% lines |
| Recipe adapter / ViewModels | No predeclared numerical target available | 81.74% /87.69% lines |
| Connected device | Critical scenario outcomes | 10 passed |

![Integrated server coverage](images/coverage-server-integrated.png)

![Integrated Android JVM coverage](images/coverage-android-integrated.png)

Fresh GitHub clone236a605 generated a new environment, imported DB and debug APK without copied prior configuration/data/APK. Dependency/tool caches were reused. Server181 tests/106 subtests passed; JVM34 and connected10 passed, with0 failures/errors/skips. Android lint/assemble also passed;87 tasks included49 executed/38 up-to-date from setup, with build/configuration cache disabled and both test tasks actually executed.

A second fresh clone in the canonical local workspace independently passed server/pre-commit/Android lint/JVM/coverage/assemble and runtime-only smoke checks in the background. That repeat did not operate the phone; it does not count as another connected/device run.

[Both hosted CI jobs passed](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/39295503207) for this PR head. Downloaded CI JUnit contains287 successful records:181 tests plus106 subtest records. The runtime artifact's48 file hashes match the locally tested archive; its manifest records the GitHub test-merge checkout6e47a214 rather than relabeling it as the feature commit.

#### Implemented scenario coverage

| Behavior / source requirement | Executable evidence |
| --- | --- |
| Photo candidates → reviewed names → catalog → new recommendations → rendered original; US02/03/04/05 | test_catalog_flow.py, RecipeContractTest, IntegratedBackendFlowTest |
| Unknown/duplicate/ambiguous names and stale catalog | Catalog resolver and mismatch/no-provider tests |
| Add/remove/deduplicate, persistence and real store reopen; US01/03/06 | Original repository tests and RepositoryReopenTest |
| Refresh/sort/error/retry/favorite-source restoration; US04/06 | RecipeFlowTest; original lookup makes no AI call |
| Old response/cancellation versus new inventory; NFR05/06 | Deferred-response and generation-guard tests |
| Original/suggestion toggle, refusal and shared/individual failures; US05/NFR03 | RecipeDetailFlowTest and preserved server revision tests |
| Upload size/EXIF, empty/error recognition | Original upload/provider/router tests |
| Clean launcher's CSV/DB paths and idempotence | test_demo_launcher.py executes the real shell/importer with synthetic CSVs and stub platform tools |

The final same-build manual run selected the synthetic gallery image, edited/saved a candidate, displayed unknown-name disclosure, sorted, opened original/AI-status detail and restored a saved favorite after process restart. This used an existing profile/inventory; it is not new-user UAT. Original app DataStore was restored byte-for-byte afterward.

#### Failures found and limitations

The first earlier fresh clone999c79a failed because the launcher omitted explicit importer paths. Commit8ed22b3 added the correct CSV/DB arguments and a shell-level regression, preserving the importer. A newly authored UI assertion initially used partial text under exact-match semantics; it was corrected to the complete expected text and the suite rerun. No original test was weakened, deleted or skipped.

Existing Starlette/httpx deprecation and SQLite ResourceWarnings remain visible (40 warnings in the final fresh server run; count varies with fixture finalization). Android's DataStore dependency emits a JVM Unsafe warning. These are not hidden as clean-warning results.

No external AI calls were made in final mock/fresh/CI verification. Recorded earlier free-quota live checks are smoke evidence, not semantic or food-safety validation. Mock vision replays a response chosen by image hash; mock revision is an explicit canned refusal. Allergen/tool metadata, authoritative one-serving conversion and source URLs remain incomplete. Formal frozen AI evaluation, independent UAT and alpha/beta results are not established by these checks.

## 3. AI Module Testing — first required in Iteration 3

### Plan

Formal evaluation remains to be completed: at least30 frozen cases, appropriate references/methods and thresholds committed before results, with model/settings/prompt/version and per-metric failure analysis. Existing exploratory samples are not retroactively relabeled as this frozen evaluation.

### Results

Final integration checks used mocks and therefore do not establish semantic AI accuracy. Historical comparisons are indexed in [[Research Records|Research-Records]]. Future formal results must state the criterion, actual measurement and conclusion here, linking the detailed analysis instead of repeating it.

## 4. Acceptance Testing — plan in Iteration 3, results in Iteration 4

### Plan

To be completed in Iteration3: choose and freeze at least5 user stories with their acceptance scenarios and the UAT method. The original requirements and acceptance criteria remain unchanged.

### Results

Independent UAT has not been conducted. The connected tests and same-build manual flow above are integration evidence, not independent user acceptance results.

## 5. Beta Testing — Iteration 5

### Plan

To be completed in Iteration5: alpha evaluation, prioritized fixes, external beta over the required period, participants, telemetry and qualitative-feedback collection.

### Results

No completed alpha/beta study or cloud deployment is claimed. Actual tested release, period, participants, outcomes and issue/fix links must be recorded when performed.

## Source and reproducibility reference

Source `236a6055e87f472056b6976ff2fdf987a03431b2` is the open [main-target integration PR #11](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/11), not merged main. Original client88d3380/backend1edadc0 and recipe89fc8ba commits remain ancestors. Existing contributor tests and protected specification references retain their original hashes.
