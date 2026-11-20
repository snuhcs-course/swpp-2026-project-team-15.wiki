# My Little Chef — 테스트 문서

**언어:** [[English|Testing-Documentation]] · [[한국어|Testing-Documentation-ko]]

**Team 15 · Iteration 4 · 2026-11-20 · v0.8**

## 개정 이력

| 버전    | 날짜       | 변경                                                                             |
| ------- | ---------- | -------------------------------------------------------------------------------- |
| 0.1–0.2 | 2026-10-20 | Iteration 2 방법·목표·통합 실측과 향후 평가 계획                                 |
| 0.3     | 2026-10-22 | 팀원 앱 동작 복원, PostgreSQL/OpenRouter/배포 검증, 현행·과거 결과 구분          |
| 0.4     | 2026-11-03 | 레시피 수정 AI 평가 결과 기록; 사진 인식 평가는 미완료                           |
| 0.5     | 2026-11-09 | 영문 v0.5 반영, Iteration 3 CI·coverage 실측, AI 평가, Iteration 4 UAT 계획 갱신 |
| 0.6     | 2026-11-20 | Iteration 3 HE 피드백과 Iteration 4 사용성 개선, 미해결 문제 및 평가 근거 범위 추가 |
| 0.7     | 2026-11-20 | 자동화 테스트 결과를 설계·요구사항 체크포인트 1fb701d에 맞추고 Iteration 3 수치는 과거 결과로 구분 |
| 0.8     | 2026-11-20 | UAT Cycle 1 결과·인수 판정·증거 한계·후속 조치를 추가 |

## 1. 범위·책임·일정

현재 구현과 자동화 CI 결과는 설계 문서·요구사항 명세와 같은 Iteration 4 체크포인트 [1fb701d](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/1fb701dac7875af43f6d35ce7af8094649a7bd45)(2026-11-20)를 기준으로 한다. Iteration 3의 상세 테스트 수와 커버리지 수치는 [41b2b7c](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/41b2b7c7248894240d65974dbf8b2e06e65a5b09)의 과거 결과로 아래에 보존하며 Iteration 4 결과로 제시하지 않는다. 배포와 연결 기기 검증은 구분해 기록한다.

권혁준의 `88d3380`과 그 조상 `1edadc0`·`546c3a7`의 저장/정렬 동작, 안수현의 `89fc8ba` 서버 필터링/수정 구현을 유지한다. 앱은 기존 이름 기반 `POST /recipes/recommend`와 함께 명시적 AI 수정 요청에 ID 기반 `POST /recipes/recommendations`를 사용한다. 레시피 목록에 AI 수정 가능 여부를 표시하고 상세 화면에서 원본/AI 수정본 비교를 지원한다. 제거한 catalog/source API, 버전 헤더, 서버 즐겨찾기 원본 복원은 현행 검증 범위에서 제외한다.

| 계획 항목                        | 상태                                                                |
| -------------------------------- | ------------------------------------------------------------------- |
| 컴포넌트별 테스트 장기 유지 담당 | 팀 확인 대기; 현재 테스트 기여자는 아래에 기록                      |
| 신규 코드 테스트 정책            | 공식 합의 미확인; 기존 PR에는 기능 변경과 함께 컴포넌트 테스트 포함 |
| CI 실행 주기                     | PR 및 `main`·`feat/**` push마다 실행                                |
| 병합 전 필수 검사 강제           | CI는 설정됐지만 필수 통과 강제 여부는 확인되지 않음                 |
| 연결 기기 검사                   | 로컬 실행; hosted 기기 검사 주기 미정                               |
| UAT 수행·결과                    | Cycle 1 2026-11-16 완료; 후속 조치와 Cycle 2 예정                  |
| Alpha/beta 평가                  | Iteration 5 예정                                                    |
| AI 평가 세트와 첫 결과           | 레시피 수정 및 사진 인식(독립 장면 수 부족) 결과를 3절에 기록       |

### 컴포넌트별 테스트 기여자

