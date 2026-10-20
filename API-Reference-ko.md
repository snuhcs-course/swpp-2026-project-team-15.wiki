# API Reference — 한국어

**언어:** [[English|API-Reference]] · [[한국어|API-Reference-ko]]

이 문서는 현재 Android client가 서버 API를 사용하는 순서와 주의사항을 설명한다. [[설계 문서|Design-Documentation-ko]]와 [[테스트 문서|Testing-Documentation-ko]]에서 구조·검증을 확인한다.

## 사용 순서

1. `POST /analyze`의 multipart `image`에 사진을 보낸다. 결과는 아직 미확정 이름이며 사용자가 수정·확인한 뒤 저장한다.
2. `GET /recipes/catalog`에서 version과 ID/이름을 읽는다. 클라이언트는 trim·대소문자 무시 정확 일치 후 달걀→계란 fallback을 사용하며 미매핑을 공개한다.
3. `POST /recipes/recommendations`에 ingredient_ids와 선택적인 revision_limit을 보내고 X-Ingredient-Catalog에 catalog version을 전달한다. Android는 header를 보내지만 현재 서버에서는 생략 가능하다.
4. 원본을 revised/refused/failed/not_attempted와 분리한다. HTTP200이 AI 수정 성공을 뜻하지 않고 서버 배열이 표시 정렬 계약도 아니다.
5. `GET /recipes/source/{recipe_id}`로 AI 재호출 없이 즐겨찾기 원본을 복원한다. `/recipes/recommend`는 다른 양념 정책을 가진 옛 이름 기반 endpoint다.

통합 정책은 물만 기본 보유로 가정한다. 현재560재료와 구형701재료 catalog 사이의 ID를 복사하면 안 된다. Vision mock은 fixture 재생, revision mock은 표시된 거절이다.

## 대화형 문서와 공통 계약

서버 실행 후 해당 base URL의 `/docs`(Swagger UI), `/redoc`, `/openapi.json`을 열 수 있다. 공개 배포 서버가 존재한다는 뜻은 아니다.

[OpenAPI snapshot](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-15/api/openapi.json)은 실제 app factory에서 요청·AI 호출·개인 DB 조회 없이 생성한다. 필드명·타입·원문 description과 endpoint/model 표는 [[영문 페이지|API-Reference]]의 Generated API contract / Generated model schemas를 **공통 원본**으로 사용한다. 한국어 페이지에 같은26개 model 표를 수작업 복제하지 않는다. 설명은 한국어로 제공하지만 계약 식별자와 schema 자체를 자연어 번역하지 않는다.

Python 생성은 schema 구조를 JSON/Markdown으로 결정적으로 변환한다. 계약 변경 시 route/schema 선언을 고치고 재생성해야 한다. 한영 설명을 자동 번역하는 도구가 아니다.

## 실제 오류와 선언의 차이

현재 handler는 catalog 변경409, 미등록 ID/잘못된 revision limit422, 없는 원본404, 사용할 수 없는 catalog/source503을 반환한다. 사진 분석은 지원하지 않는 형식415, 빈 파일422, provider 실패502/503을 구분한다. 일부 오류는 OpenAPI에 명시되어 있지 않으므로 생성된 응답 표가 실제 동작 전체를 설명한다고 볼 수 없다. 누락된 선언은 코드 문서화 보완 항목이다.

Python validator의 결과 필드 일관성·ID 중복 제거 등도 schema만으로 모두 설명되지 않는다. 형식 검증은 의미·조리 안전 검증이 아니다.

## 기준

영문과 같은 feature commit `236a6055e87f472056b6976ff2fdf987a03431b2` 기준이다. 원본 schema 해시·app metadata version·정확한 모델은 공통 계약 표에서 확인한다. main 병합 전이며 실제 실행 결과는 [[테스트 문서|Testing-Documentation-ko]]를 따른다.
