# My Little Chef — 설계 문서

**Team 15 · Iteration 4 · 2026-11-20 · v1.0**

**언어:** [[English|Design-Documentation]] · [[한국어|Design-Documentation-ko]]

**구현 기준점:** Iteration 4 · `main` 커밋 [1fb701d](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/1fb701dac7875af43f6d35ce7af8094649a7bd45).

이 문서는 위 체크포인트의 구현을 설명한다. 요구사항 문서에서 YouTube 기반 레시피 데이터베이스를 Iteration 4 목표로 정의했지만, 체크포인트 구현은 관계형 데이터베이스를 사용하지 않는다. 요리 목록과 선택적 구조화 레시피 JSON 파일을 메모리에 읽어 처리한다. 목표와 실제 데이터 계층의 차이를 아래에 구분해 기록한다.

## 문서 개정 이력

| 버전 | 날짜 | 변경 사항 |
| --- | --- | --- |
| 0.1 | 2026-09-30 | 제안서와 초기 인식·레시피 조사에 따른 설계 작성 |
| 0.2 | 2026-10-07 | Android 시제품·레시피 DB·TA 피드백 반영; 현재 구성요소와 제안 통합 구분 |
| 0.3 | 2026-10-09 | 아키텍처, 데이터 모델, 초안 인터페이스, 기술 선택과 통합 한계 정리 |
| 0.4 | 2026-10-20 | 구현된 앱·서버 통합, 버전 카탈로그, AI 결과 처리와 현재 소스·배포 경계 반영 |
| 0.5 | 2026-10-22 | 복원된 이름 기반 Android 흐름, 별도 ID 수정 API, Oracle/PostgreSQL 배포와 현재 스키마 기록 |
| 0.6 | 2026-11-03 | 기본 양념, 간략 요청, 재료 가용성 검사와 모델 호출 없는 거절을 개정 흐름에 반영 |
| 0.7 | 2026-11-03 | 사진 인식에 여러 프레임을 사용하는 동영상 촬영 모드 추가 |
| 0.8 | 2026-11-06 | Android AI 레시피 수정 연동, 레시피 이미지 지원, 요청·상태 처리 갱신 |
| 0.9 | 2026-11-20 | Iteration 3 DB·ID 추천 설계를 체크포인트 1fb701d의 YouTube 기반 요리 구조로 교체하고 외부 레시피 데이터 절차와 런타임 한계 기록 |
| 1.0 | 2026-11-20 | OpenRouter는 사전에 만든 요리 카탈로그에서 추천을 고르며 레시피 데이터셋을 구축·적재하지 않는다고 명확히 구분 |
| 1.1 | 2026-11-20 | 현재 서버 API 명세를 설계 문서에 통합 |

## 1. 시스템 구조

```mermaid
flowchart LR
    subgraph Android[Android 앱]
        UI[Jetpack Compose 화면] --> VM[ViewModel]
        VM <--> DS[(Preferences DataStore)]
        VM --> API[Retrofit / OkHttp]
        CAM[CameraX / 사진 선택기] --> FRAMES[이미지 준비 및 프레임 선택]
        FRAMES --> API
    end

    subgraph Server[서버 런타임]
        NG[nginx] --> FAST[Uvicorn / FastAPI]
        CATALOG[dishes.json 및 이름 데이터] --> FAST
        RECIPES[선택적 recipes.json] --> STORE[메모리 RecipeStore]
        STORE --> FAST
        VIDEOS[선택적 dish-videos.json] --> VSTORE[메모리 VideoStore]
        VSTORE --> FAST
        FAST --> VCACHE[메모리 영상·크레딧 캐시]
    end

    API -->|HTTP API| NG
    FAST -->|요리 추천·레시피 수정| LLM[OpenRouter 모델]
    FAST -->|설정된 경우 이미지 인식| VISION[Gemini 또는 OpenRouter Vision]
    FAST -->|영상 확인 및 메타데이터| YT[YouTube Data API v3]
    FAST -->|영상 후보 탐색| SEARCH[온라인 검색 모델]
    TOOLS[오프라인 연구·레시피 도구] -->|레시피·영상 JSON을 런타임 데이터 폴더에 복사| RECIPES
    TOOLS -->|검증된 영상 ID 스냅샷| VIDEOS
```

