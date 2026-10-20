# My Little Chef — 설계 문서

**Team 15 · Iteration 2 구현 후보 · 2026-10-20 · v0.4**

**언어:** [[English|Design-Documentation]] · [[한국어|Design-Documentation-ko]]

## 개정 이력

| 버전 | 날짜 | 주요 변경 |
| --- | --- | --- |
| 0.1 | 2026-09-30 | 초기 설계 |
| 0.2 | 2026-10-07 | Android·DB와 피드백 반영 |
| 0.3 | 2026-10-09 | 구조·모델·제안 인터페이스 정리 |
| 0.4 | 2026-10-20 | 실제 통합·catalog·AI 상태·배포 경계 반영; 한영 설명 기준 일치 |

## 1. 시스템 구조

![통합 구조](images/architecture-iter2.svg)

현재 검증 환경은 USB Android 기기와 노트북 FastAPI이며 `adb reverse`로 localhost8000을 연결한다. Android는 Kotlin/Compose/CameraX/ViewModel/Retrofit/OkHttp/Gson과 기존 DataStore repository를 사용한다. 서버는 uv/FastAPI/Pydantic/SQLModel/SQLite/google-genai와 기존 filtering/revision 모듈을 사용한다. minSdk26/target36/compile37과 Java11 소스 호환을 유지한다. 진입 JDK21, Gradle daemon criteria의 JDK25를 구분한다.

기존 작성자의 UI·domain·repository·알고리즘·테스트와 이력을 보존한다. 통합 코드는 ID 매핑/전송/표시 경계에 둔다. 기존 MyLittleChefApi도 유지하지만 앱 navigation은 새 RecipeSource를 주입하며 실패 시 옛 양념 정책으로 자동 전환하지 않는다.

## 2. 데이터와 인터페이스

![DB 관계](images/database-iter2.svg)

Recipe는 원본 metadata와 문자열 인분/시간, RecipeStep은 순서·설명·팁을 보존한다. RecipeIngredient는 반복 ingredient ID와 원본 양·분류·이름을 보존한다. 도구/알레르기 관계는 비어 있다. DataStore는 재료 이름·프로필·온보딩·즐겨찾기 ID를 저장하며, 재료 이름은 활성 서버 catalog에서 ID로 해석한다.

신형 비공개 데이터는 레시피537·단계2870·재료560·연결5933개다. 구형701재료 catalog와 ID가 호환되지 않으며204는 옛 된장/새 물이다. 새 importer/schema는 출처/단계 이미지 URL 필드를 제공하지 않는다. 데이터 재배포 권한은 확인되지 않았고 개인 CSV/DB는 코드에 포함하지 않는다. 서버는 가져온 DB를 읽기 전용으로 사용한다.

[[API Reference|API-Reference-ko]]에 사진 분석·catalog·통합 추천·원본 복원의 사용 순서와 공통 명세를 연결했다. 정확한 trim/대소문자 무시 일치 후 달걀→계란 fallback만 사용한다. 미상/모호한 이름은 임의 ID를 만들지 않는다. 클라이언트는 X-Ingredient-Catalog를 보내며 변경 시409로 revision 전에 거절한다. 해시는 ID 차이를 감지할 뿐 데이터 출처·schema 완전성·조리 안전을 증명하지 않는다.

## 3. 알고리즘과 AI

일반 재료2개 이상 또는 주재료1개 이상 일치하는 후보를 선택한다. 물과 해석된 양념은 filtering 집계에서 제외하며, 보유한다고 가정하는 것은 물뿐이다. 옛10양념 정책/서버 synonym 정책을 새 추천에 자동 추가하지 않는다. 기본 정렬은 부족 수 오름차순·일치 수 내림차순·ID 순서이며 기존 다른 정렬도 filtering 집계에 맞춰 사용한다. 전체 부족 목록은 별도다.

Vision mock은 이미지 해시로 기록된 응답을 고른다. 실제 Gemini 인식과 다르다. 클라이언트는 사진 최대 변2048px을 적용하고 일부 EXIF는 보존하되 GPS는 제거한다. 샘플 token 관찰을 모든 사진의 일정 비용으로 일반화하지 않는다.

Revision은 기존 provider/prompt/schema와 제한된 순차 계획을 유지한다. Gemini는 기존 adapter의 호환 endpoint로 설정 가능하다. 기본 mock revision은 명시적인 거절이다. revised/refused/failed/not_attempted와 개별/공유 실패를 HTTP200 안에서도 구분한다. 형식 검증은 의미 보정·알레르기·조리 안전 검증이 아니다.

## 4. 상태·동시성·표시

새 전송은 read210초/call240초로 기본3건의 순차60초 호출과 전송 여유를 수용하고 자동 재시도는 끈다. 새로고침은 이전 coroutine을 취소하고 취소를 다시 전달하며 generation guard로 옛 결과 덮어쓰기를 막는다. 이미 시작한 서버/provider 동기 작업 중단은 보장하지 않는다.

로딩·빈 결과·미매핑·네트워크/서버 오류를 구분하고 재시도를 제공한다. 원본 양·인분·단계·팁과 AI 제안을 분리한다. 즐겨찾기는 AI 호출 없이 원본을 복원하며 이전 AI 제안을 재시작 후 유지한다고 약속하지 않는다.

## 5. 결정과 현재 한계

Client-server는 키를 APK 밖에 두고 provider 교체를 가능하게 한다. 버전별 ID 매핑은 이름 중심 repository와 기존 작성자 인터페이스/테스트를 유지하면서 catalog 혼용을 막는다. 원본/제안 표시를 분리해 원본이 조용히 바뀌지 않도록 한다.

도구/알레르기 필터·권위 있는1인분 환산·출처 URL은 미완성이다. 외부 DB를 제공한 독립 runtime 실행은 검증했지만 cloud/beta 배포는 수행하지 않았다. [[테스트 문서|Testing-Documentation-ko]]에서 실제 결과와 한계를 확인한다.

## 소스와 배포 경계

Gradle root는 `android/`이며 두 API client는 BuildConfig.SERVER_BASE_URL을 사용한다. `-PserverBaseUrl=https://your-api.example/`처럼 끝의 slash가 필요하며 기본은 USB localhost다. 제품 구현은 `server/`, 기능 탐색은 `research/`, 자동 Python 테스트는 `server/tests/`, 명시적 실제 AI check는 자동 수집하지 않는 `tests/manual/`에 둔다. 채택된 기능은 제품 코드와 회귀 테스트로 옮긴다.

의존 원본은 `server/pyproject.toml`과 `uv.lock`이다. python-dotenv는 실험 CLI/명시적 live checker의 개발 의존이다. package_server.py는48개 추적 runtime 파일·필수 vision mock·의존/설정 안내를 선택하고 소스/파일 해시를 기록한다. tests/research/키/recipe 데이터는 제외한다. 압축 해제 후 `uv sync --locked --no-dev`로 설치하고 호환 DB를 별도로 공급한다. Docker/nginx/cloud provision을 포함한 패키지가 아니다.

## 구현 기준

[PR11](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/11)의 feature commit `236a6055e87f472056b6976ff2fdf987a03431b2` 기준이며 main 미병합이다. [[Research Records|Research-Records]]의 과거 연구와 현재 채택된 설계를 구분한다.
