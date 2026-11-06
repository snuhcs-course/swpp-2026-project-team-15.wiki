# My Little Chef — Requirements and Specifications

**Team 15 · Iteration 3 · 2026-11-06 · version 0.7**

**Languages:** [[English|Requirements-and-Specifications]] · [[한국어|Requirements-and-Specifications-ko]]

The Korean companion reflects the same Iteration 3 requirements (version 0.7).

**Scope:** The requirements below describe the intended product. Implementation and testing details are documented separately.

**Implementation checkpoint:** 2026-11-06 · Iteration 3 · `main` at commit [41b2b7c](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/41b2b7c7248894240d65974dbf8b2e06e65a5b09).

## Document Revision History

| Version | Date       | Changes                                                                                                                           |
| ------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------- |
| 0.1     | 2026-09-30 | Initial requirements based on the proposal and early research: target users, ingredient registration, and recipe recommendations. |
| 0.2     | 2026-10-07 | Updated the scope using the Iteration 1 prototype, recipe data, and TA feedback on one-person meals and practical constraints.    |
| 0.3     | 2026-10-09 | Refined six mandatory user stories, candidate features, and the UI flow.                                                          |
| 0.4     | 2026-10-20 | Integrated behavior and requirement/verification gaps; preserved original stories/AC                                              |
| 0.5     | 2026-10-20 | Clarified publication status, current source and illustrated UI behavior; no story/AC changes                                     |
| 0.6     | 2026-10-22 | Updated current implementation status, contributor user flow and Oracle deployment checkpoint; retained stories/AC                |
| 0.7     | 2026-11-06 | Refined user stories and acceptance criteria; revised non-functional requirements; updated the UI flow.                           |

## 1. Project Abstract

My Little Chef helps Korean students and other people living alone choose meals from food they have at home.
Users photograph ingredients or record short videos, review and correct the recognized candidates, and save confirmed names in a digital refrigerator.
The app also stores a profile, cooking tools, allergy selections and favorite recipe identifiers locally.
It recommends recipes based on available ingredients, identifies missing ingredients, and allows users to request AI-generated recipe adjustments while comparing them with the original recipes.
Users can also receive suggestions for additional ingredients that would expand their recipe options.
The completed product is intended to help beginners understand missing ingredients, available tools, allergy constraints and practical serving information before choosing a meal.

## 2. Customers and Use Context

The general audience is anyone who wants meal ideas from food already at home. The primary users are Korean university students and other single-person households with small refrigerators, limited cooking tools, limited portions, and little cooking experience. A secondary user is someone who has an allergy restriction and needs the application to avoid unsupported safety claims.

Two common occasions are: (1) deciding what to cook after opening the refrigerator, and (2) registering a few newly purchased ingredients without re-entering the entire inventory. The product should not require a perfect photograph or a complete inventory before the user can continue.

## 3. Competitive Landscape — retained October9 comparison

Samsung Food+ already describes photo-based ingredient scanning, a food list, recipe search using available ingredients, and AI recipe personalization. The Korean app Naenggo advertises photo or text ingredient input and AI recipe recommendations. My Little Chef therefore does **not** claim those individual features are new. Its intended focus is the combined decision: _Can a beginner living alone make this meal now, with their confirmed ingredients, available cooking tools, and allergy restrictions?_ The application should show the missing conditions and keep any adjustment separate from the source recipe. This is a proposed product direction, not a claim that these functions have already been implemented or that competitors cannot provide them.

| User need                            | Samsung Food+                                              | Naenggo           | My Little Chef requirement                                                     |
| ------------------------------------ | ---------------------------------------------------------- | ----------------- | ------------------------------------------------------------------------------ |
| Register ingredients from a photo    | Documented                                                 | Advertised        | Reviewable candidates plus manual correction                                   |
| Discover recipes from available food | Documented                                                 | Advertised        | Rank meals by confirmed ingredients and missing essentials                     |
| Account for limited cooking tools    | Not assessed here                                          | Not assessed here | Filter or clearly flag unavailable tools                                       |
| View detailed recipe information     | Not assessed here                                          | Not assessed here | Show ingredients, quantities, servings, cooking steps, and missing ingredients |
| Review AI recipe adjustments         | AI personalization documented; behavior differs by product | Not assessed here | Clearly distinguish AI suggestions from original recipes                       |

