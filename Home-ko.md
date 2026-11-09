# My Little Chef

**언어:** [[English|Home]] · [[한국어|Home-ko]]

소규모 가구를 위한 사진 기반 냉장고 재료 관리·레시피 탐색 앱.
**SNU SWPP Fall 2026 · Team 15**

## 문서 안내

| 문서                                                   | 내용                                       |
| ------------------------------------------------------ | ------------------------------------------ |
| [요구사항 및 명세](Requirements-and-Specifications-ko) | 제품 목표·사용자 이야기·AC·비기능 요구사항 |
| [사용자 흐름](User-Flow-ko)                            | 현재 화면·사용자 동작·전이                 |
| [설계 문서](Design-Documentation-ko)                   | Android/서버 구조·DB·API·설계 선택         |
| [테스트 문서](Testing-Documentation-ko)                | 계획·재현 방법·날짜별 결과                 |
| [Project Management](Project-Management)               | 일정·회의 기록·iteration 관리              |
| [Research Records](Research-Records)                   | 과거 비교 실험과 prototype 근거            |

## 현재 구현 — Iteration 3

앱은 사진 또는 짧은 동영상으로 재료를 인식하고, 사용자가 후보를 확인·수정한 뒤 냉장고에 저장한다. 재료 추가·삭제와 상비 재료 설정을 지원하며, 냉장고·프로필·온보딩·즐겨찾기 ID는 DataStore에 저장한다.

이름 기반 API로 레시피 추천·상세 조회·정렬·즐겨찾기를 제공하고, 레시피 이미지와 추가 구매 재료 추천도 지원한다. 사용자가 명시적으로 요청하면 ID 기반 API로 AI 레시피 수정(Revision)을 수행하고, 상세 화면에서 원본과 AI 제안을 비교할 수 있다.

서버는 Oracle ARM의 nginx·FastAPI/Uvicorn·PostgreSQL 구조를 사용하며, OpenRouter를 통해 이미지 인식과 AI 수정을 수행한다. 조리도구·알레르기 정보는 로컬에 저장되지만 현재 추천 요청에는 반영되지 않는다. AI 제안은 조리 안전성이나 알레르기 적합성이 검증된 결과가 아니다.

구현 기준: 2026-11-06 `main` 커밋 [41b2b7c](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/41b2b7c7248894240d65974dbf8b2e06e65a5b09). 구현·테스트 결과와 미완성 요구사항, API 명세 등은 [[설계 문서|Design-Documentation-ko]], [[테스트 문서|Testing-Documentation-ko]], [[API Reference|API-Reference-ko]]에서 구분해 기록한다.

## AI 협업 보고서

- [[Iteration 1|AI-Collaboration-Report-Iteration-1-ko]] — 팀 보고서와 기여자 입력 기록.
- [[Iteration 2|AI-Collaboration-Report-Iteration-2-ko]] — 팀 보고서와 기여자 입력 기록.
- [[Iteration 3|AI-Collaboration-Report-Iteration-3-ko]] — 팀 보고서와 기여자 입력 기록.
- Iteration 4 팀 보고서: iteration 종료 시 작성.

## 자료

[코드와 실행 안내](https://github.com/snuhcs-course/swpp-2026-project-team-15) ·
[Figma](https://www.figma.com/design/bxDeYMiAzC9LY7oHNj2OQV/my-little-chef?t=4IKrs5VSkKNKfJMZ-1)
