# Iteration 5 Prompt Log — Contributor Wording

Selected inputs from four contributor records, quoted in the original Korean. Dates are shown where supplied.

[[Team report|AI-Collaboration-Report-Iteration-5]] · [[팀 보고서|AI-Collaboration-Report-Iteration-5-ko]] · [[Individual contribution records|AI-Collaboration-Report-Iteration-5-Individual-Records]]

## Soohyun An

### November 20 · Checking the revision runner

> 성공한 revision의 fixture 검토해

> 다음 네 가지 오류만 최소 변경으로 수정해.
>
> - 429 응답 횟수와 실제 retry 횟수 구분
> - reference validity 독립 집계
> - 비용·토큰 집계에서 N/A와 missing 구분 및 확인된 소계 보존
> - selected_completed_attempt 유효성 검증
>   각각 별도 변경 단위로 처리해.

### November 25 · Narrowing the measurement scope

> 음 offline recovery는 좀 과한 것 같고 measurement도 attempt/샘플 위주로, 핵심적인 걸 재는 게 좋을 것 같아

## Hyeokjun Kweon

### November 24 · Testing the recommendation flow

> 특히 실제 추천 화면에서 추가→완료 안내→실행 취소가 연결되는지 확인하고, 독립 컴포넌트 검사만으로 전체 흐름이 검증됐다고 판단하지 마.

### Refining the recipe refresh behavior

Earlier instruction from the contributor's revision record.

> 기존 목록이 있는 상태에서 다시 요청한다면 가능한 범위에서 목록을 유지하면서 진행 상태를 보여줘.

Updated instruction on November 25 after reviewing the screen.

> 레시피 새로고침을 할 때, 목록이 아예 다 안 보이게 해줘(즉 처음에 레시피를 찾고 있어요 상태처럼 만들어줘. 지금은 새로고침 시 뒷배경에 기존 레시피가 여전히 보여서)

## Ahyoon Choi

### November 29 · Compose previews and theme fixes

> 일단 온보딩 각 스텝, 냉장고 기본, 레시피 기본, 내 정보 기본 화면 각각 프리뷰 코드 만들어

> 냉장고 탭에서 '관리' 버튼 텍스트가 다크 모드에서 여전히 검은색인 문제 해결해

> 라이트모드 다크모드 설정하는 드롭 다운 팝업도 이전 드롭 다운 팝업과 동일한 규격으로 수정해

## Jaehyuk Choi

### November 26 · Deciding what to measure and who would read the plan

> ㄱㄱ. telemetry는 뭐 등록할건지? crash하고 latency 등 말고 또 뭐있지?

> beta plan이라는게 sdpp 관계자들이 읽는건지 아니면 beta 유저가 읽는건지?

### December 4 · Adding a clean-checkout execution check

> 최신본으로 git clone해서 무결성있게 동작하는지 확인해보고
