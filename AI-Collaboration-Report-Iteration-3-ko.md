# AI 협업 보고서 — Iteration 3

**언어:** [[English|AI-Collaboration-Report-Iteration-3]] · [[한국어|AI-Collaboration-Report-Iteration-3-ko]]

**작성:** 안수현(PM) · **참여:** 권혁준, 최아윤, 최재혁  
**도구:** Codex (GPT-6.1 Sol: 수현, 혁준; GPT-6 Luna, GPT-6: 아윤), Claude Code (Opus 5.5, Sonnet 5.5: 재혁)
**기간**: 2026-10-26~2026-11-06

## 1. AI를 사용한 곳

- 런처 아이콘 및 배경 — 수현: Codex를 활용해 냉장고와 셰프 모자를 조합한 앱 아이콘 및 배경 이미지를 생성하고 수정했다. Android 리소스는 [c3b2f06](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/c3b2f06)에서 추가됐으며, 이후 클라이언트 작업에서 실제 사용되는 런처 리소스 참조가 변경됐다.
- Android UI 및 레시피 연동 — 혁준: Codex를 활용해 냉장고 재료 삭제 및 저장, 재료 아이콘과 정렬, 테마, 레시피 API 연동, AI Revision 요청 및 캐싱, 회귀 테스트를 구현했다. 관련 파일에는 `FridgeViewModel.kt`, `IngredientPresentation.kt`, `CloudRecipeRevisionSession.kt` 등이 있다([a3166e8](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/a3166e8)).
- 레시피 이미지 및 테스트 — 아윤: Codex를 활용해 Pixabay 설정과 이미지 처리, 정적 이미지 제공, 오프라인 테스트를 작업했다. 관련 코드는 `tools/crawlers/pixabay/`와 `server/tests/test_recipe_image_static.py`에 포함된다([d66be20](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/d66be20), [f02c996](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/f02c996)). 해당 후속 변경은 `41b2b7c` `main` 체크포인트 이후의 `feat/iter3-recipe-server` 브랜치에 있다.
- 재료 인식 및 레시피 수정 — 재혁: Claude Code를 활용해 연구 계획 수립, 다중 프레임 촬영 및 업로드, 간결한 Revision 요청 및 검증, 실험, 테스트, 문서화를 진행했다. 관련 코드는 `domain/sweep/`, `server/recipe_revision/`, `research/experiments/`에 포함된다([PR #14](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/14), [PR #15](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/15), [PR #19](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/19)).

한편 혁준은 초기 기능 아이디어와 재료 아이콘 분류를 구상하고 정렬 동작을 결정했다.

## 2. 실제 프롬프트 기록

주요 프롬프트 기록은 다음과 같다.

- 수현(11월 3일): “냉장고 기준으로 가운데 정렬해줘. 셰프 모자의 정렬은 신경쓰지말고.”

- 혁준(11월 2일): “총 정렬은 3가지. 추가순(식재료를 추가한 순서대로 정렬), 가나다순, 분류순.”

- 아윤(11월 6일): “서버 스태틱 이미지 저장소를 server/recipe_images/images가 아니라 server/static/images/recipes로 바꿔줘. 관련해서 env 기본 값이나, 서버쪽 연결이나, 등등 다 바꿔줘.”

- 재혁(11월 2일): “naive함에 대한 token-efficient한 개선판 + robustness만 원한거긴한데”

추가 프롬프트와 개인별 작업, 검토 내용은 각각 [[프롬프트 로그|AI-Collaboration-Report-Iteration-3-Prompt-Log]], [[개인별 기록|AI-Collaboration-Report-Iteration-3-Individual-Records]]을 참고한다.

## 3. AI가 잘한 점

- 대량 데이터 매핑 및 클라이언트 연동: Codex는 혁준이 정한 디자인 방향을 바탕으로 식재료 560개의 분류, 아이콘, 배경색 매핑 초안을 생성했다. 혁준은 이를 검토하고 수정했다. 또한 API 연동 문제, Revision 재요청, 수량 정보 유지 문제를 해결하는 데 도움을 줬다. 해당 클라이언트 체크포인트에서 JVM 테스트 95개와 실제 기기에서 실행한 레시피 UI 테스트 7개가 통과했다([작업 기록](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/a3166e8/docs/ai-collaboration/iteration-3/hyeokjun-ui-prompts-2026-11-03.md)).

- 오프라인 이미지 도구 테스트: Codex는 Pixabay 테스트를 설정, 캐시, 검색, 모델, 시트, 이미지 처리, 에셋 매핑의 7개 모듈로 분리했다. HTTP 요청과 대기 시간을 모킹해 네트워크 연결 없이 재시도 및 API 할당량 관련 동작을 테스트할 수 있도록 했다. 오류 수정 후 도구 테스트 50개가 통과했다([f02c996](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/f02c996)).

- 연구 및 평가: Claude Code는 재혁의 다중 프레임 재료 인식과 레시피 수정 기능 구현, 고정된 실험 사례 구성, 검증기 및 비교 기준 정의를 지원했다. 이를 통해 개선된 결과와 기준을 충족하지 못한 사례를 비교했다([Revision 평가](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/41b2b7c/research/experiments/revision_input/README.md)).

## 4. 오류·환각

- 수정 금지 테스트 파일 변경: Codex는 기존 테스트 파일을 보존해야 한다는 통합 정책에도 불구하고 혁준의 `FridgeInventoryTest.kt`와 아윤의 `server/tests/test_main.py`에 테스트를 추가했다. 정책 검사에서 문제가 발견됐으며, 기존 파일을 복구하고 새로운 테스트를 별도 모듈로 이동했다([9b0ce06](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/9b0ce06), [69bfa66](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/69bfa66)).

- 잘못된 API 사용 및 색상 대비 문제: Codex가 존재하지 않는 `DpRect.center`를 사용한 문제가 컴파일 과정에서 발견됐다. 이후 영역의 경계값 평균을 이용하도록 테스트를 수정했다. 또한 AI 코드 검토와 렌더링 기반 회귀 검사에서 버튼 색상 조합의 대비가 2.5435:1에 불과한 문제가 발견돼, 의미에 맞는 색상 조합으로 수정했다([클라이언트 작업 기록](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/a3166e8/docs/ai-collaboration/iteration-3/hyeokjun-ui-prompts-2026-11-03.md)).

- 테스트 환경 설정 오류: AI가 생성한 테스트에서 이미 존재하는 `tmp_path` 디렉터리에 다시 `mkdir`을 호출해 첫 실행이 실패했다. 중복 호출을 제거한 뒤 테스트가 통과했다.

이러한 오류는 추가 수정과 테스트 재실행을 필요로 했으며, 정확한 수정 시간은 기록되지 않았다.

## 5. 수정한 프롬프트

혁준은 11월 2일 냉장고 재료 정렬 기능의 요구사항을 구체화했다.

- 수정 전: “냉장고 섹션에서 각 식재료별 아이콘 반영이랑, 각 분류별 식재료 정렬 및 가나다순 정렬이 가능하게 해줘.”

- 수정 후: “총 정렬은 3가지. 추가순(식재료를 추가한 순서대로 정렬), 가나다순, 분류순.”

- 수정 이유 및 결과: 세 가지 정렬 방식과 추가순의 기준을 명시해 요구사항의 모호함을 줄였다. Codex는 기본 재료 선택을 변경하고 저장소에서 다시 불러온 뒤에도 기존 재료의 추가 순서가 유지되는지 확인하는 회귀 테스트를 추가했다([FridgeAddedOrderTest.kt](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/a3166e8/android/app/src/test/java/com/example/mylittlechef/data/local/FridgeAddedOrderTest.kt)).

## 6. 사람이 직접 수정한 것과 이유

혁준은 AI 구현 이후 자동완성 관련 오류를 수정하고 코드를 조정했다. 또한 실제 Android 기기에서 레이아웃과 레시피 요청 동작을 확인한 뒤 메뉴 위치를 변경하도록 요청했다.

수정 금지 테스트 파일 변경, 색상 대비, `DpRect.center` 문제는 앞서 기술한 대로 Codex를 활용해 수정했다.

**다음 Iteration:** AI에 구현을 요청하기 전에 수정 금지 파일, API 계약 및 기대 동작을 명시하고, 생성된 UI를 실제 기기에서 검증하며, 수정 주체와 이유를 기록하자.
