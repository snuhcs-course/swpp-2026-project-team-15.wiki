# 사용자 흐름

**언어:** [[English|User-Flow]] · [[한국어|User-Flow-ko]]

팀원 원래 앱 동작을 유지한 `1962267` 기준이다. SM-S936N 실기기(Android16/API36)에서
설치한 cloudTest 앱을 실제로 탐색하며 촬영했다. 임시 mock 서버와 DemoChef·합성 사진·
데모 레시피를 사용했다. 카메라 권한 화면은 갤러리/직접 입력 대체 경로이며,
합성 사진은 갤러리에서 선택했다. 실제 모델 평가·UAT 결과는 아니다.

## 화면 전이

```mermaid
flowchart TD
    A[Onboarding / Profile] --> B[Fridge]
    B -->|Add ingredients| C[Camera / Gallery]
    C -->|Photo selected| D[Review candidates]
    C -->|Manual entry| E[Manual input]
    D -->|Confirm and save| B
    D -->|Retake| C
    D -->|Add / correct| E
    D -->|Recognition failed| E
    E -->|Save| B
    B -->|Recipe tab| F[Recipe list]
    F -->|More button| G[Recipe detail]
    F -->|Save / Favorite tab| H[Favorites]
    H -->|More button| G
    F -->|Sort menu| F
```

[요구사항](Requirements-and-Specifications-ko)은 목표와 AC,
이 페이지는 현재 UI, [설계](Design-Documentation-ko)는 API·저장 경계를 설명한다.

## 사용 순서

| 단계 | 사용자 동작과 결과 |
| --- | --- |
| 1. 첫 실행 | 별명 입력 → 도구/알레르기 선택 또는 건너뛰기 → 시작하기. |
| 2. 냉장고 | **재료 추가**로 촬영·갤러리·직접 입력을 시작한다. |
| 3. 사진 | 촬영하거나 갤러리 아이콘으로 사진을 선택한다. 필요한 카메라 권한을 허용한다. **동영상**을 고르면 5초 동안 냉장고를 훑고, 선명한 프레임을 함께 인식한다. |
| 4. 후보 확인 | 후보를 수정·삭제·추가한다. **냉장고에 반영**을 눌러야 저장된다. |
| 5. 저장된 냉장고 | 확인한 재료 이름이 선반에 표시되고 로컬에 저장된다. |
| 6. 추천 | **레시피** 탭에서 이름 API의 결과를 보고 정렬하거나 저장한다. |
| 7. 상세 | 카드 제목이 아니라 오른쪽 **more** 아이콘을 눌러 재료와 단계를 연다. |
| 8. 즐겨찾기/프로필 | **즐겨찾기**와 **내 정보**에서 저장 항목과 프로필을 확인한다. |

### 첫 실행과 재료 입력

| 별명 입력 | 빈 냉장고 | 촬영/갤러리 |
| --- | --- | --- |
| <img src="images/user-flow-01-onboarding.png" width="240" alt="별명 입력 화면"> | <img src="images/user-flow-02-fridge-empty.png" width="240" alt="빈 냉장고와 재료 추가"> | <img src="images/user-flow-03-capture.png" width="240" alt="촬영·갤러리·직접 입력"> |

### 후보 확인과 추천

| 저장 전 확인 | 저장된 냉장고 | 레시피 목록 |
| --- | --- | --- |
| <img src="images/user-flow-04-review.png" width="240" alt="저장 전 계란 후보 확인"> | <img src="images/user-flow-05-fridge-saved.png" width="240" alt="확인한 계란을 냉장고에 저장"> | <img src="images/user-flow-06-recipes.png" width="240" alt="원래 레시피 목록과 정렬 메뉴"> |

### 상세·즐겨찾기·프로필

| 레시피 상세 | 즐겨찾기 | 내 정보 |
| --- | --- | --- |
| <img src="images/user-flow-07-detail.png" width="240" alt="원래 레시피 재료와 단계"> | <img src="images/user-flow-08-favorites.png" width="240" alt="즐겨찾기에 저장된 레시피"> | <img src="images/user-flow-09-profile.png" width="240" alt="저장된 데모 프로필"> |

## 현재 동작의 경계

- 인식 실패 시 직접 입력할 수 있고, **다시 찍기**로 촬영에 돌아간다. 확인 전 후보는 저장 재료와 별도다.
- 도구·알레르기는 저장하지만 현재 이름 기반 추천 필터에는 적용하지 않는다.
- 추천 요청 실패는 빈 목록으로 처리하며 별도 오류/재시도 상태로 표시하지 않는다.
- 즐겨찾기 ID는 저장되지만 상세 객체는 현재 세션의 seen 캐시에서 찾는다.
- 원본/AI 수정 전환은 없다. ID 기반 수정 API는 현재 앱과 별도 서버 기능이다.

재현 가능한 검증은 [[테스트 문서|Testing-Documentation-ko]], 이전 통합 UI는
[[Iteration2 기록|Iteration-2-Implementation-Notes-ko]]에서 확인한다.
