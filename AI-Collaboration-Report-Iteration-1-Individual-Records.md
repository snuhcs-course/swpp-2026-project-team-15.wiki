# Iteration 1 — Individual Contribution Records

[[Team report|AI-Collaboration-Report-Iteration-1]] · [[팀 보고서|AI-Collaboration-Report-Iteration-1-ko]] · [[Contributor input prompts|AI-Collaboration-Report-Iteration-1-Prompt-Log]]

These are the contributors’ supplied Iteration 1 records, consolidated from the former code-repository documents. They describe work and uncertainties at that historical checkpoint, not the current integrated implementation. Authorship, dates, reported estimates and unverified boundaries are retained. Prompt sections use the shared Wiki prompt log to avoid maintaining two copies. No complete interaction-history coverage is asserted.

## Ahyoon Choi

Tools used: Claude (claude.ai 채팅, 모델: Sonnet 5.5)

### 1. Where AI Was Used

- **AI가 초안 작성 후 작업자가 가져와 수정**
  - 네비게이션: `navigation/Routes.kt`, `AppNavHost.kt`, `MainScreen.kt` (하단 탭, 탭용 NavHost, 레시피 중첩 그래프)
  - 온보딩: `ui/onboarding/OnboardingScreen.kt` (단계 전환, 진행 바, 뒤로가기/건너뛰기/다음)
  - 냉장고 탭: `ui/fridge/FridgeScreen.kt`, `components/FridgeShelves.kt`, `IngredientItem.kt`, `model/Ingredient.kt`
  - 재료 추가 흐름: `ui/fridge/add/CaptureScreen.kt`, `CameraPreview.kt`(CameraX), `AnalyzeScreen.kt`, `ManualAddScreen.kt`, `components/AddFlowLayout.kt`, `EditableIngredientList.kt`, `IngredientRow.kt`, `ui/components/DashedButton.kt`
  - `ui/components/AppText.kt`: AI의 `<hl>` 태그 파싱 구조 → 작업자가 `<color=#RRGGBB>`로 변경
- **AI는 리뷰/조언만**: `ui/recipe/RecipeScreen.kt`, `RecipeDetailScreen.kt`(작업자가 직접 작성), 폴더/패키지 구조, Screen/ViewModel 분리, Figma → Compose 변환 방법
- **AI 미사용**: `UserViewModel`, `FridgeViewModel`, `Preset`/`Recipe` 모델, 테마 색상, 버튼 컴포넌트(`NormalButton` 등)

### 2. Input prompts

See [[the contributor input prompt log|AI-Collaboration-Report-Iteration-1-Prompt-Log]].

### 3. What AI Did Well

- **Figma 스크린샷 분해**: 6개 프레임을 4개 화면으로 정리하고(분석 중/실패/성공은 한 화면의 3가지 상태), 겹치는 부품을 찾아냈다. 이 분석을 바탕으로 재료 추가 흐름 전체를 만들었다. 절약 시간 약 3시간.
- **재사용 설계**: `EditableIngredientList`와 `IngredientEditorState`로 분석 성공 화면과 직접 입력 화면이 같은 목록 UI를 공유해 중복을 없앴다.
- **후속 요청 반영**: "냉장고 카드가 재료 수에 따라 세로로 길어져야 한다"는 요청에 카드를 스크롤 컨테이너 안으로 옮기고 `heightIn(min = …)`로 해결했다.
- **실행 전 버그 발견**: `AppText.kt`의 `Color(….toULong())` 오류와 Recipe 코드의 컴파일 에러(`onRecipeCardClick` 미선언), 레이아웃 문제(`weight`, `clip` 순서)를 리뷰에서 지적했다.

### 4. Hallucinations / Errors

