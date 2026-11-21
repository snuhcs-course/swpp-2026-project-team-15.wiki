# AI Collaboration Report — Iteration 4

**Period:** 2026-11-09 to 2026-11-20  
**Tools:** Codex (model/version varied by session; versions are identified only where recorded)

**Contributors:** Soohyun An · Hyeokjun Kweon · Ahyoon Choi · Jaehyuk Choi  
**Evidence note:** Prompt excerpts are selected examples, not complete conversation exports. Test results are attributed to their recorded runs; the documentation conversation did not perform the UAT.

## 1. Where AI was used

- **Recipe data pipeline and deployment preparation — Soohyun An:** Codex supported planning and implementation of recipe crawling, title deduplication and ingredient normalization, entity generation, review tooling, and recipe-image deployment preparation. The work proceeded through staged OpenSpec proposals and implementation tasks. Soohyun set category quotas and data-quality decisions, reviewed mappings, chose recovery behavior, and constrained production actions to read-only investigation or explicitly gated release steps.
- **Revision-evaluation Runner — Soohyun An:** Codex helped analyze existing Revision code and experiments, define a versioned artifact contract and fixtures, and implement the first Runner task. Soohyun specified resumable execution, pre-request checkpoints, preservation of interrupted attempts and costs, assumed-staple recording, and separate JSON parse and structural-validity metrics. The Judge input transformation was kept outside the Runner scope.
- **Android usability and visual redesign — Hyeokjun Kweon:** Codex implemented requested Iteration 3 heuristic-evaluation improvements and later screen redesign work in Compose, wiring existing ViewModels and repositories and preparing tests and device-review builds. Work included direct ingredient entry, undo after deletion, recognition review beside the source photo, ingredient relationships, recipe search and refresh, post-cooking inventory cleanup, recipe-specific AI suggestions, onboarding, guidance, and fridge/recipe UI refinements. Hyeokjun defined the interaction decisions, reviewed screens, and requested corrections.
- **Ahyoon Choi — project dialogue and requirements clarification:** Through conversations with Ahyoon, Codex revised Iteration 4 Requirements and Specifications and Design Documentation, integrated user-flow and API-reference material, removed obsolete Iteration 2 pages and navigation references, and updated Testing Documentation with Cycle 1 UAT results and follow-up actions. Ahyoon clarified that the recipe database is prebuilt and that OpenRouter should not be described as selecting recipes from it. The UAT record states 71 executed scenarios accepted, zero rejected or blocked, and mean satisfaction of 3.92/5; these were recorded UAT results, not tests performed in the documentation conversation. Ahyoon also clarified that the After UAT analysis was a separate deliverable, requested evaluator details be removed, and later requested its deletion.
- **YouTube-based dishes, videos and recipes — Jaehyuk Choi:** Claude Code (Sonnet 5.5, then Opus 5.5) replaced the recipe database for the ONE Store release: dish suggestion from a fixed list of 128 dishes with closed answer choices, stored YouTube links re-checked at serving time, recipes structured from the videos with Gemini video input, the re-implemented revision, beta-week telemetry, and the merge with #23/#24 ([PR #25](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/25)). Jaehyuk set the architecture, study rules and scope, and approved pushes and the server migration; AI did not run the UAT or decide copyright questions.

## 2. Selected prompt history

- **Soohyun, 2026-11-11:** “서로 다른 ID의 레시피라도 실질적으로 동일할 수 있으니, 원본은 보존하되 추후 중복 검수가 필요하다는 걸 명세에 분명히 반영해.” This clarified that deduplication must preserve source records for later review.
- **Soohyun, 2026-11-14:** “한 레시피 당 재시도 횟수 넘어가면, 그 다음 후보로 넘어가 근데 연속적으로 레시피들이 실패하면 중단하고 알리도록.” This set candidate-level retry and consecutive-failure stop behavior.
- **Soohyun, 2026-11-20:** “request_prepared 상태의 미확인 요청도 HTTP-attempt budget에 포함하는 것으로 명시하고, task 1 구현 시작해.” This made the Runner's request accounting rule explicit.
- **Hyeokjun, 2026-11-11:** “실제 위치 정보가 없는 경우 임의의 인식 상자를 만들어 표시하지 마.” This constrained recognition review to evidence actually available from the model.
- **Hyeokjun, 2026-11-13:** “사용자가 확인하기 전에는 냉장고에 저장하지 말고, 불확실한 결과에서는 재촬영이나 직접 수정으로 이동할 수 있게 해줘.” This clarified the save boundary and recovery routes.
- **Hyeokjun, 2026-11-19:** “직접 입력과 사진 인식 결과 검토는 밑에서 올라오는 바텀시트로 바꾸고, 촬영만 전체 화면으로 유지해줘.” This distinguished review presentation from the camera flow.
- **Ahyoon, 2026-11-20:** “openrouter를 요리 추천에 사용한다는 게 뭔 말이야? 요리 db는 사전에 구축되어 있는 거잖아” clarified the distinction between the prebuilt recipe catalog and AI recipe revision. Ahyoon later clarified that the After UAT analysis was a standalone deliverable, requested evaluator details be removed, and requested deletion of the analysis and workbook.
- **Jaehyuk, 2026-11-19:** “magicnumber로 판단기준세우지말고 다 수치 보고 해석해” This replaced fixed pass/fail thresholds in the studies with full result tables interpreted in words.
- **Jaehyuk, 2026-11-20:** “UI는 혁준님 것을 우선하되, 서버동작이 달라져 지원 불가능것만 제외하고, …” This set the rule for merging #24: Hyeokjun's screens, the new server's data underneath.

