# My Little Chef — 설계 문서

**Team 15 · Iteration 3 · 2026-10-22 · v0.5**

**언어:** [[English|Design-Documentation]] · [[한국어|Design-Documentation-ko]]

Android 앱은 재료 이름으로 레시피를 추천받는다. 사진 인식은 서버를 거치며, ID 기반 레시피 수정 서비스는 별도 API로 제공한다. 이 문서는 2026-10-22 Oracle ARM에 배포한 [`1962267`](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/19622674c5f0bef9fa14ae57cf98386f94a95293) 소스를 설명한다.

## 개정 이력

| 버전 | 날짜 | 주요 변경 |
| --- | --- | --- |
| 0.1 | 2026-09-30 | 초기 설계 |
| 0.2 | 2026-10-07 | Android·DB와 피드백 반영 |
| 0.3 | 2026-10-09 | 구조·모델·제안 인터페이스 정리 |
| 0.4 | 2026-10-20 | 실제 통합·catalog·AI 상태·배포 경계 반영; 한영 설명 기준 일치 |
| 0.5 | 2026-10-22 | 원작 이름 기반 앱·별도 ID 수정 API, Oracle/PostgreSQL 배포 구조와 실제 스키마 반영 |
| 0.6 | 2026-11-03 | 개정 요청 흐름(기본 양념 목록, 간략 요청, 사용 가능 재료 확인)은 영문판에만 반영 |
| 0.7 | 2026-11-03 | 사진 인식 흐름에 동영상 모드 반영: 선택한 여러 프레임을 한 번에 인식 |

## 1. 시스템 구조

```mermaid
flowchart LR
    subgraph Phone[Android client]
        UI[Jetpack Compose screens] --> VM[ViewModels]
        VM --> LR[User / Fridge repositories]
        LR <--> DS[(Preferences DataStore)]
        VM --> NET[Retrofit / OkHttp]
        CAM[CameraX / gallery] --> UP[IngredientAnalyzer / upload preparation]
        UP --> NET
    end
    subgraph Oracle[Oracle ARM VM]
        subgraph Docker[Docker Compose]
            NG[nginx :80] --> API[Uvicorn / FastAPI :8000]
            API --> DB[(PostgreSQL 17)]
            API --> ID[ID recommendation service]
            ID --> DB
            IMP[Dataset importer] --> DB
        end
    end
    NET -->|HTTP · analyze / names recommend| NG
    CALLER[Separate ID API caller] -->|HTTP · recommendations| NG
    API -->|HTTPS · vision| OR[OpenRouter]
    ID -->|HTTPS · revision| OR
```

Kotlin 앱은 Compose 화면, ViewModel 상태, CameraX 촬영, Retrofit/OkHttp/Gson 통신을 사용한다. 사용자·냉장고 repository는 DataStore에 값을 저장한다. `AppNavHost`는 로컬 repository와 원작 `RecipeViewModel`을 구성하며 앱에 재료 카탈로그·ID 매핑 계층은 없다.

VM에서 nginx는 요청을 Uvicorn/FastAPI로 전달한다. PostgreSQL은 원본 레시피를 보관하고 OpenRouter는 이미지 인식과 서버 수정 provider로 설정된다. 앱은 `/analyze`와 `/recipes/recommend`를 호출한다. `/recipes/recommendations`는 ID를 받는 별도 API이며 현재 앱 UI와 연결하지 않는다.

근거: [Android navigation](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/android/app/src/main/java/com/example/mylittlechef/navigation/AppNavHost.kt), [API client](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/android/app/src/main/java/com/example/mylittlechef/data/remote/MyLittleChefApi.kt), [앱 factory](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/main.py), [Compose](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/compose.yaml).

## 2. 실행 데이터 모델