Android 앱은 Kotlin, Jetpack Compose와 ViewModel을 사용한다. 사용자·냉장고·즐겨찾기 상태는 기기의 Preferences DataStore에 보관한다. CameraX는 사진과 5초간 훑기 촬영을 처리하며, 갤러리 선택과 직접 입력도 지원한다. Retrofit/OkHttp가 인식·요리·레시피·영상 및 선택적 사용량 이벤트 요청을 서버로 보낸다.

서버는 Docker Compose에서 nginx 뒤의 FastAPI 애플리케이션으로 실행된다. 자체 관리하는 요리 카탈로그와 조회 데이터를 시작 시 파일에서 읽는다. 구조화 레시피 파일과 저장된 영상 스냅샷은 런타임 데이터 폴더에 연결하는 선택 파일이다. 이 체크포인트의 Compose 구성에는 SQL 데이터베이스가 없다.

OpenRouter는 요청 시 사용자의 냉장고 재료에 맞춰 사전에 구축된 요리 카탈로그에서 추천 후보를 선택한다. 카탈로그나 레시피 데이터셋을 새로 만들거나 적재하지 않는다. 별도 요청 경로는 이미 저장된 레시피 하나를 모델에 수정하게 할 수 있으며 원본은 유지된다. 재료 인식은 서버 설정에 따라 mock, Gemini 또는 OpenRouter vision provider를 사용한다. 영상 탐색은 온라인 검색 모델과 YouTube Data API v3 검증·메타데이터 조회를 조합한다. API 키는 서버 설정에만 두며 Android 앱에 포함하지 않는다.

근거: [Android 내비게이션](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/1fb701dac7875af43f6d35ce7af8094649a7bd45/android/app/src/main/java/com/example/mylittlechef/navigation/AppNavHost.kt), [Android 요리 API](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/1fb701dac7875af43f6d35ce7af8094649a7bd45/android/app/src/main/java/com/example/mylittlechef/data/remote/DishApi.kt), [서버 README](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/1fb701dac7875af43f6d35ce7af8094649a7bd45/server/README.md), [서버 구성 코드](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/1fb701dac7875af43f6d35ce7af8094649a7bd45/server/app/dishes/dependencies.py), [배포 문서](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/1fb701dac7875af43f6d35ce7af8094649a7bd45/deploy/README.md).

## 2. 데이터 모델과 레시피 데이터셋

### 기기 내 상태

Preferences DataStore는 닉네임, 조리도구, 알레르기 선택, 온보딩 완료 여부, 냉장고 재료, 즐겨찾기 요리 ID, 화면 설정, 사용량 데이터 설정 등 사용자·앱 상태를 저장한다. 레시피·영상 응답과 AI 수정 상태는 실행 중 ViewModel이 관리한다. 서버 계정이나 개인 데이터 동기화는 없다.

### 서버 파일 모델

| 파일 또는 저장소 | 내용과 역할 |
| --- | --- |
| `server/app/dishes/dishes.json` | 안정적인 요리 ID, 이름, 분류, 핵심 재료, 별칭과 재료 관계를 담은 자체 관리 카탈로그. 레시피 조리법이 아닌 요리 요약 데이터다. |
| `recipe_names.json`, `staples.json` | 추천 및 재료 색인에서 쓰는 재료 이름 매핑과 기본 상비 재료. |
| `DISH_RECIPES` (`schema: 1`) | 요리 ID를 키로 하는 선택 JSON 객체. 검증된 레시피에는 출처 영상 ID, 알려진 경우 인분, 재료 행(이름·수량·역할), 순서가 있는 조리 단계, 팁, 불확실한 항목, 자막 누락 표시와 출처 방식이 포함된다. |
| `DISH_VIDEOS` (`schema: 1`) | 요리 ID별 선택 영상 스냅샷. `fetched_at`과 YouTube 영상 ID를 보관하며, 30일이 지난 항목은 무시하고 API 메타데이터 제공 전에 ID를 다시 확인한다. |
| 메모리 저장소·캐시 | 레시피와 영상 파일은 서버 시작 시 읽힌다. 영상 결과와 레시피 영상의 제목·채널 크레딧은 최대 24시간 메모리에 캐시하며 파일에 다시 쓰지 않는다. |