- **저장 불가능한 타입**: 온보딩 초안이 `rememberSaveable`에 `Set<String>`을 써서 화면 회전 시 크래시 위험이 있었고, `statusBarsPadding` import도 빠져 있었다. AI가 다음 답변에서 스스로 정정했다.
- **의존성 호환 미확인**: CameraX, Coil, lifecycle 버전 추가를 안내한 뒤 `kotlin-stdlib 2.4.0`과 컴파일러 2.2의 메타데이터 불일치로 빌드가 깨졌다(원인 라이브러리는 추정). Gradle 빌드에서 발견했고 Kotlin을 2.4.0으로 올려 해결.
- **추측성 진단**: `NavigationBarItem` unresolved와 `ComposableFunction0` 에러에서 원인 후보를 나열했을 뿐 확정하지 못했다.
- **검증되지 않은 코드**: AI는 빌드해 보지 못했고, 테마 이름(`MyLittleChefTheme`), 아이콘 리소스(`ic_gallery` 등), `UserViewModel`/`Recipe.id` 타입을 가정해서 작성했다.

### 5. Prompt Revisions

- **Before**: "텍스트 중간의 특정 글자에만 색이 넣고 싶으면 어떻게 해" → "…'특정 부분만 색이 다른 텍스트'가 파라미터로 들어가서 반영될 수 있게 해줘" (`highlights` 목록 파라미터 방식)
- **After**: "그냥 텍스트에 태그로 받아서 AppText가 파싱하는 방식이면 안되냐"
- **Why it worked**: 강조 위치를 문장 안에 직접 표시하니 같은 단어가 반복될 때의 모호함이 사라졌고, 문장을 앞/뒤로 쪼개지 않아도 됐다.
- **보조 사례**: "진짜 그게 최선?"이라는 짧은 반문이 단일 답변을 방식별 비교(직접 작성/플러그인/AI 생성)로 바꿨다.

### 6. Manual Fixes and Why

- **`AppText.kt`**: AI의 `<hl>` 방식 대신 `<color=#RRGGBB>` 태그로 직접 변경했다. 이유: 텍스트 파라미터에 색상 정보를 함께 넣을 수 있게 하기 위함. 이 과정에서 생긴 `Color(ULong)` 버그는 AI 리뷰로 발견했다.
- **Recipe 화면 전체**: `RecipeScreen.kt`, `RecipeDetailScreen.kt`를 직접 작성했다. 이유: 토큰 부족.
- **버튼 컴포넌트와 ViewModel**: 직접 작성했다. 이유: 토큰 부족.
- **AI 초안의 임시 값**(색상, 간격, 크기): Figma 값으로 직접 교체.

### 7. Takeaway for Iteration 2

- 의존성은 한 번에 하나씩 추가하고, Kotlin/AGP 호환을 확인한 뒤 Sync한다.
- ViewModel과 모델 파일을 먼저 붙여넣고 연결 코드를 요청한다.

## Hyeokjun Kweon

**도구:** Codex 대화 및 프레젠테이션 제작 도구. 당시 개별 대화의 정확한 모델 표기는 확인 필요.
**범위:** PM 인수인계, TA 발표 준비, 문서의 Mermaid 시각화 및 제출 문서 Markdown 작성 보조. 아래는 담당 작업과 실제 산출물 중심의 기록이다.

### 1. AI를 사용한 곳과 사용하지 않은 곳