```mermaid
erDiagram
    recipe ||--o{ recipe_step : has
    recipe ||--o{ recipe_ingredient : uses
    ingredient ||--o{ recipe_ingredient : appears_in
    recipe ||--o{ recipe_cooking_tool : requires
    cooking_tool ||--o{ recipe_cooking_tool : linked_by
    ingredient ||--o{ ingredient_allergen : contains
    allergen ||--o{ ingredient_allergen : linked_by
    recipe {
        int recipe_id PK
        string name
        text description
        string cuisine_type
        string category
        string cooking_time
        string calories
        string servings
        string difficulty
    }
    recipe_step {
        int step_id PK
        int recipe_id FK
        int step_number
        text instruction
        text tip
    }
    ingredient {
        int ingredient_id PK
        string name UK
    }
    recipe_ingredient {
        int recipe_ingredient_id PK
        int recipe_id FK
        int ingredient_id FK
        string quantity_text
        string ingredient_type_code
        string ingredient_type
        string original_name
    }
    cooking_tool {
        int tool_id PK
        string name
    }
    recipe_cooking_tool {
        int recipe_id PK,FK
        int tool_id PK,FK
    }
    allergen {
        int allergen_id PK
        string name
    }
    ingredient_allergen {
        int ingredient_id PK,FK
        int allergen_id PK,FK
    }
```

실제 레시피 표 여덟 개를 나타낸다. `recipe_ingredient`는 같은 재료 ID가 반복되어도 원본 행·수량·타입·원래 이름을 보존한다. `recipe_step`은 순서가 있는 설명과 선택적인 tip을 보관한다. 인분·시간·열량·수량은 정규화한 수치가 아니라 원본 텍스트다. 도구·알레르기 관계는 스키마에 있지만 현재 데이터셋에는 해당 기능의 연결 데이터가 없다.

배포 데이터는 레시피 537개, 재료 560개, 레시피-재료 행 5,933개, 단계 2,870개다. 데이터셋 파일은 코드·image와 별도로 제공한다. PostgreSQL의 named volume이 데이터를 유지하고 API는 조회, importer는 명시적인 데이터 교체를 담당한다. `DATABASE_URL`이 없으면 로컬 개발에서는 별도 SQLite 파일을 읽기 전용으로 사용한다.

DataStore는 닉네임·도구·알레르기·온보딩·냉장고 이름·즐겨찾기 ID를 보존한다. 추천 객체는 ViewModel의 `seen` map에 있다. 프로세스 재시작 뒤 즐겨찾기 객체를 다시 보게 되어야 표시할 수 있으며, 앱은 ID로 원본을 재조회하지 않는다.

근거: [SQL 스키마](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/db/schema.sql), [DB 엔진](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/database.py), [로컬 repository](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/19622674c5f0bef9fa14ae57cf98386f94a95293/android/app/src/main/java/com/example/mylittlechef/data/local), [RecipeViewModel](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/android/app/src/main/java/com/example/mylittlechef/viewmodel/RecipeViewModel.kt).

## 3. 요청 흐름과 알고리즘

| 흐름 | 현재 동작 |
| --- | --- |
| 사진 인식 | 앱이 사진을 준비해 multipart `image`로 `/analyze`에 보낸다. 동영상 모드에서는 촬영 화면이 5초 훑기를 녹화해 10개 시간 구간마다 가장 선명한 프레임을 고르고(중앙값의 절반 미만은 흐림으로 제외) 1024 px·JPEG 85로 줄여 반복 필드 `images`로 보내며, 서버는 모든 장면을 모델 요청 한 번으로 인식한다. 서버의 후보를 사용자가 수정·확인한 뒤 로컬 냉장고에 저장한다. |
| 앱 추천 | `/recipes/recommend`는 이름을 받아 기존 동의어·준비 가능한 형태를 확장하고 설정된 기본 양념 10개를 가정한다. 냉장고 재료를 최소 하나 포함하고 부족 재료 수로 제한한 뒤 부족 수·냉장고 일치 수 내림차순·ID 순으로 정렬한다. 이 경로는 LLM 수정을 호출하지 않는다. |
| 서버 ID 추천 | `/recipes/recommendations`는 등록 ID를 받는다. 기여자 정책은 일반 일치 ≥2 또는 주재료 일치 ≥1이며 물·타입이 확정된 양념을 집계에서 제외하고 물만 기본 보유로 가정한다. 기본 최대 3개·허용 최대 5개 후보의 수정을 순차 시도한다. |
| AI 결과 | ID API 응답은 원본과 후보별 `revised`·`refused`·`failed`·`not_attempted`를 구별한다. 현재 앱 화면의 상태가 아닌 서버 API 결과다. |

앱의 추천순은 서버 순서를 유지하고 조리시간·부족 재료 정렬은 원작 sorter를 사용한다. 프로필 도구·알레르기는 로컬 저장값이며 현재 추천 요청에 전달하지 않는다. 원본과 AI 결과의 구조 검증은 조리 안전성·알레르기 적합성을 보장하지 않는다.

