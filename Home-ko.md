# My Little Chef

**언어:** [[English|Home]] · [[한국어|Home-ko]]

작은 가구에서 요리하는 사용자를 위한 사진 보조 재료 관리·레시피 추천 앱이다.

**SNU SWPP Fall 2026 · Team 15**

## 프로젝트 문서

* [[요구사항 및 명세서|Requirements-and-Specifications-ko]] — 제품 약속·스토리·AC·UI 흐름.
* [[설계 문서|Design-Documentation-ko]] — 현재 구조·모델·인터페이스·결정.
* [[테스트 문서|Testing-Documentation-ko]] — 계획·측정 결과·한계.
* [[Project Management|Project-Management]] — 팀 일정·진행 상태(기존 영문).
* [[Research Records|Research-Records]] — 기존 연구·DB 기록을 찾는 진입점(영문).

SWPP 필수 문서의 주 언어는 영문이다. 현재 구현 관련 한국어 문서는 영문과 같은 소스 기준을 설명하며, 별도 번역이 없는 팀/과거 기록은 원문으로 연결한다.

## 현재 구현 — Iteration 2

사진/갤러리 입력, 후보 확인·저장, catalog ID 매핑, 추천, 원본/AI 상태, 정렬·즐겨찾기를 연결했다. [[구현 기록|Iteration-2-Implementation-Notes-ko]]에서 흐름과 한계를 확인한다.

PR11은 서버/Android CI를 통과했으나 main 병합 전이다. 도구/알레르기 필터·권위 있는1인분 환산·출처 URL은 미완성이다. 요구사항은 완성 제품의 약속이지 현재 전부 구현했다는 주장이 아니다.

## AI 협업 보고서

* [[Iteration 1|AI-Collaboration-Report-Iteration-1-ko]] — 당시 팀 보고서; prompt log는 보고서 안에서 연결.

Iteration2 팀 보고서는 아직 없다. 개인 초안을 최종 팀 보고서로 제시하지 않는다.

## 상세 자료

[[API Reference|API-Reference-ko]]는 설계 아래에서 사용 순서·공통 OpenAPI 계약을 설명한다. 팀 절차의 기존 공개 기록은 [[Project Management|Project-Management]]에서 확인한다. Research Records는 당시 pipeline 비교/vision 연구/DB prototype3개를 보존한다. 과거 설계는 Wiki 이력에서 찾고 이전 Iteration2 설계 URL은 최신 문서로 안내한다.

## 외부 링크

[코드 저장소](https://github.com/snuhcs-course/swpp-2026-project-team-15) · [Figma](https://www.figma.com/design/bxDeYMiAzC9LY7oHNj2OQV/my-little-chef?t=4IKrs5VSkKNKfJMZ-1)
