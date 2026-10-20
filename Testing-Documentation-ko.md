# My Little Chef — 테스트 문서

**Team 15 · Iteration 2 구현 후보 · 2026-10-20 · v0.2**

**언어:** [[English|Testing-Documentation]] · [[한국어|Testing-Documentation-ko]]

## 개정 이력

| 버전 | 날짜 | 주요 변경 |
| --- | --- | --- |
| 0.1 | 2026-10-20 | 별도 테스트 문서·실제 통합 검증 결과 |
| 0.2 | 2026-10-20 | 책임/계획/결과와 향후 평가 구분; 같은 기준의 한국어 설명 |

## 1. 테스트 책임과 실행 시점

### 계획

대상은 Android와 서버의 Iteration2 feature 후보이며 병합된 main의 결과가 아니다. 계층별 테스트 유지 담당과 client 수치 목표는 팀 확인이 부족하다. 작성자 이력을 합의된 유지 담당으로 대체하거나 사후 목표를 만들지 않는다.

### 현재 실행과 남은 결정

CI는 PR/main push에서 서버와 Android 검사를 실행한다. 기기 검사는 로컬이다. required-check 강제·hosted UI 주기 실행·기능 작성자의 테스트 책임 정책은 이번 측정만으로 확정하지 않는다.

## 2. 단위·통합 테스트

### 계획

서버는 pytest/TestClient·임시 SQLite·mock provider·fake transport를, Android는 JUnit/Gson/coroutines-test·임시 DataStore를, 기기는 AndroidX/Compose를 사용한다. 일반 검증에서 외부 AI를 격리한다. 서버 coverage는 app/recipe_filtering/recipe_revision이며 연구 runner·importer utility·지원 코드·생성/platform/외부 의존은 runtime coverage에서 제외한다. 해당 회귀 테스트는 별도로 실행한다. 자동 Python 검증은 server/tests, 명시적 live checker는 자동 수집하지 않는 tests/manual이다.

기존 API/인식·Android 저장/정렬·filtering/revision 작성 이력을 보존하되 모든 통합 테스트의 장기 유지 담당이 합의됐다고 쓰지 않는다.

#### 재현

uv/Python>=3.12, 진입 JDK21, Android SDK37과 기존 daemon criteria의 JDK25가 필요하다. 사용 기기는 S22/Android14/API34다. 실제 통합 flow는 별도 비공개560재료 DB가 필요하며 문서에 재배포하지 않는다. 일반 검증은 양 provider mock·빈 key를 사용한다.

```sh
(cd server && uv sync --locked)
uv run --project server --locked pre-commit run --all-files
(cd server && uv run --locked pytest --cov --cov-report=term-missing --cov-report=xml --cov-report=html --junitxml=test-results.xml)
(cd android && sh ./gradlew --no-configuration-cache --no-build-cache lintDebug testDebugUnitTest createDebugUnitTestCoverageReport assembleDebug)
# README대로 호환 DB와 mock backend 및 adb reverse를 준비한 뒤:
(cd android && sh ./gradlew --no-configuration-cache --no-build-cache connectedDebugAndroidTest)
```

[실행 README](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/236a605/README.md)의 import/launcher와 mock/live 구분을 따른다.

### 결과 — 2026-10-20

#### 목표와 실제

기존 vision/API90%·wiring60%와 개인 통합80% 목표를 보존한다. client 수치는 제공된 과거 계획에 목표가 없어 결과에 맞춘 목표 달성을 주장하지 않는다. 전체 JVM line coverage는 UI 수용성을 측정하지 않는다.

| 범위 | 기록된 목표 | 실제 |
| --- | --- | --- |
| Vision/API | 90% 기존 초안 | statement/branch 결합98.37% |
| Server wiring | 60% 기존 초안 | 결합93.59% |
| Runtime 전체 | 80% 개인 통합 계획 | 결합98%;932/944 lines(98.73%);187/198 branches(94.44%) |
| Android 전체 JVM | 사전 수치 목표 미확인 | line13.66%;34 tests 통과 |
| Android domain/local repositories | 사전 수치 목표 미확인 | line97.50%/92.31% |
| Recipe adapter/ViewModels | 사전 수치 목표 미확인 | line81.74%/87.69% |
| 연결 기기 | 핵심 scenario 결과 | 10개 통과 |

![서버 coverage](images/coverage-server-integrated.png)

![Android JVM coverage](images/coverage-android-integrated.png)

GitHub fresh clone236a605에서 기존 설정/DB/APK를 복사하지 않고 새 환경·DB import·debug APK를 만들었다. 도구/의존 cache는 재사용했다. 서버181 tests+106 subtests, JVM34, 기기10개 통과, 실패/오류/skip0개다. Android lint/assemble도 통과했고87 tasks 중49 executed/38 up-to-date였으며 build/configuration cache를 끄고 실제 테스트 task를 실행했다.