Sources: [Samsung Food+](https://samsungfood.com/food-plus/), [Samsung Food Help: ingredient-based search](https://support.samsungfood.com/hc/en-us/articles/30251599415956-How-to-Search-for-Recipes-Using-Your-Available-Ingredients), [Naenggo on Google Play](https://play.google.com/store/apps/details?id=com.naengo.app).

## 4. Functional Requirements

Five user stories (US-02, US-03, US-04, US-06, and US-08) are designated as key user stories and selected for User Acceptance Testing (UAT).

### US-01 — Manage Cooking Constraints

**User Story**

**As** a beginner cook, **I want** to save and update information about my available cooking equipment and food allergies **so that** I can manage my cooking environment and dietary restrictions in the app.

**Acceptance Criteria**

**AC1 — Save Initial Cooking Constraints**

- **Given** the user is going through onboarding for the first time
- **When** the user selects their available cooking equipment and food allergies and completes onboarding
- **Then** the selected information is saved and can be viewed in the user's profile.

**AC2 — Update Cooking Constraints**

- **Given** the user has saved their cooking constraints
- **When** the user changes their cooking equipment or food allergy information in their profile
- **Then** the updated information is saved and persists.

---

### US-02 — Review Recognized Ingredients [Key]

**User Story**

**As** a user with ingredients in my refrigerator, **I want** to recognize ingredients from photos or videos and review and correct the results before saving them **so that** incorrectly recognized ingredients are not added to my inventory.

**Acceptance Criteria**

**AC1 — Review and Correct Recognition Results**

- **Given** ingredient recognition results have been returned from a photo or video capture
- **When** the user reviews the recognition results
- **Then** the user can remove incorrectly recognized ingredients, manually add missing ingredients, and save the finalized list.

**AC2 — Handle Recognition Failure**

- **Given** ingredient recognition has failed or produced no valid results
- **When** the recognition results are presented to the user
- **Then** the user can retry recognition or manually enter ingredients.

---

### US-03 — Manage Ingredient Inventory [Key]

**User Story**

**As** a person living alone who frequently uses and restocks ingredients, **I want** to easily add and manage ingredients in my refrigerator **so that** I can receive recipe recommendations that reflect my actual inventory.

**Acceptance Criteria**

**AC1 — Add Ingredients and Prevent Duplicates**

- **Given** the user wants to add ingredients to their refrigerator inventory
- **When** the user manually enters ingredients or reviews and saves recognition results
- **Then** the ingredients appear in the inventory without unintended duplicates.

**AC2 — Delete Ingredients and Reflect Changes in Recommendations**

- **Given** the user has ingredients registered in their refrigerator inventory
- **When** the user selects one or more ingredients and confirms their deletion
- **Then** the selected ingredients are removed from the inventory, and subsequent recipe recommendations reflect the updated ingredient list.

**AC3 — Configure Commonly Available Ingredients**

- **Given** the user is viewing the list of commonly available ingredients during onboarding or in their profile
- **When** the user selects and saves the ingredients and seasonings they have
- **Then** the selected information is reflected in their ingredient inventory.

---

### US-04 — Find Recipes Using Available Ingredients [Key]

**User Story**

**As** a person living alone, **I want** to receive recipe recommendations that use ingredients I currently have **so that** I can easily find meals that require few additional ingredients.

**Acceptance Criteria**

**AC1 — Recommend Recipes Based on Available Ingredients**

- **Given** the user has registered ingredients in their refrigerator inventory
- **When** the user requests recipe recommendations
- **Then** the app displays a list of recipes that takes the user's available ingredients into account.

**AC2 — Display Missing Ingredients**

- **Given** a recommended recipe requires ingredients that the user does not have
- **When** the user views the recommendation results
- **Then** the app indicates which ingredients are missing from that recipe.

---

### US-05 — Find Recipes Based on Cooking Constraints

**User Story**

**As** a person with limited cooking equipment or food allergies, **I want** to receive recipe recommendations that take my cooking constraints into account **so that** I can identify recipes that do not fit my cooking environment or dietary restrictions.

**Acceptance Criteria**

**AC1 — Reflect Cooking Equipment Constraints**

- **Given** the user has specified their available cooking equipment
- **When** the user views recipe recommendations
- **Then** the app indicates which recipes require cooking equipment the user does not have.

**AC2 — Handle Food Allergy Conflicts**

- **Given** the user has specified their food allergies
- **When** the user requests recipe recommendations
- **Then** the app excludes recipes with identified allergy conflicts based on the recipe data.

---

### US-06 — View Recipe Details [Key]

**User Story**

**As** a beginner cook, **I want** to view the required ingredients and quantities, cooking steps, and cooking requirements for a recipe **so that** I can determine whether I can prepare the dish and understand how to cook it.

**Acceptance Criteria**

**AC1 — Display Recipe Details**

- **Given** the user is viewing recommended recipes
- **When** the user opens a recipe's detail screen
- **Then** the user can view the required ingredients and quantities, the recipe's specified number of servings, cooking steps, and missing ingredients.

---

### US-07 — Manage Favorite Recipes

**User Story**

**As** a beginner cook who wants to revisit recipes I like, **I want** to save recipes to my favorites and access them again **so that** I do not have to repeatedly search for recipes I have already found.

**Acceptance Criteria**

**AC1 — Add and Remove Favorites**

- **Given** the user is viewing a recipe
- **When** the user adds the recipe to favorites or removes it from favorites
- **Then** the updated favorite status is reflected in the favorites list.

**AC2 — Persist Favorite Recipes**

- **Given** the user has saved one or more recipes to favorites
- **When** the user closes and reopens the app
- **Then** the previously saved recipes remain available in the favorites list.

---

### US-08 — Request and Review AI Recipe Suggestions [Key]

**User Story**

**As** a person living alone who wants to cook using only available ingredients, **I want** to review AI-suggested recipe adjustments **so that** I can explore possible cooking methods even when some ingredients are missing.

**Acceptance Criteria**

**AC1 — Request AI Recipe Suggestions**

- **Given** the user is viewing a recipe
- **When** the user requests an AI recipe suggestion
- **Then** the app requests an AI suggestion based on the user's current inventory and indicates which recipe has received a generated suggestion.

**AC2 — Compare Original Recipes and AI Suggestions**

- **Given** a valid AI recipe suggestion has been returned
- **When** the user opens the corresponding recipe's detail screen
- **Then** the user can distinguish between the original recipe and the AI suggestion.

**AC3 — Handle AI Suggestion Failure**

- **Given** the user has requested an AI recipe suggestion
- **When** the app cannot generate a valid suggestion
- **Then** the app informs the user of the failure or unavailability and preserves the original recipe.

---

### US-09 — Discover Useful Ingredients to Add

**User Story**

**As** a person living alone who is unsure which ingredients to buy when grocery shopping, **I want** to know which additional ingredients would allow me to prepare more recipes **so that** I can choose versatile ingredients and avoid unnecessary purchases.

**Acceptance Criteria**

**AC1 — Recommend Additional Ingredients**

- **Given** the user has registered ingredients in their refrigerator inventory
- **When** the user requests additional ingredient recommendations
- **Then** the app recommends ingredients the user does not currently have that would increase the number of recipes they could prepare if purchased, and displays the expected benefit of adding those ingredients.

## 5. Non-functional Requirements

| ID     | Category                      | Requirement                                                                                                                                             | How the team will check it                                                                                                                                            |
| ------ | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| NFR-01 | Safety                        | Safety claims must be limited to ingredients with reliable allergen metadata. Unknown metadata must not be presented as verified safe.                  | Review recommendation outputs with known conflict and unknown-metadata cases.                                                                                         |
| NFR-02 | Transparency                  | AI-generated recipe adjustments must be clearly identified as suggestions rather than verified cooking instructions.                                    | Review AI-adjusted recipe displays to ensure suggested content is clearly labeled and does not imply verification.                                                    |
| NFR-03 | Security                      | API credentials must stay on the server and must not be embedded in the Android application.                                                            | Review build configuration and network architecture.                                                                                                                  |
| NFR-04 | Usability                     | The application must communicate loading, empty-result, and recoverable error states in plain language.                                                 | Exercise each state in an integrated build.                                                                                                                           |
| NFR-05 | Performance (Latency)         | Photo-to-confirmation and recipe-result response times should meet numerical targets established after baseline measurements on the deployment setup.   | Record latency on representative devices and images and compare it against the established targets.                                                                   |
| NFR-06 | Reliability (Fault Tolerance) | Failures in remote recognition or AI recipe-generation services must not prevent users from accessing their previously saved inventory and preferences. | Simulate network failures and server errors during recognition and AI recipe requests, then verify that previously saved inventory and preferences remain accessible. |

## 6. User Interface Requirements

The flow below summarizes intended transitions and failure paths. It is based on the current Android screen structure and [team Figma design](https://www.figma.com/design/bxDeYMiAzC9LY7oHNj2OQV/my-little-chef?t=4IKrs5VSkKNKfJMZ-1).

```mermaid
flowchart LR
    A[Onboarding / Profile] --> B[Digital Fridge]
    B --> C[Camera / Video / Gallery]
    C --> D[Review Ingredient Candidates]
    D -->|Confirm and save| B
    D -->|Failure or no candidates| E[Retry / Manual Entry]
    E --> B
    B --> F[Recipe Results]
    F --> G[Recipe Detail]
    F -->|Request AI Revision| F
    G --> H[Favorites]
    B -->|Request Ingredient Suggestions| I[Ingredient Suggestions]
```

| Screen               | Allowed user input and action                                                                | Next screen or failure handling                                                           |
| -------------------- | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Onboarding/Profile   | Nickname, cooking tools, allergies, commonly available ingredients and seasonings; save/edit | Digital refrigerator; show validation for invalid or missing required input               |
| Digital Refrigerator | View, add, remove confirmed ingredients; start capture; request ingredient suggestions       | Camera/video/gallery or manual add; ingredient suggestions; show empty-inventory guidance |
| Camera/Video/Gallery | Capture or choose an image, or record a video; submit                                        | Recognition review; show permission, upload, and analysis errors                          |
| Recognition Review   | Confirm, remove, or add ingredient candidates                                                | Digital refrigerator; show retry/manual entry for zero candidates                         |
| Recipe Results       | Inspect labels, filter/sort, request AI revision, save                                       | Recipe detail; show no-feasible-recipe explanation                                        |
| Recipe Detail        | Read ingredients, amounts, servings, steps, missing items, adjustments                       | Back to results; clearly separate original and suggested content                          |
| Favorites            | Open or remove saved recipes                                                                 | Recipe detail; show an empty-favorites state                                              |

### Current screens and transitions

[[User Flow|User-Flow]] records the current contributor app screens, actions and
implemented failure paths. The diagram above describes the intended product;
remaining acceptance criteria are not represented as completed UI.
Earlier Iteration2 integration sketches remain in [[Iteration-2-Implementation-Notes]].