Additional work-specific details and individual contributions are in [[Individual Records|AI-Collaboration-Report-Iteration-4-Individual-Records]].

## 3. What AI did well

- **Kept long data decisions reviewable:** Codex translated evolving crawler and normalization choices into staged changes, source-preserving data outputs, CSV review steps, and HTML comparison tools. Soohyun retained decisions about quotas, duplicate handling, ingredient mappings, and quality exclusions.
- **Made interruption behavior explicit:** Runner planning separated durable artifacts from Judge input, defined resume behavior, and clarified when a request becomes chargeable against the HTTP-attempt budget. This reduced ambiguity around interrupted calls.
- **Implemented UI changes from concrete feedback:** Hyeokjun's screen review drove changes to onboarding, fridge density, bottom-sheet entry/review, and in-app guidance. The reported device verification also uncovered an input-dismissal defect that isolated component tests had missed.
- **Kept document results traceable:** The Wiki testing report distinguished the Iteration 4 checkpoint from historical automated results and reported UAT outcomes with evidence limitations and follow-up actions instead of treating the UAT as automated testing.

## 4. Errors and corrections

- **Crawler test broke SSL imports:** Codex replaced `socket.socket` with a function in `tools/recipe_entities/tests/test_build.py`, assuming imports would remain valid. CI exposed that `ssl` requires `socket.socket` to remain a class. The issue was reproduced on Python 3.13 and fixed in `be15f4d`; the contributor report records one failed CI run and a follow-up patch.
- **UI design and interaction gaps:** Hyeokjun's first reviewed implementation did not carry the design through onboarding, left excessive space in the fridge, and presented entry differently from the reviewed design. A real device walkthrough also found that typed draft input could be dismissed without confirmation although isolated sheet tests passed. Codex revised the screens and state observation, then added two real-entry integration tests. Repair time was not recorded.
- **UAT artifact boundary and attribution:** Codex initially treated the separate After UAT workbook companion as a Wiki page and added navigation references. The user corrected the format; Codex removed those references. Evaluator identity was also included in the draft companion/workbook, then removed at the user's request. The separate Markdown and workbook were ultimately deleted. The Testing Documentation retains aggregate results and findings without those artifacts.

These issues required follow-up work. Only the failed CI run is quantified; total repair time was not recorded.

## 5. Prompt revisions and clarifications

### Runner checkpoint semantics

- **Earlier request:** Preserve an interrupted attempt through runtime checkpointing.
- **Clarification:** Persist a `request_prepared` checkpoint before each HTTP request, count unconfirmed requests against the HTTP-attempt budget, and verify checkpoint persistence does not change Revision behavior or evaluation results.
- **Result:** The durable boundary and accounting rule were explicit enough to guide the first Runner task and preserve uncertain in-flight request records.

### Android review flow

- **Earlier request:** Apply the reviewed photo-centered design while preserving existing HE behavior.
- **Clarification:** Use bottom sheets for direct entry and recognition review, retain full-screen camera capture, and guide first-time users through the actual app tabs without triggering destructive or AI actions.
- **Result:** The clarification specified the distinct interaction for each flow and the safety behavior of the tutorial.

### Documentation artifact boundary

- **Earlier assumption:** Treat the After UAT analysis as an additional Wiki page.
- **Correction:** The user specified that it was a standalone companion to the spreadsheet and should not be linked from the Wiki; later both companion artifacts were requested to be removed.
- **Result:** The Wiki Testing Documentation is self-contained for UAT outcomes and follow-up, while the temporary companion artifacts are absent.

## 6. Human review and manual decisions

Soohyun set recipe selection and normalization decisions, reviewed generated mappings, constrained deployment investigation, and clarified Runner requirements. Hyeokjun determined interaction behavior, checked rendered screens and real device flows, and requested corrections. Ahyoon directed requirements and design revisions, UAT reporting and follow-up, clarified how the separate After UAT deliverable should be handled, and corrected the recipe-database description. These are product, data, and editorial decisions; Codex performed the implementation and editing.

## 7. Takeaways for Iteration 5

- Define operational boundaries and stop conditions before starting long-running data collection or evaluation.
- Verify complete user flows on a device, including typing, dismissal, cancellation, and recovery; component tests alone may miss state-observation problems.
- State the destination and lifecycle of each deliverable before creating Wiki navigation or submission artifacts, and minimize personal details in shared evidence.
- Keep aggregate UAT results, evidence limits, and follow-up actions in the durable Testing Documentation.