두 번째 작업공간 fresh clone의 백그라운드 검증은 서버/pre-commit/Android lint/JVM/coverage/assemble 및 runtime smoke를 통과했다. 이 반복은 기기를 조작하지 않았으므로 기기10개를 새로 실행한 결과가 아니다.

[CI](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/39295503207)의 서버/Android 모두 성공했다. 내려받은 JUnit287개 성공 기록은181 tests+106 subtest records다. CI runtime48파일의 해시는 로컬 검증 압축물과 같으며, manifest의 checkout은 feature236a605가 아닌 GitHub test-merge6e47a214다.

#### 실행 근거와 요구 연결

| 동작 | 근거 |
| --- | --- |
| 후보→확인→catalog→추천→원본; US02/03/04/05 | test_catalog_flow.py, RecipeContractTest, IntegratedBackendFlowTest |
| 미상/중복/모호한 이름·catalog mismatch | resolver/mismatch/no-provider tests |
| 추가·제거·중복 제거·저장/재개방; US01/03/06 | 기존 repository tests, RepositoryReopenTest |
| 새로고침·정렬·오류·재시도·원본 복원; US04/06 | RecipeFlowTest; 원본 조회는 AI 호출 없음 |
| 취소·옛 응답 차단; NFR05/06 | deferred-response/generation-guard tests |
| 원본/제안 선택·거절·공유/개별 실패; US05/NFR03 | RecipeDetailFlowTest, 기존 revision tests |
| 사진 크기/EXIF·빈/오류 인식 | 기존 upload/provider/router tests |
| launcher CSV/DB 경로·멱등 실행 | test_demo_launcher.py의 실제 shell/importer 회귀 |

동일 빌드 수동 flow에서 합성 갤러리 사진 선택, 후보 수정·저장, 미상 이름 안내, 정렬, 원본/AI 상태, 프로세스 재시작 후 즐겨찾기 원본 복원을 확인했다. 기존 프로필/재고를 사용해 신규 사용자 UAT가 아니며 원래 DataStore를 byte 단위로 복원했다.

#### 발견한 실패와 한계

이전 fresh clone999c79a는 launcher의 importer 경로 인자 누락으로 실패했다. 8ed22b3에서 명시적 CSV/DB 인자와 실제 shell 회귀를 추가했다. 새 UI assertion의 정확 일치/부분 문자열 혼동은 전체 기대 문구로 수정하고 다시 실행했다. 기존 테스트를 약화·삭제·skip하지 않았다.

Starlette/httpx deprecation과 SQLite ResourceWarning이 남아 있다(최종 fresh 서버40 warnings; finalization에 따라 수 변동). DataStore의 JVM Unsafe 경고도 숨기지 않았다. 최종 mock/fresh/CI는 외부 AI 호출0이다. 이전 무료 quota live smoke는 의미·식품 안전 검증이 아니다. mock replay/거절은 실제 모델 정확도 평가가 아니며 도구/알레르기·1인분 환산·출처 URL·독립 UAT/alpha/beta는 미완성이다.

## 3. AI 모듈 평가 — Iteration 3부터

### 계획

최소30개 동결 case, 적절한 reference/판정법, 결과 전 commit한 threshold, 모델/설정/prompt/version과 지표별 실패 분석이 필요하다. 기존 탐색 표본을 사후에 이 formal set으로 부르지 않는다.

### 결과

최종 통합 검사는 mock이므로 의미 정확도를 확정하지 않는다. [[Research Records|Research-Records]]의 역사적 비교는 별도다. formal 결과는 목표·실측·판정을 여기에 요약하고 상세 분석을 링크한다.

## 4. 수용성 평가 — Iteration 3 계획/4 결과

### 계획

Iteration3에 최소5개 사용자 스토리·AC·tester procedure와 UAT 방법을 선택·동결해야 한다. 원래 스토리와 AC는 이번에 바꾸지 않았다.

### 결과

독립 UAT는 수행하지 않았다. 기기/수동 통합 확인을 독립 사용자 평가로 대신하지 않는다.

## 5. Beta 평가 — Iteration 5

### 계획

Alpha·중요 문제 수정·외부 beta의 기간/참여자/telemetry/정성 피드백 계획은 해당 시점에 완성해야 한다.

### 결과

완료된 alpha/beta·cloud 배포를 주장하지 않는다. 실제 tested release/기간/참가자/결과/issue·수정 링크를 남겨야 한다.

## 소스 기준

영문과 같은 PR11 feature commit `236a6055e87f472056b6976ff2fdf987a03431b2`, main 미병합 기준이다. 기존 client88d3380/backend1edadc0, recipe89fc8ba는 조상이며 기존 테스트·보호 요구사항의 원래 해시를 유지했다.