| 컴포넌트                             | 기록된 기여자 | 근거                                                                                                                                                       |
| ------------------------------------ | ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Android 재고·저장·UI                 | 권혁준        | [PR #13](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/13), [PR #18](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/18) |
| 서버 필터링·AI 수정·통합·배포 테스트 | 최재혁        | [PR #12](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/12), [PR #14](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/14) |
| 동영상 인식·평가 테스트              | 최재혁        | [PR #15](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/15), [PR #19](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/19) |
| 레시피 이미지·크롤러 도구            | 최아윤        | [PR #17](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/17)                                                                               |

기존 테스트 작성 기록은 기여 이력이지 장기 유지 담당 합의가 아니다. 체크포인트 `1fb701d`의 CI는 PR 및 `main`·`feat/**` push에서 서버·Android·ARM 작업을 실행하며 별도 tools job은 없다. 기기 검사는 로컬이다. 병합 전 필수 통과 여부와 장기 담당은 팀 확인이 필요하다.

## 2. 현행 단위·통합 검사

### 방법과 측정 범위

체크포인트 `1fb701d`의 CI는 서버 lint/format, mypy, 통합 정책 검사, pytest/coverage 및 서버 패키징, Android lint/JVM 테스트/coverage 보고서/debug·cloudTest APK 빌드, ARM pytest/Docker 이미지 빌드/runtime import 검사를 수행했다. 이 체크포인트의 런타임에는 PostgreSQL 데이터베이스가 없다. 연결 기기 테스트는 로컬에서 수행한다. 아래 현재 결과에 성공한 CI와 서버·Android 보고서 아티팩트를 연결한다.



과거 coverage 목표·실측은 5절의 과거 결과에 보존한다. Iteration 3에서 프로젝트 범위와 구조, Google의 Code Coverage Best Practices를 참고해 server 결합 coverage 95%, Android domain 95%, local repository 85%, ViewModel 90%를 목표로 확정했다. 목표는 현행 실측 이후에 설정했으므로 **다음 Iteration부터 적용**하며, 전체 Android JVM은 Compose UI 코드가 포함되어 별도 수치 목표를 두지 않는다. UI 동작은 다른 방법으로 검사한다.

아래 상세 서버 coverage 분모(`app`, `recipe_filtering`, `recipe_revision`)와 테스트 수는 과거 Iteration 3 체크포인트의 측정이다. Iteration 4에서도 coverage 아티팩트는 생성됐지만 검증된 수치 총계나 이전 분모를 현행 값으로 보고하지 않는다. Android JVM coverage는 UI 수용성 테스트와 별도로 본다.

### 결과 — Iteration 4 체크포인트 (2026-11-20, [1fb701d](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/1fb701dac7875af43f6d35ce7af8094649a7bd45))

이 커밋의 GitHub Actions 검사는 모두 성공했다. CI 실행은 서버·Android 리포트 아티팩트를 보관했다. 실행 요약에는 테스트 총계나 커버리지 비율이 공개되지 않아 Iteration 3 수치를 현재 결과에 사용하지 않았다.

| 검사 | 결과와 근거 |
| --- | --- |
| Server | **통과.** Ruff lint/format, mypy, 통합 정책 검사, pytest coverage/JUnit 보고서, 서버 패키징. [서버 작업](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/44735312313/job/136285093270) |
| Android | **통과.** `lintDebug`, `testDebugUnitTest`, coverage 보고서 생성, debug/cloudTest APK 빌드. [Android 작업](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/44735312313/job/136285092741) |
| ARM | **통과.** ARM 환경의 서버 pytest, Docker 이미지 빌드, runtime import 검사. [ARM 작업](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/44735312313/job/136285093001) |
| 배포 | **통과.** 검증된 `main` revision 배포. 테스트 스위트가 아닌 배포 확인이다. [배포 작업](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/44735823488/job/136286817290) |

[서버와 Android 테스트 리포트 아티팩트](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/44735312313). 연결 기기 테스트와 live 모델 품질 평가는 확인된 결과로 주장하지 않는다.

### 과거 자동화 테스트 결과 — Iteration 3 (2026-11-06, [41b2b7c](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/41b2b7c7248894240d65974dbf8b2e06e65a5b09))

| 검사                   | 결과                                                                                                                                               |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Hosted Push CI         | [42075864285](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/42075864285): server·Android·ARM 통과, tools job skip        |
| Hosted PR CI           | [42073535860](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/42073535860): 병합 전 revision 통과                          |
| PostgreSQL 포함 Python | 364 통과·4 skip                                                                                                                                    |
| Native ARM             | 363 통과·5 skip +106 subtests; Docker 이미지 빌드 통과                                                                                             |
| Android JVM            | 테스트·coverage 생성 통과; lint·debug/cloudTest APK 빌드 통과                                                                                      |
| 자동 배포              | [42076323660](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/42076323660): readiness HTTP 503 실패, 이전 이미지/설정 복원 |

2026-10-22 후보 [1962267](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/19622674c5f0bef9fa14ae57cf98386f94a95293)의 기기 검사 7개는 upload 전처리 3개, 정렬 메뉴 3개, mock 사진→확인한 이름→기존 추천/상세 1개다. `.cloudtest` 격리 패키지로 원래 앱·데이터를 보존했다. 유료 cloud 검사는 skip했으며 live 모델 품질 근거가 아니다. **최신 `main` revision에 대한 연결 기기 검증은 확인되지 않았다.**

### 과거 Coverage 측정 — Iteration 3

Push CI [42075864285](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/42075864285)의 `server-reports` Cobertura XML과 `android-reports` JaCoCo HTML에서 확인했다. Android는 instruction 비율 열이 아닌 line counter로 계산했다.

| 현재 범위                      | 목표 | 실측               | 판정 |
| ------------------------------ | ---- | ------------------ | ---- |
| 서버 runtime statements        | -    | 1337/1360 = 98.31% | -    |
| 서버 runtime branches          | -    | 357/380 = 93.95%   | -    |
| 서버 statements+branches 결합  | 95%  | 1694/1740 = 97.36% | 충족 |
| Android JVM 전체 lines         | 없음 | 915/3711 = 24.66%  | -    |
| Android domain lines           | 95%  | 135/138 = 97.83%   | 충족 |
| Android local repository lines | 85%  | 62/78 = 79.49%     | 미달 |
| Android ViewModel lines        | 90%  | 358/404 = 88.61%   | 미달 |

Local repository와 ViewModel coverage는 새로 설정한 목표에 미달한다. 다음 Iteration에서는 저장, 오류 처리, 상태 전이에 관한 테스트를 보강한다. 기능 추가로 coverage 분모가 바뀌었으므로 과거 Iteration 2와의 차이만으로 품질 회귀를 단정하지 않는다. 컴포넌트별 목표는 이번 실측 이후 확정되어 다음 Iteration부터 적용된다. CI JUnit의 성공 기록 470개는 364 tests +106 subtest records이며 4개는 skip됐다.

Iteration 3 과거 CI 보고서([41b2b7c](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/41b2b7c7248894240d65974dbf8b2e06e65a5b09)). coverage.py의 결합 표시 97%는 반올림이며 Android JaCoCo instruction 비율은 위 line 비율과 다르다.

![Current server coverage](images/coverage-server-iter3-final.png)

![Current Android JVM coverage](images/coverage-android-iter3-final.png)

### 과거 실행 시나리오 — Iteration 3

| 동작                                                                        | 현행 근거                                                                                                                                                             |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 사진 크기·방향·GPS 전처리, 잘못된 입력, 다중 이미지 인식                    | 기존 `UploadImageTest`·`UploadImageSizeTest`·vision tests 및 `test_multi_image.py`                                                                                    |
| 확인한 이름→기존 이름 API→상세 표시                                         | IntegratedBackendFlowTest, server tests/recipes/test_app_flow.py                                                                                                      |
| 냉장고·프로필·즐겨찾기 ID 저장, 정렬·삭제·상비 재료 설정·ViewModel 연결     | 기존 repository/domain/ViewModel tests·`RepositoryReopenTest`와 `FridgeDeletionPersistenceTest`·`FridgeDeletionTest`·`PantryIntegrationTest`; 원래 즐겨찾기 동작 유지 |
| 서버 ID 필터링·수정 제한·재시도·양념 가정·수정 상태·오류 범위               | 기존 recipes·experiments/revision tests 및 `test_revision_retry.py`·`test_revision_settings.py`·`test_seasoning_policy.py`                                            |
| PostgreSQL init·재초기화 거절·reset·rollback·readiness                      | test_cloud.py와 폐기 가능한 PostgreSQL                                                                                                                                |
| 데이터 교체 전후 snapshot                                                   | test_cloud.py의 REPEATABLE READ 검사                                                                                                                                  |
| OpenRouter payload·정제된 오류                                              | test_cloud.py fake transport와 기존 revision adapter tests                                                                                                            |
| 로컬 launcher·격리 앱 endpoint/install 연결                                 | 실제 shell/importer와 fake 도구를 쓰는 test_demo_launcher.py·test_demo_endpoint.py                                                                                    |
| APK 선택·격리 패키지·설치 명령                                              | fake 플랫폼 도구를 쓰는 test_android_install.py                                                                                                                       |
| Android의 명시적 AI 수정 요청·원본/수정본 상태·거절/재시도·오래된 응답 차단 | `CloudRecipeRevisionTest`·`RecipeRevisionSessionTest`                                                                                                                 |
| 동영상 프레임 선택·선명도 검사·다중 프레임 처리                             | `FrameSharpnessTest`·`SweepFilesTest`·`SweepSelectorTest`                                                                                                             |

플랫폼 도구 대역 검사는 실제 휴대폰을 조작하지 않는다. 앞서 기록한 S22 결과는 10/22 후보의 별도 기기 근거다. 과거 reset/rollback·live provider probe는 해당 revision의 기록이다. 최신 `main`의 자동 배포는 readiness 검사(HTTP 503)에 실패해 이전 이미지와 설정으로 복원됐다. 최신 `main`에 대한 연결 기기 검사나 유료 live 모델 평가 결과는 이 문서에 반영되지 않았다.

### 과거 재현 방법 — Iteration 3

uv/Python>=3.12, 진입 JDK21, Android SDK37과 기존 JDK25 daemon criteria가 필요하다. 기기/backend flow에는 호환 비공개 DB가 필요하다.

```sh
(cd server && uv sync --locked)
uv run --project server --locked pre-commit run --all-files
(cd server && uv run --locked pytest --cov --cov-report=term-missing --cov-report=xml --cov-report=html --junitxml=test-results.xml)
(cd android && sh ./gradlew lintDebug testDebugUnitTest createDebugUnitTestCoverageReport assembleDebug assembleCloudTest)
# 별도 mock backend·호환 DB·adb reverse tcp:8000 tcp:8000 준비 후:
(cd android && sh ./gradlew -PcloudDeviceTest -PserverBaseUrl=http://127.0.0.1:8000/ -Pandroid.testInstrumentationRunnerArguments.notClass=com.example.mylittlechef.ExampleInstrumentedTest connectedCloudTestAndroidTest)
```

TEST_DATABASE_URL에는 폐기 가능한 DB만 사용한다. 통합 fixture가 recipe 표를 재생성한다. 원래 패키지명을 검사하는 기존 ExampleInstrumentedTest만 격리 패키지에서 제외한다. Opt-in 유료 검사는 명시적으로 켜지 않으면 skip한다. [현재 README](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/41b2b7c7248894240d65974dbf8b2e06e65a5b09/README.md)와 [배포 방법](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/41b2b7c7248894240d65974dbf8b2e06e65a5b09/deploy/README.md)을 따른다.



## 3. AI 평가

### 평가 개요

Iteration 3에서 레시피 수정과 재료 인식을 평가했다. 수정 평가는 72개 테스트 사례와 60개 held-out 사례로 요청 효율과 규칙 준수를 측정했다. 사진 인식 평가는 단일/다중 프레임 방식을 비교했지만 독립 장면 수가 적어 결과가 잠정적이다. 평가 방법·기준·결과·실패 분석은 기록했으나, 평가 자료는 보고된 실행 이후 저장소에 커밋됐다. 이전 탐색 연구는 [[Research Records|Research-Records]]에, Iteration 3의 세부 근거는 아래와 연결 문서에 기록한다.

#### 레시피 수정 — 2026-11-03 평가 기록

**목표와 범위.** 원래 목표는 30개 이상 사례, 정답/판정법 및 기준을 실측 전에 동결하고 첫 결과와 실패 분석을 기록하는 것이었다. 이번 평가는 전체 원본 행 요청에 비해 간략화·검증된 수정 요청의 토큰 비용과 응답 신뢰성을 비교했다. 재료 가용성·응답 일관성·일부 조리 안전 단계 보존을 검사했으며, 수정 레시피의 품질, 조리 안전성 및 알레르기는 사람 검토나 모델 판정을 수행하지 않아 평가하지 않았다.

**사례.** 72개 생성 사례(최종 평가 실행 전 동결)와 서로 다른 레시피를 사용하는 두 번째 seed의 held-out 60개 사례를 사용했다. 각 사례는 레시피 한 개와 1인 냉장고 재고로 구성하며, 완전 보유·양념 부족·부재료 부족·요리명에 포함된 재료 부족·여러 재료 부족의 5개 층으로 나뉜다. 테스트 72개 중 27개, held-out 60개 중 17개는 거절 기대 사례다. 요리명에 포함된 재료가 없으면 거절, 그 외에는 수정을 기대했다. 사용 가능 재료 ID, 단계·팁의 재료명, 변경 목록 일관성, 단계 번호, 조리 단계 보존을 자동 검사했고 알려진 위반 사례로 checker를 검증했다.

**사전 기준(원래 요청 대비).** 입력 토큰 ≤0.60배; 사용 불가 ID 위반률 차이 ≤+5%p; 형식·일관성 오류 차이 ≤+3%p; 잘못된 거절·수락 차이 ≤+5%p; 안전 단계 보존 차이 ≥−2%p; 수정 시도 거절률 ≤10%; 지연·비용은 원래 요청 이하.

**실험 설정.** OpenRouter chat completions의 `google/gemini-2.5-flash-lite`, structured outputs, temperature 0, 사례당 2회 반복, completion 최대 4096 tokens, 간략 요청 prompt v4, `assumed_seasonings.json`의 양념 10개를 사용했다. `recipe_revision.pipeline.revise_with_steps`의 기본 단계(Default)와 선택적 재시도(Default + retry)를 비교했다. Before는 거절·변경 목록 단계가 없는 요청과 검사다. 실행 커밋 [cc5aa56](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/cc5aa56e2f6353960192649e30dbfc11a827fd4e)에는 사례·threshold·scoring script가 없었고 이후 `research/experiments/revision_input/`에 추가되어 `41b2b7c`에서 확인할 수 있다.

| 지표                             | 기준  | Default/test     | Default/held-out | +retry/test      | +retry/held-out  |
| -------------------------------- | ----- | ---------------- | ---------------- | ---------------- | ---------------- |
| 입력 토큰 / 원래 요청(중앙값 비) | ≤0.60 | 0.655 실패       | 0.666 실패       | 0.699 실패       | 0.697 실패       |
| 사용 불가 ID 위반률 차이         | ≤+5%p | −71 통과         | −74 통과         | −71 통과         | −74 통과         |
| 형식·일관성 문제 차이 상한       | ≤+3%p | +8.7 실패        | +8.6 실패        | +6.9 실패        | +7.0 실패        |
| 잘못된 거절·수락 차이 상한       | ≤+5%p | +12.5 실패       | +18.2 실패       | +17.9 실패       | +25.6 실패       |
| 안전 단계 보존 차이 하한         | ≥−2%p | 통과             | 통과             | 통과             | 통과             |
| 수정 시도 거절률                 | ≤10%  | 17.1% 실패       | 17.8% 실패       | 5.3% 통과        | 8.6% 통과        |
| 지연 / 비용(원래 요청 대비)      | ≤1.0  | 0.83 / 0.87 통과 | 0.92 / 0.96 통과 | 0.83 / 0.81 통과 | 0.89 / 0.94 통과 |

**결과 및 실패 분석.** 이전 방식 대비 기본 단계에서 요청당 모델 호출은 1.00에서 test 0.62, held-out 0.72로 줄었고, 입력 토큰은 각각 36%·28%, 요청당 비용은 두 세트 모두 26% 줄었다. 잘못된 수락은 11.1%·23.5%에서 0으로 줄었지만 거절 규칙이 기대 판정에도 사용됐으므로 독립적인 정확도 근거는 아니다. 수정 시도 거절률은 기본 단계에서 약 17%로 남았으며 재시도에서 5.3%·8.6%로 낮아졌지만 잘못된 거절은 3.7%p·5.4%p 증가했다. 개발·튜닝·test·held-out에서 저장된 수정 340개 중 거절된 답 56개의 원인은 사용 불가 재료 행 추가 50%, 단계에서만 사용 불가 재료 언급 43%, 두 문제 모두 7%였다. 재시도된 test 13개/held-out 14개 중 수정으로 전환 4개/4개, 거절 5개/4개, 재거절 4개/6개였다. 기본 단계의 잘못된 거절률은 test 5.0%, held-out 8.1%다. checker는 레시피·재고에 없는 재료가 조리 단계에만 등장하는 경우를 놓칠 수 있었으며(held-out 1건), 재료 변경에 따른 단계 수정 누락 같은 일관성 문제는 줄지 않았다.

**한계.** 생성 사례는 사람이 검토하지 않았고 기대 판정은 독립 판단이 아닌 요리명 규칙에 따른다. 모델 하나, 설정별 한 차례 실행, 72+60개 사례여서 불확실성이 크다. 72개 사례는 기존 비교에도 사용됐으므로 held-out이 상대적으로 더 독립적인 검증이다. 모델 judge 비교는 하지 않았다.

재현: [레시피 수정 평가 README](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/41b2b7c7248894240d65974dbf8b2e06e65a5b09/research/experiments/revision_input/README.md).

#### 사진 인식 — 다중 프레임 평가 기록, 2026-11-04

**상태.** 공식 평가가 아니라 방법 점검이다. 독립 냉장고 장면은 약 2개로 수업 요구인 최소 30개 사례에 미달한다. 구현 방향을 탐색하는 근거일 뿐 정확도 주장을 뒷받침하지 않는다.

**질문·자료.** 짧은 영상의 여러 프레임이 단일 사진보다 재료를 더 잘 찾는지, 어떤 프레임 선택 규칙이 좋은지를 비교했다. 실제 냉장고 영상 6개와 사진 11개를 사용했으며 원본은 저장소에 없다. 장면별 정답 재료명은 한 명의 검토자가 모델의 도움으로 작성하고 불확실한 항목을 확인·제외했지만 전체 독립 검증은 하지 않았다. 같은 냉장고의 여러 영상은 하나의 독립 단위로 취급한다.

**사전 기준.** Recall ≥0.60, 오인식 ≤0.30, 스캔당 평균 수정 ≤6, 유효 스키마 ≥0.95. 규칙 간 차이의 paired 95% 구간이 0을 제외하고 차이가 ≥0.10이어야 우수하다고 판단한다.

**설정.** OpenRouter `google/gemini-2.5-flash-lite`, 1024 px·JPEG 품질 85로 재인코딩, 프레임당 모델 호출 1회, 재료명은 합집합으로 병합했다. 모델의 이미지당 입력 토큰은 고정 258개다.

| 규칙                            | Recall | 오인식 | 스캔당 수정 |
| ------------------------------- | ------ | ------ | ----------- |
| 사진 1장                        | 0.433  | 0.435  | 4.5         |
| 균등 시간 간격 프레임           | 0.600  | 0.775  | 12.3        |
| 시간 구간별 가장 선명한 프레임  | 0.767  | 0.697  | 10.0        |
| 중복 시야 그룹                  | 0.600  | 0.783  | 12.8        |
| 중복 시야 그룹+엄격한 blur gate | 0.733  | 0.744  | 12.0        |
| 조밀한 샘플(약 2.5 frames/s)    | 0.633  | 0.782  | 13.2        |

**판정.** 여러 프레임은 사진 1장보다 recall을 높였다(중복 시야 그룹 vs 1장: +0.18, paired 95% 구간 +0.05~+0.35; 6개 영상에서 3승·0패·3무). 어떤 방식도 오인식 한계 0.30을 충족하지 않았고 다중 프레임 규칙 간 순위도 안정적이지 않았다. 시간 구간 방식과 거의 같은 프레임으로 정답을 만들었으므로 해당 규칙은 공정한 비교 대상이 아니다. 결과는 여러 프레임이 recall에 도움이 된다는 제한적 결론만 뒷받침한다. 실제 프레임 쌍의 62%에서 중복 추정이 실패해 앱은 시간 구간 방식을 사용한다.

**휴대폰 시간 측정.** 한 기기에서 카메라를 가린 상태로 실행해 속도·연결만 측정했다. 1280×720/30fps 실시간 스트림 분석은 프레임당 중앙값 14.5ms, p95 24.7ms, 프레임 손실 없음. 촬영 후 비디오 디코딩은 프레임당 124~173ms였다.

**앱에 적용하지 않은 실험.** 모두 호출 전 기준을 정했지만 동일한 6개 영상을 사용하므로 같은 한계가 있다.

| 실험                                 | 결과                                                                                                    | 결정           |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------- | -------------- |
| 빈 프레임에 대한 가상 재료 억제 문장 | 빈 입력 20/20개를 빈 응답으로 처리했지만 실제 영상에서 recall 0.579→0.471, 오인식 0.341→0.455           | 미채택         |
| 유사 프레임 제거/클러스터링          | 기준 충족 방식 없음; 동일 방식이 프레임 세트에 따라 약 0.22 변동                                        | 시간 구간 유지 |
| 먼저 클러스터링 후 시간별 분할       | 시간 구간 대비 recall −0.06~−0.09, 오인식 +0.05~+0.07                                                   | 미채택         |
| 임베딩으로 레시피 DB 이름 매핑       | 모델 이름의 77.0%가 이미 정확히 일치하거나 동의어로 매핑; 잘못된 매핑을 2% 이하로 유지할 threshold 없음 | 미통합         |

근거 도구·기준·실험은 `research/experiments/capture/`, `research/experiments/name_mapping/`에 있으며 [41b2b7c](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/41b2b7c7248894240d65974dbf8b2e06e65a5b09)에 병합됐다. Vision mock은 기록 후보를 replay하고 revision mock은 표시된 거절을 반환한다. 구조 parsing 성공은 재료 준수·수정 의미·조리 및 알레르기 안전성 검증이 아니다. 현행 기기 결과에서 AI 정확도를 주장하지 않는다.

재현: [다중 프레임 평가 README](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/41b2b7c7248894240d65974dbf8b2e06e65a5b09/research/experiments/capture/recognition/README.md).

## 4. 사용성 개선

### Iteration 3 휴리스틱 평가 후속 조치 (Iteration 4)

Iteration 3 HE에서 확인된 문제와 Iteration 4 반영 사항을 정리한다. 아래에서 ‘반영’은 UI 또는 동작이 추가되었다는 뜻이며, 후속 평가 없이 사용성 향상이 입증되었다는 의미는 아니다.

| HE 발견 사항 | Iteration 4 변경 사항과 결과 | 남은 문제 및 근거 한계 |
| --- | --- | --- |
| 1. 음식과 무관한 사진에서도 재료 후보가 나오고, 결과가 부정확할 수 있다는 안내가 부족했다. | 사진과 인식 후보를 함께 비교할 수 있게 해 저장 전 결과를 살펴볼 수 있다. | 사진 관련성 검증, 보정된 신뢰도 안내, 인식 정확도 재평가 근거는 없다. |
| 2. 사진에서 무엇을 인식했는지 확인하기 어려웠다. | 원본 사진과 후보 목록을 함께 검토할 수 있다. | 바운딩 박스나 사진 영역 강조는 제공되지 않아 후보별 근거 위치는 알 수 없다. |
| 3. 직접 입력 경로를 찾기 어렵고 여러 재료를 추가하고 싶다는 의견이 있었다. | 냉장고 화면에서 직접 입력에 접근할 수 있다. 여러 재료 입력은 기존에도 가능했다. | 입력 완료 시간이나 경로 발견률을 다시 측정한 결과는 없다. |
| 4. 재료를 실수로 삭제하면 다시 입력해야 했다. | 냉장고 및 재료 입력 흐름에서 삭제 직후 실행 취소를 제공한다. | 실행 취소 성공률, 노출 시간과 발견 가능성은 재평가하지 않았다. |
| 5. 동의어·가공 형태 연결이 부족하고 실용성이 낮은 추천이 있었다. | 동의어와 가공 관계 매핑을 추가했다. 예: 계란/달걀, 대파/다진 파. | 매핑 범위와 추천 유용성을 독립적으로 측정하지 않았다. 미등록 재료 처리와 카탈로그 품질은 남은 과제다. |
| 6. AI 제안의 기능·변경 내용이 불분명하고 진행 표시와 취소가 부족했다. | 레시피별 AI 제안을 추가해 해당 레시피 맥락에서 요청할 수 있다. | 시각 안내, 짧은 기능 설명, 진행 표시와 취소가 개선됐다는 근거는 제공되지 않았다. |
| 7. 새로고침만으로 다른 레시피를 찾기 어렵고 원하는 레시피 검색이 필요했다. | 레시피 검색과 다른 추천을 요청하는 기능을 추가했다. | 검색 성공률, 추천 다양성, 목표 레시피 발견 결과는 측정하지 않았다. |
| 8. 요리 후 재고가 정리되지 않고 유통기한·수량 관리가 없었다. | 요리 완료 후 사용한 재료를 정리하는 흐름을 추가했다. | 유통기한 알림과 수량·재고 관리는 미해결이다. |
| 9. 기술 설명과 긴 문구가 화면을 복잡하게 하고 큰 글씨에서 버튼이 줄바꿈됐다. | 제공된 변경 목록에는 관련 문구·레이아웃 수정이 없다. | 문구 간결화와 버튼·글자 크기 조정이 필요하다. |
| 10. 자주 쓰는 기능이 + 버튼 아래 있고 길게 눌러 삭제하는 법과 도움말을 찾기 어려웠다. | 냉장고 화면의 직접 입력과 레시피별 제안으로 해당 기능 접근을 개선했다. | 나머지 + 메뉴, 길게 눌러 삭제하는 동작, 상시 시각 안내의 발견 가능성은 미해결이다. |
| 11. 실패 이유와 바로 실행할 복구 방법이 부족했다. | 제공된 변경 목록에는 오류·복구 흐름 변경이 없다. | 설명이 명확한 오류와 실행 가능한 복구 경로가 남은 과제다. |

**평가 결과 및 근거.** 팀이 전달한 7개 변경 사항은 [Iteration 4 구현 체크포인트](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/1fb701dac7875af43f6d35ce7af8094649a7bd45)에 반영된 것으로 기록한다. 변경 후 HE, 참여자 수, 작업 성공률·완료 시간·오류 수, 심각도 재평가 자료는 제공되지 않았다. 따라서 사용성 향상 효과를 입증한 결과가 아니라 구현 후속 현황으로 보고한다. 다음 평가에서는 대표 사용자로 관련 작업을 반복하고 오류와 완료율을 기록하며, 위 미해결 항목을 확인해야 한다.
## 5. 수용성 테스트

### 이전 UAT 계획 — Iteration 3

이전 계획이며, Cycle 1은 첨부 워크북의 9개 요구사항 그룹으로 수행했다. 실제 결과는 아래에 기록한다.

**범위와 방법.** 확정된 [[요구사항 및 명세서|Requirements-and-Specifications-ko]] v0.7의 핵심 사용자 스토리 5개(US-02, US-03, US-04, US-06, US-08)와 인수 기준(AC) 11개를 대상으로 한다. 알려진 레시피 DB에 연결된 Android 기기에서 사전 입력을 사용하는 시나리오 기반 블랙박스 테스트를 수행한다. 인식 및 AI 수정 결과는 성공·실패 상황 재현을 위해 통제할 수 있으나 live 모델 정확도를 증명하지 않는다.

**사전 준비.** 앱 commit, 기기/Android 버전, backend 설정, 초기 냉장고 재고 및 입력을 기록한다. 보유/부족 재료가 알려진 레시피, 정상 인식 후보, 통제 가능한 인식/AI 실패 응답을 준비한다.

| 스토리 / AC                         | 평가자 절차                                                                                                                                            |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **US-02: 인식 재료 확인**           |                                                                                                                                                        |
| AC1. 인식 결과 확인·수정            | 1. 사진이나 동영상을 촬영/선택한다. 2. 결과에서 잘못된 재료를 삭제하고 빠진 재료를 직접 추가한다. 3. 저장 후 확정 목록이 냉장고에 반영됐는지 확인한다. |
| AC2. 인식 실패                      | 1. 인식 실패/빈 결과를 재현한다. 2. 재시도 또는 수동 입력 선택지가 있는지 확인한다. 3. 재시도하거나 재료를 입력해 진행 가능함을 확인한다.              |
| **US-03: 냉장고 재료 관리**         |                                                                                                                                                        |
| AC1. 재료 추가·중복 방지            | 1. 직접 입력 또는 확인된 인식 결과로 재료를 추가한다. 2. 같은 재료를 다시 추가한다. 3. 의도하지 않은 중복이 없는지 확인한다.                           |
| AC2. 재료 삭제·추천 반영            | 1. 여러 재료를 등록한다. 2. 하나 이상 선택·삭제 확정한다. 3. 삭제 결과를 확인한 뒤 추천을 요청해 변경 재고가 반영됐는지 확인한다.                      |
| AC3. 상비 재료 설정                 | 1. 온보딩 또는 프로필의 상비 재료 목록을 연다. 2. 재료와 양념을 선택·저장한다. 3. 선택 항목이 냉장고에 반영됐는지 확인한다.                            |
| **US-04: 보유 재료 기반 추천**      |                                                                                                                                                        |
| AC1. 재고 기반 추천                 | 1. 알려진 재료를 등록한다. 2. 추천을 요청한다. 3. 표시된 레시피가 등록 재료를 고려하는지 확인한다.                                                     |
| AC2. 부족 재료 표시                 | 1. 알려진 레시피의 일부 재료가 없는 재고를 준비한다. 2. 추천을 요청한다. 3. 부족 재료가 표시되는지 확인한다.                                           |
| **US-06: 레시피 상세**              |                                                                                                                                                        |
| AC1. 상세 정보 표시                 | 1. 추천 레시피의 상세 화면을 연다. 2. 필수 재료·수량·원본 인분·단계·부족 재료를 확인한다.                                                              |
| **US-08: AI 레시피 제안 요청·확인** |                                                                                                                                                        |
| AC1. AI 제안 요청                   | 1. 알려진 재고와 레시피를 준비한다. 2. AI 제안을 요청한다. 3. 현행 재고가 반영되고 수정에 성공한 레시피가 구분되는지 확인한다.                         |
| AC2. 원본/AI 비교                   | 1. 유효한 AI 제안이 있는 레시피를 준비한다. 2. 상세 화면을 연다. 3. 원본과 제안을 구분·확인할 수 있는지 검사한다.                                      |
| AC3. 제안 실패 처리                 | 1. 사용 불가능하거나 유효하지 않은 AI 제안을 재현한다. 2. 실패/이용 불가 안내를 확인한다. 3. 원본 레시피가 변경 없이 유지되는지 확인한다.              |

**기록과 판정.** 기대 동작이 관찰되면 Pass, 기준과 충돌하면 Fail, 선행 조건 문제로 실행하지 못하면 Blocked로 기록한다. 평가자·날짜·환경·입력·기대/관찰 결과·증거·결함을 함께 기록한다. 자동 통합 테스트나 개발자 데모는 UAT 수행 결과를 대체하지 않는다.

### 결과 — Iteration 4

#### Cycle 1 — 2026-11-16

**방법과 추적성.** 삼성 S22에서 김민재 조교가 시나리오 기반 UAT를 수행하고 워크북에 기록했다. 테스트 앱 빌드/커밋과 백엔드 버전은 원본 시트에 기록되지 않았다. 워크북에는 Given/When/Then 단계, 평가 결과, 만족도와 세 개의 코멘트가 있지만 스크린샷·화면 녹화·기기/서버 로그는 첨부되지 않았다. 완료본은 셀 단위 근거 추적 열을 추가했으며 없는 첨부 자료를 만들어내지 않았다: [Iteration 4 UAT Cycle 1 완료 워크북](Iteration-4-UAT-Cycle-1-Completed.xlsx).

**결과.** 실행한 프로젝트 시나리오 71건은 모두 **Accepted**, Rejected 0건, Blocked 0건이다. `Not Tested` 2건은 템플릿 예시인 앱 시작 시나리오로 프로젝트 UAT 범위에서 제외했다. 만족도 평균은 **3.92/5**(4점 65건, 3점 6건)이다. 시트에 정식 인수 기준 ID가 없어 아래 결과는 시트의 요구사항 그룹 단위로 보고한다.

| 워크북 요구사항 그룹 | 실행 | Accepted | Rejected | 만족도 평균 / 5 |
| --- | ---: | ---: | ---: | ---: |
| 조리 제약 조건 관리 | 15 | 15 | 0 | 3.93 |
| 텍스트로 재료 추가 | 11 | 11 | 0 | 3.91 |
| 사진으로 재료 추가 | 10 | 10 | 0 | 3.90 |
| 동영상으로 재료 추가 | 5 | 5 | 0 | 4.00 |
| 화면 조작으로 재료 삭제 | 14 | 14 | 0 | 4.00 |
| 사용 가능한 레시피 조회 | 3 | 3 | 0 | 4.00 |
| AI 맞춤 레시피 추천 | 3 | 3 | 0 | 3.00 |
| 즐겨찾기 레시피 관리 | 8 | 8 | 0 | 4.00 |
| 추천 재료 조회 | 2 | 2 | 0 | 4.00 |

**인수 판정.** 9개 요구사항 그룹에서 실행한 모든 시나리오는 시트에 기록된 기대 결과를 충족했다. 실행된 시나리오 중 실패는 없다. 예시 2건은 테스트하지 않았으며 프로젝트 인수 기준이 아니다. 이는 Cycle 1 시나리오 단위 결과이며 Iteration 4 정식 요구사항 전체를 검증했다는 뜻은 아니다. 워크북은 사례를 정식 AC ID에 연결하지 않았고, 테스트 빌드나 화면·로그 증거도 기록하지 않았다.

**주요 발견과 후속 조치.** 평가자는 테스트 케이스가 너무 쉽게 통과할 수 있고 단계가 더 상세해야 한다고 지적했다. 구체적으로 조리 제약 조건에서 최소 선택 개수가 필요한지, 이미 등록된 재료를 다시 입력했을 때 명시적 안내가 필요한지, 사진 인식 latency SLO가 얼마인지 코멘트가 있었다. AI 맞춤 레시피 추천 그룹의 만족도 평균은 **3.00/5**로 가장 낮았지만, 세 시나리오 모두 Accepted였다. 실패가 없어 severity는 지정되지 않았다.

Cycle 2 전에 최소 선택 규칙을 정리하고, 중복 재료 피드백을 결정하며, 인식 latency SLO와 측정 방법을 정의한다. 경계값·실패·복구 시나리오를 추가하고 정식 AC ID, 앱/백엔드 빌드, 스크린샷 또는 로그를 기록한다. 명시된 빌드에서 Cycle 2를 수행한 뒤 남은 작업을 닫거나 일정에 이월한다. 후속 일정은 [프로젝트 관리](Project-Management)에 기록했으며, 담당자와 날짜는 팀이 정해야 한다.

## 6. Alpha/beta — Iteration 5

Alpha 평가·우선순위 수정·외부 beta 기간/참가자/telemetry/정성 피드백은 Iteration 5 작업이다. 완료된 연구를 주장하지 않으며 수행 시 tested release·날짜·참가자·결과·issue/수정 링크를 기록한다. 개발 cloud 배포는 이미 되어 있지만 배포 자체가 beta 평가를 충족하지 않는다.

<details>
<summary>과거 Iteration2 결과와 coverage 이미지</summary>

### 과거 Iteration 2 통합 결과 — 236a605, 2026-10-20

아래는 이후 제거한 기능·테스트를 포함하는 과거 구현의 측정이다. 복원한 현재 앱의 결과가 아니다. 측정 당시 PR #11은 열려 있었고 이후 병합됐다. PR #12 역시 이후 병합됐다.

| 과거 범위                         | 기록된 목표           | 실측                                                   |
| --------------------------------- | --------------------- | ------------------------------------------------------ |
| Vision/API                        | 기존 초안90%          | statement/branch 결합98.37%                            |
| Server wiring                     | 기존 초안60%          | 결합93.59%                                             |
| Runtime app/filtering/revision    | 개인 통합 계획80%     | 결합98%;932/944 lines(98.73%);187/198 branches(94.44%) |
| Android 전체 JVM                  | 사전 합의 수치 미확인 | line13.66%;34 tests                                    |
| Android domain/local repositories | 사전 합의 수치 미확인 | line97.50%/92.31%                                      |
| Recipe adapter/ViewModels         | 사전 합의 수치 미확인 | line81.74%/87.69%                                      |
| 연결 기기                         | 핵심 scenario 결과    | 10개 통과                                              |

![Iteration 2 서버 coverage](images/coverage-server-integrated.png)

![Iteration 2 Android coverage](images/coverage-android-integrated.png)

Fresh clone236a605는 이전 설정/DB/APK를 복사하지 않고 새 환경·DB·APK를 만들었으며 도구/의존 cache는 재사용했다. 서버181+106 subtests, JVM34, 기기10개가 실패/오류/skip 없이 통과했다. Lint/assemble 통과, cache 비활성화 상태87 tasks 중49 executed/38 up-to-date였다. 두 번째 작업공간 반복 검증은 서버/Android/runtime만 실행하고 기기는 조작하지 않았다.

[과거 CI39295503207](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/39295503207)의 두 job이 성공했다. JUnit287개 성공 기록은181 tests+106 subtests다. Runtime48파일 해시는 로컬 artifact와 일치했고 manifest checkout은 feature가 아닌 test-merge6e47a214였다.

과거 시나리오에는 catalog 매핑/버전·서버 즐겨찾기 복원·옛 응답 차단·원본/AI 토글이 포함됐다(RecipeContractTest, RecipeFlowTest, RecipeDetailFlowTest, test_catalog_flow.py). 이 추가 기능·테스트는 현행이 아니다. 당시 같은 빌드 수동 flow는 기존 프로필을 사용하고 원래 DataStore를 복원했으며 신규 사용자 UAT가 아니었다.

이전999c79a의 importer 경로 누락 실패는8ed22b3에서 명시적 경로와 launcher 회귀로 수정했다. 새 UI assertion의 정확 텍스트 일치 문제도 수정 후 재검증했다. Contributor 테스트는 보존했다. 당시 Starlette/httpx·SQLite ResourceWarning·DataStore JVM Unsafe 경고가 남았으며 최종 fresh 서버는40 warnings였다. Mock/fresh/CI 유료 호출은0이고 과거 live smoke는 의미·식품 안전 검증이 아니었다.

</details>