런타임 레시피 객체는 요리 ID에 연결되고 출처 영상 ID 하나를 참조한다. YouTube 제목·채널명·썸네일은 레시피 파일에 보존하지 않고 YouTube Data API 응답에서 가져온다. 레시피 파일 스키마가 맞지 않거나 파일 키와 내부 요리 ID가 다르면 서버 시작이 실패한다. `DISH_RECIPES`를 설정하지 않으면 요리 추천은 가능하지만 상세 API에서 제공할 저장 레시피는 없다.

### YouTube 기반 레시피 데이터

별도 연구 절차가 YouTube 영상을 탐색·검증하고 Gemini 모델을 사용해 공개 영상 내용(또는 이전 레코드에서는 자막)에서 레시피를 구조화한다. YouTube Data API는 영상 메타데이터를 제공하고 영상이 존재·공개·임베드 가능한지 검증하는 데 사용하며 조리법 자체를 반환하지 않는다. 제3자 영상에서 파생한 레시피·영상 데이터는 Git 외부에 두고 서버에 수동 복사한다.

Iteration 4 기준 연구 데이터는 대상 요리 128개 중 구조화 레시피 124개와 고유 영상 353개에 해당하는 검증된 영상 링크 365개를 포함한다. 이는 데이터셋 커버리지 수치다. 모든 레시피가 완전하다는 뜻도, 해당 파일이 런타임 서버에 설정됐다는 뜻도 아니다.

**데이터베이스 상태:** 요구사항 문서는 DB 기반 레시피 카탈로그를 목표로 한다. 체크포인트 1fb701d의 런타임은 스키마를 검증하는 JSON 파일과 메모리 저장소를 사용한다. PostgreSQL, SQL 마이그레이션, DB importer, 자동 적재는 이 구현에 포함되지 않는다.

근거: [요리 카탈로그](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/1fb701dac7875af43f6d35ce7af8094649a7bd45/server/app/dishes/dishes.json), [레시피 저장소](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/1fb701dac7875af43f6d35ce7af8094649a7bd45/server/app/dishes/recipes.py), [레시피 스키마](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/1fb701dac7875af43f6d35ce7af8094649a7bd45/server/app/dishes/schemas.py), [레시피 수집 도구와 커버리지](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/1fb701dac7875af43f6d35ce7af8094649a7bd45/research/experiments/dish_recipes).

## 3. 요청 흐름과 알고리즘