- **PM 인수인계:** PM 교체 시 확인할 일정표, 브랜치, Wiki, TA 피드백, 미결정 사항을 정리하는 초안과 문서 구조에 Codex를 사용했다. 최종 산출물은 `docs/pm-handoff.md` (historical PM handoff artifact), [PR #1](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/1)이다. 실제 일정·담당자·의사결정의 출처는 팀 논의와 일정표다.
- **발표 준비:** TA 미팅용 영어 슬라이드 초안, 구성, 한국어 대본 및 예상 질문을 만드는 데 AI를 사용했다. 기술 선택을 확정된 것처럼 말하지 않도록 표현을 여러 번 수정했다. 최종 PPT의 선택·편집은 PM이 했다. 로컬 발표 파일: `output/presentations/My_Little_Chef_TA_Meeting_Green_Design_Final.pptx`.
- **시각화:** ReqSpec의 사용자 흐름과 Design의 현재/제안 아키텍처 및 ER 관계를 Mermaid 코드로 나타내는 데 AI를 사용했다. [PR #2의 영문 문서](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/2)에 Mermaid 원문이 있다. PM은 도표가 실제 구현과 제안을 혼동하지 않도록 검토하고, Word/PDF 삽입용 캡처는 직접 처리하기로 했다.
- **제출 문서 작성 보조:** 10월 9일 ReqSpec·Design Markdown의 문장 구성과 영문·국문 정리에 Codex가 실제로 관여했다. 기능 범위·날짜·구현 여부에 관한 최종 판단은 팀과 PM의 몫이다. 이 항목은 일정표의 별도 구현 작업과 구별한다.
- **AI 미사용:** 기존 `P` 작업의 책임 배분, 추가 `A` 작업의 생성, 일정표의 완료 범위와 시간 확정은 팀원들과 직접 논의해 PM이 결정했다. 일정표의 작업별 `AGENT HOURS`를 PM 개인의 AI 사용량으로 해석하지 않는다. 서버·Android·레시피 DB 코드도 PM이 AI로 작성했다고 주장하지 않는다.

### 2. Input prompts

See [[the contributor input prompt log|AI-Collaboration-Report-Iteration-1-Prompt-Log]].

### 3. 잘된 점

- PM 인수인계 문서가 [커밋 `80fec41`](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/80fec41)에 포함되어 다음 PM이 확인할 파일, 결정 로그, 미완료 항목을 한곳에서 찾을 수 있게 됐다. 절약 시간은 측정하지 않았다.
- 발표 자료에서 백엔드, 재고 저장, 인식 방식의 장단점을 비교하고, 결정되지 않은 선택을 후보로 표현하도록 수정하는 데 도움이 됐다.
- Mermaid 도표는 앱 목업, 별도 SQLite DB, 미래 서버 연동 사이의 경계를 짧게 보여줬다. 실제 구현 여부는 도표만으로 판단하지 않고 코드와 브랜치 상태를 확인했다.

### 4. 오류·부정확한 가정

- Codex가 처음 만든 ReqSpec·Design 개정 이력은 세 버전을 모두 10월 9일 작성으로 적었다. Git 업로드 날짜를 개인 작업의 시작 날짜로 잘못 가정한 것이다. PM이 기존 작성 시점을 알려주어 0.1은 9월 30일, 0.2는 10월 7일, 0.3은 10월 9일로 바로잡았다([수정 커밋 `9eff8d1`](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/9eff8d1)). 추가 확인과 문서 수정 시간이 들었으나 정확한 분 단위는 기록하지 않았다.
- 발표 초안에서 미확정 기술 선택이나 제안 기능을 단정적으로 읽을 위험이 있었다. PM이 문구를 다시 요청하고 최종 슬라이드를 직접 확인했다.

### 5. 프롬프트 수정 사례

- **이전:** “백엔드를 둘 중에 어떤 걸로 하는게 좋을까? 그리고 냉장고 재고도 서버나 기기에 두는 것에 대해서 너가 한 번 판단을 해서 장단을 알려주면 내가 선택을 해볼게.”
- **이후:** “제안 부분 없애고, 미확정 부분은 여러 가지를 고려하고 있다, 이런 식으로 표현하면 될 거 같아.”
- **효과:** 기술 비교 자체는 유지하면서, 팀이 아직 확정하지 않은 선택을 발표에서 확정안처럼 보이지 않게 했다. 위 두 문장은 각각 실제 프롬프트에서 인용했다.

### 6. 사람이 직접 고친 것과 이유

- PM은 일정표의 작업·담당자·추가 `A` 작업을 팀원들과 결정했다. AI의 추천을 일정표 결정의 출처로 삼지 않았다.
- 발표용 PPT의 최종 내용과 길이, 미확정 사항의 표현을 직접 판단했다. AI가 팀 합의나 구현 상태를 대신 확인할 수 없기 때문이다.
- Mermaid를 PDF용 그림으로 자동 변환하지 않고, 렌더링을 눈으로 확인한 뒤 PM이 캡처해 Word에 넣기로 했다.

### 7. 다음 Iteration에 적용할 점

AI가 문서나 발표의 구조를 빠르게 제시해도 작업 날짜, 팀 합의, 구현 상태는 원자료와 담당자에게 확인한다. PM의 AI 사용 기록과 팀원의 AI 사용 기록을 작업별로 분리한다.

## Jaehyuk Choi

PM에 따르면 재혁은 Iteration 1의 연구·AI 파이프라인 탐색에 **Codex**를 사용했다. 이 기록은 PM의 진술과 일정표·Git/Wiki 산출물을 구분해 정리한다. 코드나 Wiki만으로 AI가 작성한 범위까지 특정하지 않는다.

### 1. AI 사용 영역

- 일정표의 `A1`은 “Compare vision-to-recipe pipeline candidates using simulated ingredient mentions”이며 재혁이 Worker로 기록되어 있다. 완료일은 2026-10-02, `AGENT HOURS`는 1.0, 관련 커밋은 [`4ea64e3`](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/4ea64e3)이다.
- 해당 커밋에는 `research/benchmark_suite.py`, P0~P5 파이프라인, 연구용 레시피 집합과 결과 JSON이 포함된다. [연구 설계와 비교 Wiki](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Pipeline-Candidate-Comparative-Evaluation)는 재혁이 10월 2일에 게시했다(Wiki revision `297279a`).
- `P3`에는 재혁이 Worker로 참여했고, `P6`은 Incomplete, `P7`은 Hold다. 미완료·보류 작업을 완료된 AI 산출물로 설명하지 않는다.
- 정확한 Codex 모델 버전과 의도적으로 AI를 사용하지 않은 작업은 현재 자료에 기록되지 않았다.

### 2. Input prompts

See [[the contributor input prompt log|AI-Collaboration-Report-Iteration-1-Prompt-Log]].

### 3. AI가 잘한 일

연구 코드에는 비교 가능한 파이프라인 구조와 벤치마크 실행 절차가 있다. 위 프롬프트는 P0~P4 비교를 바탕으로 P5 구성안을 요청한 사례다. 코드 중 Codex 기여 부분이나 절약 시간은 산출물만으로 구분되지 않는다.

### 4. AI 오류·환각

연구 결과는 모의 재료 문자열을 사용하며 실제 냉장고 사진 인식 성능이 아니다. 이는 결과 해석의 한계이며, 재혁이 경험한 Codex 오류로 단정하지 않는다. 개별 AI 오류 사례는 현재 기록에 없다.

### 5. 수정한 프롬프트

원문 전후와 수정 이유가 현재 자료에 없어 실제 프롬프트 수정 사례를 적지 않는다.

### 6. 직접 고친 내용과 이유

직접 수정한 코드·문서·측정값과 Codex 초안의 경계는 현재 자료만으로 구분되지 않는다. 따라서 특정 코드를 사람이 고쳤다고 주장하지 않는다.

## Soohyun An

Tools used: Codex (GPT-6.1 Sol Medium, High)

### 1. Where AI was used

- Recipe DB: ER schema design and review, CSV preprocessing, SQL schema generation(`server/db/schema.sql`), Python script for importing CSV data into SQL tables(`import_recipes_.py`), README refinement(`README.md`)

### 2. Input prompts

See [[the contributor input prompt log|AI-Collaboration-Report-Iteration-1-Prompt-Log]].

### 3. What AI Did Well

- SQL and Python script generation: AI-generated SQL statements and a Python data import script executed successfully without manual code fixes.
- Schema refinement: Evaluated the compatibility of a new ingredient dataset wiht the existing schema and proposed modifications, including a candidate composite primary key for `RecipeIngredient`.

### 4. Hallucinations / Errors

- Incomplete ingredient name normalization: Preserved bracketed prefixes (e.g., [국물용 소금물] 소금) in `Ingredient.csv`, potentially cuasing identical ingredients to be treated as separate items. Caught during manual CSV inscpection. Fixed by normalizing ingredient names while preserving the original values in `RecipeIngredient.original_name`

### 5. Prompt Revisions

- No significant prompt revisions were made.

### 6. Manual Fixes and Why

- No manual code fixes were made in the AI-generated SQL schema or Python import script.
- Wrote the `Overview` section of the AI-generated Recipe Database Wiki draft manually because AI ommited the section entirely, since writing the short ection directly was faster than prompting AI and reviewing again.

### 7. Takeaway for Iteration 2

- For more complex tasks, use a specification-driven approach instead of relying solely on conversational prompts.
