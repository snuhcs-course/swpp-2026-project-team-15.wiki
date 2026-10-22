# My Little Chef

**언어:** [[English|Home]] · [[한국어|Home-ko]]

소규모 가구를 위한 사진 기반 냉장고 재료 관리·레시피 탐색 앱.
**SNU SWPP Fall 2026 · Team 15**

## 문서 안내

| 문서 | 내용 |
| --- | --- |
| [요구사항 및 명세](Requirements-and-Specifications-ko) | 제품 목표·사용자 이야기·AC·구현 상태 |
| [사용자 흐름](User-Flow-ko) | 현재 화면·사용자 동작·전이 |
| [설계 문서](Design-Documentation-ko) | Android/서버 구조·DB·API·설계 선택 |
| [테스트 문서](Testing-Documentation-ko) | 계획·재현 방법·날짜별 결과 |
| [Project Management](Project-Management) | 일정·회의 기록·iteration 관리 |
| [Research Records](Research-Records) | 과거 비교 실험과 prototype 근거 |

## 현재 구현 — Iteration 3

앱은 사진의 재료 후보를 사용자가 확인·저장한 뒤 기존 이름 기반 API로 레시피
목록·상세·정렬·즐겨찾기를 제공한다. 냉장고·프로필·온보딩·즐겨찾기 ID는 팀원의
DataStore 구현을 사용한다. 현재 앱에는 원본/AI 제안 전환이나 카탈로그 ID 매핑이 없다.
팀원의 ID 기반 레시피 수정 API는 별도 서버 기능으로 유지한다.

개발 서버는 Oracle ARM에서 nginx·FastAPI/Uvicorn·PostgreSQL로 실행된다.
실제 사진 인식은 OpenRouter, 로컬/CI 테스트는 mock을 사용한다.
[[설계|Design-Documentation-ko]]와 [[API Reference|API-Reference-ko]]를 참고한다.

**기준:** 2026-10-22 source/배포 candidate `1962267`,
[PR12](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/12)는 열려 있다.
이전 PR11은 병합됐다. 현재 구현·아직 구현하지 않은 요구사항·
[[Iteration2 기록|Iteration-2-Implementation-Notes-ko]]를 구분한다.

## AI 협업 보고서

- [[Iteration1|AI-Collaboration-Report-Iteration-1-ko]] — 팀 보고서와 기여자 입력 기록.
- Iteration2 팀 보고서: 게시할 최종 자료 미제공.
- Iteration3 팀 보고서: iteration 종료 시 작성.

## 자료

[코드와 실행 안내](https://github.com/snuhcs-course/swpp-2026-project-team-15) ·
[Figma](https://www.figma.com/design/bxDeYMiAzC9LY7oHNj2OQV/my-little-chef?t=4IKrs5VSkKNKfJMZ-1)
