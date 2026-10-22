# Iteration 2 — 통합 구현 기록

> 과거 기록 — 2026-10-20의236a605 통합 후보를 설명한다. 이후 팀원 원본 앱 동작으로 복원했으며, 여기의 카탈로그·AI 전환·원본 재조회는 현재 앱에 없다. 현재 흐름은 [[User-Flow-ko]], 구조는 [[Design-Documentation-ko]]를 따른다.

**언어:** [[English|Iteration-2-Implementation-Notes]] · [[한국어|Iteration-2-Implementation-Notes-ko]]

**Iteration 2 · Android/서버 통합 후보 · 2026-10-20**

## 연결된 기능

카메라/갤러리 → 미확정 후보 확인·수정 → 냉장고 이름 저장 → 버전별 ID 매핑 → 추천 → 원본과 AI 상태 확인으로 이어진다. 정렬·즐겨찾기와 재시작 후 원본 복원을 연결했다. 기존 UI/domain/repository/filtering/revision과 작성자 이력은 유지했다.

![입력·확인](images/wireframes-ingredients-iter2.svg)

![프로필·상세·즐겨찾기](images/wireframes-recipes-iter2.svg)

스케치는 현재 동작을 설명하며 새 AC나 독립적 UAT 결과가 아니다.

## ID와 API

정확한 trim/대소문자 무시 일치 후 달걀→계란 fallback을 사용한다. 미상·모호한 이름은 공개하고 임의 ID를 만들지 않는다. catalog version이 달라지면 AI revision 전에409가 반환된다. 구형701종과 현재560종의 ID는 호환되지 않는다(204: 된장/물). 새 정책은 물만 기본 보유로 가정한다.

[[API Reference|API-Reference-ko]]에서 사진 분석, catalog, 추천, 원본 조회, 옛 추천, health의6개 경로와 사용 순서·공통 명세를 확인한다.

## 요청 상태와 저장

원본 양/인분/단계/팁은 AI revised/refused/failed/not_attempted와 별도다. HTTP200 안에 거절·부분 실패가 있을 수 있다. 새 전송은 read210/call240초이고 자동 재시도를 끈다. 취소·generation guard로 이전 응답의 덮어쓰기를 막지만 서버에서 이미 진행 중인 동기 provider 작업 중단을 보장하지 않는다. 즐겨찾기 원본은 AI 없이 복원하며 이전 AI 제안은 저장하지 않는다.

## 구조와 실행물

`android/`가 Gradle root이며 제품 코드는 `server/`, 활성 탐색은 `research/`, 자동 Python 검증은 `server/tests/`에 둔다. 필수 mock JSON은 server/fixtures/vision, 합성 갤러리 사진은 fixtures/demo이며 runtime 압축물에서 제외한다.

package_server.py는48개 추적 runtime 파일과 소스/파일 해시 manifest를 만든다. 연구·테스트·키·recipe 데이터는 제외한다. 독립 no-dev 설치에서 외부 호환 DB를 제공해 health/catalog/recommendations를 확인했다. 두 Android API client는 BuildConfig.SERVER_BASE_URL을 공유하고 `-PserverBaseUrl=https://your-api.example/`에 끝 slash가 필요하다.

## 한계와 검증 기준

도구/알레르기 필터·권위 있는1인분 환산·출처 URL은 미완성이고 새로고침이 같은 후보를 반환할 수 있다. 구조적 AI 성공은 의미·조리 안전 검증이 아니다. mock은 실제 사진 인식 정확도 평가가 아니다. 개인 데이터는 재배포하지 않으며 cloud/beta 배포·독립 UAT를 주장하지 않는다.

기준은 PR11 / iteration-2-demo의 `236a6055e87f472056b6976ff2fdf987a03431b2`, main 미병합이다. [CI](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/39295503207)의 서버/Android가 통과했다. [[설계|Design-Documentation-ko]], [[테스트|Testing-Documentation-ko]]와 [실행 README](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/236a605/README.md)를 참고한다.