| 흐름 | 체크포인트 동작 |
| --- | --- |
| 재료 인식 | 앱은 사진을 multipart `image`로, 하나의 냉장고에서 촬영한 2~15개 화면을 반복 필드 `images`로 `POST /analyze`에 보낸다. 훑기 모드는 5초 촬영 후 선명한 프레임을 골라 한 번의 인식 요청으로 보낸다. 서버가 후보를 반환하고 사용자가 검토·수정한 뒤 로컬 냉장고에 저장한다. |
| 요리 추천 | `POST /dishes/suggest`는 확인된 재료 이름을 받는다. 미리 만든 카탈로그를 파일에서 읽고, 기존 요리·재료 이름·핵심 재료·기본 상비 재료로 허용 선택지를 만든 뒤 모델에 목록 안에서 만들 수 있는 요리와 부족 재료를 고르게 한다. 모델은 기존 데이터에서 후보를 선택하며 레시피 레코드를 만들거나 저장하지 않는다. 서버는 허용되지 않은 요리명이나 중복 결과를 제거하고, 부족 재료 수로 결과를 정렬하며 동률은 모델 순서를 유지한다. 모델 호출 실패 시 규칙 기반 추천으로 대체하지 않는다. |
| 레시피 상세 및 보유 여부 | `POST /dishes/recipe`는 요리 ID와 현재 냉장고 재료 이름을 받는다. 저장 레시피와 각 재료의 `owned`, `assumed`, `unavailable` 상태를 반환한다. 저장 레시피가 없는 요리는 404를 반환한다. 앱은 레시피, 출처 영상 크레딧(가능한 경우), 재료 보유 상태와 조리 단계를 표시한다. |
| 요리별 AI 수정 | `POST /dishes/revise`는 요리 하나의 ID와 현재 재료 이름을 받는다. 부족 재료가 없으면 모델을 호출하지 않는다. 그 외에는 수정을 요청하고 원본은 유지하며, 응답의 재료·변경 참조를 원본과 대조해 `revised`, `refused`, `failed` 중 하나로 반환한다. |
| 영상 탐색과 재생 | `POST /dishes/videos`는 최신 저장 영상 스냅샷이 있으면 이를 사용하고 YouTube Data API v3로 ID를 확인한다. 없거나 오래된 경우 온라인 검색 모델이 후보를 찾고 YouTube API가 공개·임베드 가능 여부를 확인한다. 응답에는 ID, 최신 제목·채널명·썸네일과 검색 URL이 포함된다. 앱은 선택 영상을 임베드하고 다른 영상을 보여주거나 YouTube 검색을 연다. |
| 재료 추천 | `POST /recipes/ingredient-suggestions`는 요리 카탈로그와 재료 색인을 이용해 더 많은 요리를 완성하게 하는 재료를 정렬한다. `GET /recipes/ingredients`는 재료 이름 자동 완성을 제공한다. |
| 선택적 사용량 텔레메트리 | 서버 설정과 앱 내 설정이 켜져 있으면 `POST /telemetry/events`로 사용량 이벤트 묶음을 보낸다. 서버는 이벤트 요약을 JSONL 파일에 추가할 수 있으며 레시피·냉장고 데이터와 분리한다. |

## 4. API 명세

FastAPI는 `/openapi.json`에 API 스키마를 생성하며 `/docs`, `/redoc`에서 대화형 문서를 제공한다. 아래는 체크포인트 `1fb701d`에 구현된 파일·메모리 기반 런타임 명세다.

| 메서드와 경로 | 요청과 응답 요약 |
| --- | --- |
| `GET /dishes` | 요리 ID, 이름, 분류, 핵심 재료, 별칭으로 구성된 카탈로그와 개수 |
| `POST /dishes/suggest` | 재료 이름 1~60개(각 최대 20자)를 받아 기존 카탈로그에서 추천. 보유·부족 재료와 선택적 썸네일·검색 정보를 반환하며 새 레시피를 만들거나 저장하지 않음 |
| `POST /dishes/adapt` (deprecated) | 이전 클라이언트를 위한 대체 재료 API |
| `GET /dishes/{dish_id}/recipe` | 저장된 출처 레시피와 영상 출처, 재료, 조리 단계, 팁 반환 |
| `POST /dishes/recipe` | 요리 ID와 선택적 재료 목록을 받아 저장된 레시피 및 `owned`·`assumed`·`unavailable` 재료 상태 반환 |
| `POST /dishes/revise` | 요리 ID와 재료 이름 1~60개를 받아 원본, 재료 상태, `revised`·`refused`·`failed` 결과 반환. 수정본은 원본을 덮어쓰지 않음 |
| `POST /dishes/videos` | 요리 ID를 받아 영상 ID, 제목, 채널, 썸네일, 검색 URL 및 `stored`·`discovered` 출처 반환 |
| `POST /analyze` | multipart `image` 1개 또는 `images` 2~15개. JPEG·PNG·WebP·HEIC·HEIF 지원, 파일당 16 MiB 및 총합 15 MiB 제한. 인식 후보 이름·원문·신뢰도 반환 |
| `GET /vision/capabilities` | 인식 제공자 모드와 검토 기능 정보 반환 |
| `POST /analyze/review` | JPEG·PNG·WebP 이미지 입력을 받아 인식 후보와 검토 상태·신뢰도 기준 반환 |
| `GET /recipes/ingredients` | 재료 자동 완성용 이름 목록 반환 |
| `POST /recipes/ingredient-suggestions` | 최대 60개 재료 이름을 받아 완성 가능한 레시피·요리 수에 따른 재료 추천 반환 |
| `POST /telemetry/events` | 설치·세션 ID, 앱 버전, 최대 100개 이벤트를 받고 HTTP 202와 수락 수 반환 |
| `GET /health`, `GET /ready` | 생존 상태와 준비 상태 반환. 준비 상태에는 비어 있지 않은 요리 카탈로그 필요 |


