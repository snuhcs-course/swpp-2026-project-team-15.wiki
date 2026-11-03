# API Reference — 한국어

**Team 15 · 2026-10-22 · v0.5**

**언어:** [[English|API-Reference]] · [[한국어|API-Reference-ko]]

Android 앱은 사진 인식과 이름 기반 추천을 사용한다. 서버에는 기여자의 ID 기반 필터링·수정 계약도 별도로 있다. 기준 소스는 [`1962267`](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/19622674c5f0bef9fa14ae57cf98386f94a95293)이다. 구조는 [[설계 문서|Design-Documentation-ko]], 측정 결과는 [[테스트 문서|Testing-Documentation-ko]]를 참고한다.

## 개정 이력

| 버전 | 날짜 | 주요 변경 |
| --- | --- | --- |
| 0.5 | 2026-10-22 | 배포 계약 재생성, 이름 기반 앱·별도 ID API·readiness·실제 오류 반영. 이전 reference 개정은 Wiki 이력에 보존한다. |
| 0.6 | 2026-11-03 | ID 추천 API의 개정 확인·기본 양념 목록·설정은 영문판에만 반영 |
| 0.7 | 2026-11-03 | `POST /analyze`의 `images`(2–15장), 한도·오류 코드 추가, 계약 재생성. |

## 앱 사용 순서

1. multipart 필드 `image`로 `POST /analyze`에 사진을 보내거나, 같은 냉장고의 장면 2–15장을 반복 필드 `images`로 보낸다(앱의 동영상 모드는 5초 훑기에서 선명한 프레임을 보낸다). 여러 장은 모델 요청 한 번으로 인식해 후보 하나로 합치며 응답 형식은 같다. 한도는 요청당 15장·합계 15 MiB, 한 장당 16 MiB이고 `image`와 `images`는 함께 보낼 수 없다. 반환 후보를 수정·확인한 뒤 확정 이름을 로컬 냉장고에 저장한다.
2. 이름을 `POST /recipes/recommend`에 보낸다. 응답에는 레시피 정보·재료 이름·단계·부족 이름·서버가 가정한 기본 양념이 있다.
3. 기존 Recipe 모델을 표시하고 즐겨찾기 ID를 로컬에 보존한다. 객체는 ViewModel의 `seen` map에 있으며 재시작 뒤 ID로 원본을 자동 복원하지 않는다.

```json
{"ingredients":["달걀","대파","밥"],"max_missing":3,"limit":20}
```

`ingredients`는 필수다. `max_missing`은 기본 3(0–5), `limit`은 기본 20(1–100)이다. 이름 경로는 설정된 동의어·준비 가능한 형태를 확장하고 기본 양념 10개를 가정한다. 냉장고 재료가 최소 하나 일치해야 하며 부족 수·냉장고 일치 수 내림차순·ID 순으로 정렬한다. LLM 수정은 호출하지 않는다.

원작 앱은 이전 갱신 Job의 취소를 요청하고 `runCatching` 실패를 빈 목록으로 바꾼다. 별도 추천 오류 상태·generation guard는 없다. API client read timeout은 60초다. nginx의 upstream 연속 읽기 사이 대기는 이름 경로 30초, 인식·ID 수정 경로 210초다.

## 별도 ID 추천 API

`POST /recipes/recommendations`는 `ingredient_ids`와 선택적인 `revision_limit`(기본 3, 범위 1–5)을 받는다. 일치하는 서버 데이터셋의 등록 ID여야 하며 중복은 제거한다. 현재 앱은 이 endpoint를 호출하지 않는다. `/recipes/catalog`·`/recipes/source/{recipe_id}`·`X-Ingredient-Catalog`는 현재 API에 없다.

이 정책은 물만 기본 보유로 가정하고 물·타입이 확정된 양념을 집계에서 제외하며 일반 일치 ≥2 또는 주재료 일치 ≥1로 후보를 고른다. 필터링된 전체 후보를 반환하고 선택한 후보에 제한된 순차 수정을 시도한다. 서버 배열 순서는 client 표시 정렬 계약이 아니다.

| 수정 상태 | 의미 |
| --- | --- |
| `revised` | 구조화된 수정 결과를 반환했다. |
| `refused` | 모델이 수정을 거절했다. |
| `failed` | 시도한 후보가 실패했다. 허용된 오류 정보가 응답에 있다. |
| `not_attempted` | 선택 한도 밖이거나 공통 실패 뒤 중단했다. |

HTTP 200에도 수정 실패가 포함될 수 있다. 응답은 원본을 유지한다. 구조 parsing은 재료 실현 가능성·원본 참조 의미·알레르기·조리 안전성을 검증하지 않는다. 개별 실패는 다음 후보로 진행하고 인증·설정·한도·provider 공통 실패는 나머지 계획을 중단한다. 자동 유료 재시도·조용한 mock 전환은 없다. Mock vision은 fixture 재생, mock revision은 표시된 거절이다.

## Health와 실제 오류

| 경로·조건 | 실제 동작 |
| --- | --- |
| `GET /health` | API 응답 시 200. DB·AI는 검사하지 않는다. |
| `GET /ready` | 물 ID204가 존재하고 비어 있지 않은 완전한 원본을 읽으면 200, 준비되지 않았으면 503. AI는 호출하지 않는다. |
| 인식 입력 | 지원하지 않는 MIME 415, 빈 파일 422, 이미지 16 MiB 초과 413. nginx도 전체 요청 body를 16 MiB로 제한한다. |
| 인식 provider | 인식 실패 502, 일시적인 provider 사용 불가 503. |
| ID 추천 입력 | 미등록 ID·잘못된 수정 한도 422. |
| ID 원본 준비 | 원본 조회·검증 불가 503. |
| nginx AI 빈도 제한 | IP별 빈도 초과 429. 연결 수 제한은 별도의 기본 503 응답을 사용한다. |

`/ready`의 503·이미지 크기 413 등 일부 실제 상태는 OpenAPI에 명시하지 않았다. 생성 표에는 선언된 응답만 나온다. Python validator의 ID 중복 제거·수정 필드 일관성도 schema 표현 외에 적용된다.

## 대화형 문서와 공통 계약

배포 개발 서비스는 HTTP 80번이며 도메인·TLS는 release 전환 단계다. 설정한 서버 base URL에 `/docs`·`/redoc`·`/openapi.json`을 붙여 문서를 연다. Schema 확인에는 유료 요청이 필요하지 않다.

[로컬 snapshot](api/openapi.json)은 실제 app factory에서 원본 데이터 조회·provider 호출 없이 결정적으로 생성한다. 계약 원본은 route/schema 선언이다. endpoint/model 생성 표는 [[영문 API Reference|API-Reference]]의 Generated API contract / Generated model schemas를 공통으로 사용하며 설명은 한영으로 유지한다.

근거: [경로](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/recipes/router.py), [schema](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/recipes/schemas.py), [인식 경로](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/vision/router.py), [이름 정책](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/recipes/constants.py), [ID 서비스](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/recipes/recommendations.py), [health](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/main.py), [nginx](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/deploy/nginx.conf).

현재 개발 서버: [Swagger UI](http://158.101.141.165/docs) · [OpenAPI JSON](http://158.101.141.165/openapi.json).