사진 축소는 최대 변 2048픽셀을 목표로 한다. 재생성한 JPEG는 GPS 없이 일부 촬영 정보를 복사하지만 작은 사진·디코딩 불가 입력은 원본 bytes를 유지한다. Mock vision은 일치하는 fixture를 재생하고 mock revision은 표시된 거절을 반환한다. 실제 provider/model은 서버 설정으로 명시한다.

근거: [이름 조회](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/recipes/service.py), [이름·기본 양념](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/recipes/constants.py), [ID 정책](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/recipes/policy.py), [수정 서비스](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/recipes/recommendations.py), [사진 준비](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/android/app/src/main/java/com/example/mylittlechef/data/UploadImage.kt).

## 4. 상태와 실행

추천 갱신은 이전 coroutine의 취소를 요청하고 새 이름 API 요청을 시작한다. 원작 `runCatching`은 실패를 빈 목록으로 처리하며 generation counter나 별도 추천 오류 상태는 없다. `seen`은 ViewModel 수명 동안 객체를 유지한다. 현재 상세 화면은 기존 Recipe 모델을 표시하며 서버 원본/AI 제안 선택기를 사용하지 않는다.

Retrofit 메서드는 `suspend`이고 파일 읽기·사진 준비는 `Dispatchers.IO`를 사용한다. 서버 경로는 동기 `def`이므로 FastAPI threadpool에서 처리한다. ID 추천은 원본 snapshot을 읽고 DB Session을 닫은 뒤 AI를 순차 호출한다. API worker 하나가 모든 요청을 직렬 처리한다는 뜻은 아니다.

앱 client read timeout은 60초다. nginx의 upstream 연속 읽기 사이 대기는 이름 경로 30초, 인식·ID 수정 경로 210초다. ID adapter의 개별 호출 timeout 기본값은 60초이므로 최대 5회 순차 시도의 전체 예산은 따로 검토한다. 현재 앱 이름 추천에는 그 AI 대기가 없다.

## 5. 배포와 설계 결정

| 결정 | 이유와 경계 |
| --- | --- |
| 개인 상태는 로컬, 원본 레시피는 서버 | 기존 앱 저장 동작을 유지하면서 데이터셋을 공유한다. 서버 계정 동기화는 구현하지 않는다. |
| 두 추천 계약 유지 | 기여자의 이름 기반 앱과 별도 ID/수정 core 및 각 정책을 보존한다. |
| 배포 PostgreSQL·개발 SQLite | 저장소 경계를 공유하고 배포 데이터를 API image 밖에서 유지한다. |
| 서버 소유 AI provider | APK에 key를 넣지 않고 mock/live를 명시적으로 선택한다. |
| 잠금 의존성과 정확한 revision 배포 | `uv.lock`을 사용하고 CI에서 server·Android·ARM runtime을 검사한다. CD는 성공한 main push SHA와 readiness를 사용한다. |

배포 개발 endpoint는 HTTP 80번이다. nginx만 host port를 공개하며 API/DB는 Compose network로 통신한다. debug/cloudTest는 지정 개발 주소를 허용한다. release 배포에는 도메인·TLS와 명시적인 HTTPS endpoint가 필요하다.

`/health`는 API liveness다. `/ready`는 `load_catalog([], 204)`로 비어 있지 않은 완전한 원본과 물 ID 존재를 확인하며 PG import는 물 이름을 별도로 검증한다. 데이터 reset은 백업 후 트랜잭션 교체를 수행한다. 코드/image rollback과 데이터 복원은 서로 다른 작업이다.

`1962267` 배포 확인에서는 liveness·readiness·이름 추천 경로를 검증했으며 DB reset·유료 AI 호출은 하지 않았다. 측정 범위는 [[테스트 문서|Testing-Documentation-ko]], 계약은 [[API Reference|API-Reference-ko]], 과거 실험은 [[연구 기록|Research-Records]]를 참고한다.

근거: [Dockerfile](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/Dockerfile), [nginx](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/deploy/nginx.conf), [배포 안내](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/deploy/README.md), [CD workflow](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/.github/workflows/deploy.yml), [데이터 importer](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/db/postgres.py).
