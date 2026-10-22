# My Little Chef — 테스트 문서

**언어:** [[English|Testing-Documentation]] · [[한국어|Testing-Documentation-ko]]

**Team 15 · Iteration 3 후보 · 2026-10-22 · v0.3**

## 개정 이력

| 버전 | 날짜 | 변경 |
| --- | --- | --- |
| 0.1–0.2 | 2026-10-20 | Iteration 2 방법·목표·통합 실측과 향후 평가 계획 |
| 0.3 | 2026-10-22 | 팀원 앱 동작 복원, PostgreSQL/OpenRouter/배포 검증, 현행·과거 결과 구분 |

## 1. 범위·책임·일정

현재 후보는 [1962267](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/19622674c5f0bef9fa14ae57cf98386f94a95293), main 대상 [PR #12](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/12)이며 PR은 열려 있다. 이 후보를 Oracle ARM 개발 서버에 배포했다. PR 병합에 따른 main 자동 배포는 아직 실행하지 않았다.

권혁준의 `88d3380`과 그 조상 `1edadc0`·`546c3a7`의 저장/정렬 동작, 안수현의 `89fc8ba` 서버 필터링/수정 구현을 유지한다. 앱은 원래 이름 기반 `POST /recipes/recommend`를 사용하며 기존 서버 ID 기반 수정 API도 남아 있다. 추가했던 catalog/source API, 버전 헤더, 원본/AI 통합 화면과 서버 즐겨찾기 복원은 제거했으므로 현행 검증 항목으로 쓰지 않는다.

| 계획 항목 | 상태 |
| --- | --- |
| 계층별 테스트 유지 담당 | 팀 확인 대기 |
| Client 계층 수치 coverage 목표 | 사전 합의 목표 미확인·확정 대기 |
| Required check 강제 / hosted 기기 검사 주기 | 팀 결정 대기 |
| AI 평가 세트 동결·첫 결과 | Iteration 3 마감 대상·미완료 |
| 최소5개 UAT 스토리·절차 동결 | Iteration 3 마감 대상·미완료 |
| UAT 수행·결과 | Iteration 4 예정 |
| Alpha/beta 평가 | Iteration 5 예정 |

작성 이력을 장기 유지 담당 합의로 대체하지 않는다. 과거 coverage 목표·실측은 4절에 보존하며 현재 결과에 맞춰 목표를 사후 설정하지 않는다.

## 2. 현행 단위·통합 검사

### 방법과 측정 범위

서버는 pytest/TestClient, 임시 SQLite, fake HTTP/provider transport와 폐기 가능한 PostgreSQL 17을 사용한다. Android JVM은 JUnit/Gson/coroutine test·임시 DataStore, 기기는 AndroidX/Compose를 사용한다. 일반 검증에는 유료 AI 호출이 없다.

CI는 PR 및 main/feature push에서 서버 lint/format·보호 참조 검사·pytest/coverage, Android lint/JVM/coverage/APK, native ARM 테스트·이미지 import를 실행한다. 기기 검사는 로컬이다. PostgreSQL 통합 검사는 CI server job에서 실행하며 로컬에 TEST_DATABASE_URL이 없으면 skip한다.

서버 coverage 분모는 `app`, `recipe_filtering`, `recipe_revision`이다. 연구 runner·DB importer·script·테스트 지원 코드는 이 분모 밖이지만 해당 회귀 검사는 실행한다. JVM coverage는 UI 수용성 측정이 아니다. 연구 도구는 서버 핵심을 재사용하고 runtime image에 포함하지 않는다. 기존 contributor 테스트28개와 보호 요구사항의 기록된 해시는 그대로 유지했다.

### 결과 — 후보1962267, 2026-10-22

| 검사 | 결과 |
| --- | --- |
| Push CI | [39695064797](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/39695064797): server/Android/ARM 성공 |
| PR CI | [39695070254](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/39695070254): server/Android/ARM 성공 |
| PostgreSQL 포함 Python | 193 tests +106 subtests 통과 |
| PostgreSQL 없는 로컬 Python | 192 통과·1 skip +106 subtests; skip 항목은 별도 임시 PostgreSQL 17에서 통과 |
| Android JVM | 23개 통과; lint·debug/cloudTest APK 빌드 성공 |
| S22 / Android14 / API34 | 7개 통과·opt-in 유료 cloud 검사1개 skip; 실패/오류0 |
| 기존 구현 보존 | 테스트28개와 보호 요구사항 해시 불변 |
| 개발 서버 배포 후보 | /health·/ready 200, 이름 API 추천 응답, 제거한 catalog/source 404 |

기기7개는 upload 전처리3개, 정렬 메뉴3개, mock 사진→확인한 이름→기존 추천/상세1개다. `.cloudtest` 격리 패키지를 사용해 원래 앱·데이터를 보존했다. 유료 cloud 검사는 skip했으므로 이 후보의 새로운 live 모델 품질 결과는 없다.

### 현행 coverage 실측

Push CI [39695064797](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/39695064797)의 `server-reports` Cobertura XML과 `android-reports` JaCoCo HTML에서 확인했다. Android는 instruction 비율 열이 아닌 line counter로 계산했다.

| 현재 범위 | 실측 |
| --- | --- |
| 서버 runtime lines | 851/871 = 97.70% |
| 서버 runtime branches | 200/218 = 91.74% |
| 서버 lines+branches 결합 | 1051/1089 = 96.51% |
| Android JVM 전체 lines | 218/2495 = 8.74% |
| Android domain lines | 39/40 = 97.50% |
| Android local repository lines | 48/52 = 92.31% |
| Android ViewModel lines | 77/87 = 88.51% |

앱 복원·인프라 추가로 분모가 바뀌었으므로 4절과의 차이만으로 품질 회귀를 단정하지 않는다. 이 결과에서 client 수치 목표를 새로 만들지 않는다. CI JUnit의 성공 기록299개는193 tests+106 subtests다.

현재 CI 보고서(1962267). coverage.py의 결합 표시97%는 반올림 값이며, Android JaCoCo의 instruction 비율은 위 line 비율과 다르다.

![Current server coverage](images/coverage-server-iter3.png)

![Current Android JVM coverage](images/coverage-android-iter3.png)

### 실행 시나리오 연결

| 동작 | 현행 근거 |
| --- | --- |
| 사진 크기·방향·GPS 전처리, 잘못된 입력 | 기존 UploadImageTest·UploadImageSizeTest·vision tests |
| 확인한 이름→기존 이름 API→상세 표시 | IntegratedBackendFlowTest, server tests/recipes/test_app_flow.py |
| 냉장고·프로필·즐겨찾기 ID 저장, 정렬·ViewModel 연결 | 기존 repository/domain/ViewModel tests·RepositoryReopenTest; 원래 즐겨찾기 동작 유지 |
| 서버 ID 필터링·수정 상태·오류 scope | 기존 recipes·experiments/revision tests |
| PostgreSQL init·재초기화 거절·reset·rollback·readiness | test_cloud.py와 폐기 가능한 PostgreSQL |
| 데이터 교체 전후 snapshot | test_cloud.py의 REPEATABLE READ 검사 |
| OpenRouter payload·정제된 오류 | test_cloud.py fake transport와 기존 revision adapter tests |
| 로컬 launcher·격리 앱 endpoint/install 연결 | 실제 shell/importer와 fake 도구를 쓰는 test_demo_launcher.py·test_demo_endpoint.py |
| APK 선택·격리 패키지·설치 명령 | fake 플랫폼 도구를 쓰는 test_android_install.py |

플랫폼 도구 대역 검사는 실제 휴대폰을 조작하지 않는다. 위 S22 결과가 별도 기기 근거다. 과거 reset/rollback·live provider probe는 당시 revision의 기록이다. 이번 후보 배포는 readiness와 기존 API 동작을 확인했으며 운영 dataset reset이나 유료 AI 호출을 새로 수행하지 않았다.

### 저장소 루트에서 재현

uv/Python>=3.12, 진입 JDK21, Android SDK37과 기존 JDK25 daemon criteria가 필요하다. 기기/backend flow에는 호환 비공개 DB가 필요하다.

```sh
(cd server && uv sync --locked)
uv run --project server --locked pre-commit run --all-files
(cd server && uv run --locked pytest --cov --cov-report=term-missing --cov-report=xml --cov-report=html --junitxml=test-results.xml)
(cd android && sh ./gradlew lintDebug testDebugUnitTest createDebugUnitTestCoverageReport assembleDebug assembleCloudTest)
# 별도 mock backend·호환 DB·adb reverse tcp:8000 tcp:8000 준비 후:
(cd android && sh ./gradlew -PcloudDeviceTest -PserverBaseUrl=http://127.0.0.1:8000/ -Pandroid.testInstrumentationRunnerArguments.notClass=com.example.mylittlechef.ExampleInstrumentedTest connectedCloudTestAndroidTest)
```

TEST_DATABASE_URL에는 폐기 가능한 DB만 사용한다. 통합 fixture가 recipe 표를 재생성한다. 원래 패키지명을 검사하는 기존 ExampleInstrumentedTest만 격리 패키지에서 제외한다. Opt-in 유료 검사는 명시적으로 켜지 않으면 skip한다. [현재 README](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/1962267/README.md)와 [배포 방법](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/1962267/deploy/README.md)을 따른다.

## 3. AI 평가·수용성 평가·beta

### AI 모듈 — Iteration 3

정식 평가는 미완료다. 최소30개 case, reference/판정법과 threshold를 결과 측정 전에 동결하고 모델/설정/prompt/source 버전, 첫 실측과 지표별 실패 분석을 기록해야 한다. Iteration 3 마감 대상이며 탐색 표본·mock 회귀·live 성공1건으로 대체하지 않는다. 과거 상세 연구는 [[Research Records|Research-Records]]에 연결한다.

Vision mock은 기록 후보 replay, revision mock은 표시된 거절이다. 구조 parsing 성공은 재료 준수·수정 의미·조리/알레르기 안전 검증이 아니다. 현재 기기 결과로 AI 정확도를 주장하지 않는다.

### 수용성 평가 — Iteration 3 계획 / Iteration 4 결과

계획은 미완료다. Iteration 3 마감까지 최소5개 사용자 스토리, 수용 시나리오, tester 절차와 UAT 방법을 선택·동결해야 한다. 원래 요구사항을 기준으로 사용한다. 독립 UAT 결과는 없다. 사용자 flow 촬영·기존 프로필 수동 데모·mock 기기 검사는 통합 검증이며 독립 UAT가 아니다.

### Alpha/beta — Iteration 5

Alpha 평가·우선순위 수정·외부 beta 기간/참가자/telemetry/정성 피드백은 Iteration 5 작업이다. 완료된 연구를 주장하지 않으며 수행 시 tested release·날짜·참가자·결과·issue/수정 링크를 기록한다. 개발 cloud 배포는 이미 되어 있지만 배포 자체가 beta 평가를 충족하지 않는다.

<details>
<summary>과거 Iteration2 결과와 coverage 이미지</summary>

## 4. 과거 Iteration 2 통합 결과 — 236a605, 2026-10-20

아래는 이후 제거한 기능·테스트를 포함하는 과거 구현의 측정이다. 복원한 현재 앱의 결과가 아니다. 측정 당시 PR11은 열려 있었고 이후 병합됐다. 현재 열린 후보는 PR12다.

| 과거 범위 | 기록된 목표 | 실측 |
| --- | --- | --- |
| Vision/API | 기존 초안90% | statement/branch 결합98.37% |
| Server wiring | 기존 초안60% | 결합93.59% |
| Runtime app/filtering/revision | 개인 통합 계획80% | 결합98%;932/944 lines(98.73%);187/198 branches(94.44%) |
| Android 전체 JVM | 사전 합의 수치 미확인 | line13.66%;34 tests |
| Android domain/local repositories | 사전 합의 수치 미확인 | line97.50%/92.31% |
| Recipe adapter/ViewModels | 사전 합의 수치 미확인 | line81.74%/87.69% |
| 연결 기기 | 핵심 scenario 결과 | 10개 통과 |

![Iteration 2 서버 coverage](images/coverage-server-integrated.png)

![Iteration 2 Android coverage](images/coverage-android-integrated.png)

Fresh clone236a605는 이전 설정/DB/APK를 복사하지 않고 새 환경·DB·APK를 만들었으며 도구/의존 cache는 재사용했다. 서버181+106 subtests, JVM34, 기기10개가 실패/오류/skip 없이 통과했다. Lint/assemble 통과, cache 비활성화 상태87 tasks 중49 executed/38 up-to-date였다. 두 번째 작업공간 반복 검증은 서버/Android/runtime만 실행하고 기기는 조작하지 않았다.

[과거 CI39295503207](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/39295503207)의 두 job이 성공했다. JUnit287개 성공 기록은181 tests+106 subtests다. Runtime48파일 해시는 로컬 artifact와 일치했고 manifest checkout은 feature가 아닌 test-merge6e47a214였다.

과거 시나리오에는 catalog 매핑/버전·서버 즐겨찾기 복원·옛 응답 차단·원본/AI 토글이 포함됐다(RecipeContractTest, RecipeFlowTest, RecipeDetailFlowTest, test_catalog_flow.py). 이 추가 기능·테스트는 현행이 아니다. 당시 같은 빌드 수동 flow는 기존 프로필을 사용하고 원래 DataStore를 복원했으며 신규 사용자 UAT가 아니었다.

이전999c79a의 importer 경로 누락 실패는8ed22b3에서 명시적 경로와 launcher 회귀로 수정했다. 새 UI assertion의 정확 텍스트 일치 문제도 수정 후 재검증했다. Contributor 테스트는 보존했다. 당시 Starlette/httpx·SQLite ResourceWarning·DataStore JVM Unsafe 경고가 남았으며 최종 fresh 서버는40 warnings였다. Mock/fresh/CI 유료 호출은0이고 과거 live smoke는 의미·식품 안전 검증이 아니었다.

</details>
