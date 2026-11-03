# User Flow

**Languages:** [[English|User-Flow]] · [[한국어|User-Flow-ko]]

Current contributor app, source `1962267`. Screens below were captured by navigating
the installed cloudTest app on an SM-S936N phone (Android 16/API36) with a temporary,
controlled mock backend. DemoChef, the photo and recipe are synthetic test inputs.
The camera permission screen demonstrates gallery/manual fallback; the synthetic photo
was selected from the gallery. These are app screenshots, not live-model/UAT results.

## Navigation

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

[Requirements](Requirements-and-Specifications) define the intended product and AC;
this page records implemented UI. [Design](Design-Documentation) explains the API/storage boundaries.

## Walkthrough

| Step | Action and visible result |
| --- | --- |
| 1. First launch | Enter a nickname, choose/skip tools and allergies, then finish onboarding. |
| 2. Fridge | Use **재료 추가** to begin capture or manual entry. |
| 3. Photo | Capture a photo or use the gallery icon. Grant camera permission when needed. Choose **동영상** to sweep the fridge for 5 s; the sharpest frames are recognised together. |
| 4. Review | Edit/remove/add candidates. **냉장고에 반영** saves; recognition alone does not. |
| 5. Saved fridge | Confirmed names appear on the shelves and persist locally. |
| 6. Recipes | Open **레시피**; the name-based API supplies results. Use the sort menu or save a recipe. |
| 7. Detail | Tap the card's **more** icon, not its title, to open ingredients and steps. |
| 8. Favorites / profile | Switch to **즐겨찾기** or **내 정보** to inspect saved IDs/profile. |

### First launch and ingredient entry

| Onboarding | Empty fridge | Capture / gallery |
| --- | --- | --- |
| <img src="images/user-flow-01-onboarding.png" width="240" alt="Nickname onboarding"> | <img src="images/user-flow-02-fridge-empty.png" width="240" alt="Empty fridge with add button"> | <img src="images/user-flow-03-capture.png" width="240" alt="Capture screen with gallery and manual entry"> |

### Review and recipe results

| Review before save | Saved fridge | Recipe list |
| --- | --- | --- |
| <img src="images/user-flow-04-review.png" width="240" alt="Review detected egg before saving"> | <img src="images/user-flow-05-fridge-saved.png" width="240" alt="Confirmed egg stored in fridge"> | <img src="images/user-flow-06-recipes.png" width="240" alt="Original recipe list and sorting menu"> |

### Detail, favorites and profile

| Recipe detail | Favorites | Profile |
| --- | --- | --- |
| <img src="images/user-flow-07-detail.png" width="240" alt="Original recipe ingredient and step detail"> | <img src="images/user-flow-08-favorites.png" width="240" alt="Saved recipe in favorites"> | <img src="images/user-flow-09-profile.png" width="240" alt="Persisted demo profile"> |

## Current behavior boundaries

- Recognition failure offers manual input; **다시 찍기** returns to capture. Candidate edits stay separate until saved.
- Tools/allergies are stored but do not yet filter the name-based recommendation results.
- Recipe request failure currently produces an empty list; it is not shown as a separate error/retry state.
- Favorite IDs persist, but detail objects come from the current session's seen cache.
- There is no original/AI revision toggle. The server ID-based revision API is separate from this app flow.

See [[Testing Documentation|Testing-Documentation]] for reproducible tests and
[[Iteration2 checkpoint|Iteration-2-Implementation-Notes]] for the superseded integration UI.
