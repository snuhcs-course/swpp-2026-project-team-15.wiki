# AI Collaboration Report — Iteration 5

**Languages:** [[English|AI-Collaboration-Report-Iteration-5]] · [[한국어|AI-Collaboration-Report-Iteration-5-ko]]

**My Little Chef · Team 15 · December 4, 2026**

**Contributors:** Soohyun An · Hyeokjun Kweon · Ahyoon Choi · Jaehyuk Choi

**Evidence note:** Test results are attributed to the recorded runs. The prompt log contains selected contributor inputs.

## 1. Where AI was used

- **Hyeokjun Kweon** used Codex for Android changes from heuristic evaluation, UAT and alpha feedback. Hyeokjun chose the interaction requirements and checked device behavior, including fridge selection, recipe refresh, camera rotation and alpha follow-up. [PR 30](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/30) · [PR 33](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/33)
- **Soohyun An** used Codex (GPT-6.1 Sol) for the recipe revision evaluation runner, including request budgets, checkpoints and output records. Soohyun defined the measurement scope and approved paid execution. [PR 27](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/27)
- **Ahyoon Choi** used Codex (GPT-6) for Compose previews, screen layout, light and dark styling, and Kotlin build diagnosis. Ahyoon specified the visual changes and reviewed the results. [PR 34](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/34)
- **Jaehyuk Choi** used Claude Code (Opus 5.5) for opt-in telemetry, crash and ANR collection, and cooking events. Jaehyuk set the scope and reviewed the implementation and test evidence. [PR 31](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/31)

## 2. Prompt history

| Contributor | Verbatim input |
| --- | --- |
| Hyeokjun, Nov 24 | 특히 실제 추천 화면에서 추가→완료 안내→실행 취소가 연결되는지 확인하고, 독립 컴포넌트 검사만으로 전체 흐름이 검증됐다고 판단하지 마. |
| Soohyun, Nov 20 | 429 응답 횟수와 실제 retry 횟수 구분 |
| Ahyoon, Nov 29 | 일단 온보딩 각 스텝, 냉장고 기본, 레시피 기본, 내 정보 기본 화면 각각 프리뷰 코드 만들어 |
| Jaehyuk, Nov 26 | ㄱㄱ. telemetry는 뭐 등록할건지? crash하고 latency 등 말고 또 뭐있지? |

See the [[prompt log|AI-Collaboration-Report-Iteration-5-Prompt-Log]] for additional inputs and the [[individual records|AI-Collaboration-Report-Iteration-5-Individual-Records]] for each contributor's work and review.

## 3. What AI did well

Codex turned the alpha report about a missing ingredient into a repeatable mushroom fried rice test. The regression checks the same fridge and stored recipe from the recommendation card through detail and cooking confirmation. The scripted test also checks the refusal message and verifies that the fridge contents stay intact. Claude Code implemented crash reporting that stores a minimal record and sends it on the next launch only with consent. Emulator checks captured one crash event without exception text or a stack trace and verified consent-declined cleanup.

## 4. Hallucinations and errors

Soohyun found that the runner counted HTTP 429 responses as retry attempts and that the tests encoded the same mistake. The clarification led to separate counters and regression assertions. [Correction](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/7e68229) Ahyoon caught a build correction that assumed the wrong tab-state variable. Ahyoon redirected the diagnosis to the code used by CI. Kotlin compilation recovered. The local DataStore test failures and the later green GitHub run came from separate environments.

## 5. Prompt revisions

**Hyeokjun, before:** “기존 목록이 있는 상태에서 다시 요청한다면 가능한 범위에서 목록을 유지하면서 진행 상태를 보여줘.”

**After:** “레시피 새로고침을 할 때, 목록이 아예 다 안 보이게 해줘(즉 처음에 레시피를 찾고 있어요 상태처럼 만들어줘. 지금은 새로고침 시 뒷배경에 기존 레시피가 여전히 보여서)”

After reviewing the screen, Hyeokjun asked for a clear loading state. The app hides the cards while refreshing and restores the previous list if the request fails. The device check covered both states.

## 6. Human review and decisions

The team set the product behavior, privacy boundaries and acceptance criteria. Hyeokjun reported the misplaced tour highlight and reviewed the phone behavior. Soohyun defined what counts against the evaluation budget. Ahyoon specified which layout changes to keep or revert. Jaehyuk scoped crash collection before any in-app reporting interface and reviewed the opt-in event payload. These are recorded review and decision contributions. Individual records provide limited evidence of direct hand-written patches.

## 7. Takeaways

Specify what users should see during loading and after failure. Define the unit of measurement before implementation, and record the build, consent state and model mode with release evidence.