입력 검증 오류는 보통 422, 모델·외부 서비스 오류는 502, 제공자 설정 오류는 503이다. 이미지 크기 초과는 413, 미지원 형식은 415다. 레시피가 없으면 상세 조회 및 레시피 응답은 404를 반환한다. 예전 API Reference에 있던 `/recipes/recommend`, `/recipes/recommendations`는 이 체크포인트에 구현되어 있지 않다. 정확한 스키마는 실행 중인 서버의 OpenAPI 문서를 기준으로 한다.
## 5. 상태, 오류 처리 및 한계

- 프로필·냉장고 재료·즐겨찾기·화면 설정·사용량 설정은 기기에 보관한다. 레시피·영상 응답과 AI 수정 상태는 활성 ViewModel에서 관리한다.
- 카메라 권한을 거부해도 직접 입력이나 갤러리 선택을 할 수 있다. 인식 결과는 사용자가 저장하기 전까지 임시 후보로 남는다.
- 요리 추천과 AI 수정은 설정된 모델 provider에 의존한다. 실패는 API 오류로 전달되고 지원되는 화면에서 재시도할 수 있다.
- YouTube 출처 크레딧 조회가 실패해도 레시피는 제공할 수 있지만 제목·채널은 비어 있을 수 있다. 영상 탐색 실패는 레시피 조회와 별도로 처리된다.
- 카탈로그와 선택 JSON은 서버 시작 때 메모리에 적재된다. 외부 파일 변경을 적용하려면 서버를 재시작해야 하며 온라인 DB 갱신 경로는 없다.
- 레시피 데이터는 일부 항목이 빠질 수 있고 모델 수정은 검증된 조리법이 아니다. 체크포인트의 요리 추천은 조리도구·알레르기 제한을 반영하지 않는다.
- 데모 서버에는 사용자 인증과 일반 API rate limit이 없다. 인증 키는 서버에만 둔다. HTTP는 데모 서버 IP와 localhost에만 허용하며, 다른 운영 호스트에는 HTTPS 설정이 필요하다.

## 6. 배포와 설계 결정

| 결정 | 이유와 경계 |
| --- | --- |
| 개인 상태를 기기에 저장 | 서버 계정 없이 냉장고·프로필·즐겨찾기를 공유 요리 데이터와 분리한다. |
| 런타임 요리 목록과 레시피는 파일 사용 | 작은 읽기 전용 데이터 입력을 서버 시작 시 스키마 검증한다. 대용량 파일은 외부 디렉터리에서 mount하며 소스 저장소에는 넣지 않는다. 요구사항의 DB 목표와 구분한다. |
| YouTube 메타데이터를 실시간 조회 | 레시피 파일은 영상 ID만 보유하고 제목·채널은 영구 저장하지 않고 임시 조회·캐시한다. |
| 서버가 AI provider 관리 | APK에서 API 키를 분리하고 mock/live provider를 서버 설정으로 선택한다. |
| Compose 배포에 DB 서비스 없음 | nginx가 FastAPI/Uvicorn 한 서비스에 요청을 전달한다. 레시피·영상 파일은 읽기 전용으로 연결하고 선택 텔레메트리 디렉터리만 쓰기 가능하게 둔다. |

체크포인트 배포는 nginx와 FastAPI/Uvicorn을 Docker Compose로 실행하며 DB 서비스·인증·일반 API rate limit은 없다. 팀 데모는 80번 포트에서 HTTP를 사용한다. 런타임 키는 보호된 환경 파일로 전달하고 레시피·영상 데이터는 소스 checkout과 별도로 제공한다.

체크포인트의 검증은 [[Testing Documentation|Testing-Documentation-ko]], API 계약은 ], 데이터 수집·평가 이력은 [[Research Records|Research-Records]]를 참고한다.
