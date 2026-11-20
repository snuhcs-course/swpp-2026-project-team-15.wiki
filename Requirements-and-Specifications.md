# My Little Chef — Requirements and Specifications

**Team 15 · Iteration 4 · 2026-11-20 · version 0.8**

**Languages:** [[English|Requirements-and-Specifications]] · [[한국어|Requirements-and-Specifications-ko]]

The Korean companion reflects the same Iteration 4 requirements (version 0.8).

**Scope:** The requirements below describe the intended product. Implementation and testing details are documented separately.

**Implementation checkpoint:** Iteration 4 · `main` at commit [1fb701d](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/1fb701dac7875af43f6d35ce7af8094649a7bd45).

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
| 0.8     | 2026-11-20 | Replaced user stories with testable functional specifications; added YouTube-derived recipe database requirements and Iteration 4 checkpoint. |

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

The following requirements specify externally observable product behavior and the recipe data that supports it. FR-01 through FR-09 describe the core app; FR-10 through FR-13 specify the Iteration 4 YouTube-derived recipe database.

| ID | Requirement specification | Verification |
| --- | --- | --- |
| FR-01 | The system shall let users create and update a profile containing cooking equipment, allergy selections, and commonly available ingredients and seasonings. | Save, reopen, and update each profile field. |
| FR-02 | The system shall accept a captured or selected photo/video for ingredient recognition and present recognition candidates for review before inventory storage. Users shall be able to remove candidates, add names manually, retry, or use manual entry when recognition fails or returns no candidates. | Exercise successful, empty, and failed recognition paths. |
| FR-03 | The system shall let users add, view, and delete refrigerator ingredients. Saving reviewed candidates or preset ingredients shall update the inventory without unintended duplicates; recipe results shall reflect inventory changes. | Add duplicates, delete items, and request updated results. |
| FR-04 | The system shall recommend recipes using the confirmed inventory and identify the ingredients missing for each result. | Compare results and missing-item lists against known inventories. |
| FR-05 | The system shall identify recipes requiring unavailable cooking equipment and exclude recipes with allergy conflicts supported by recipe metadata. Unknown allergen metadata shall not be treated as evidence of safety. | Check known tool and allergy conflicts plus unknown metadata. |
| FR-06 | For a recipe with stored details, the system shall display its ingredients, quantities when available, stated servings, cooking steps, and missing ingredients. | Inspect details for recipes with complete and partial source data. |
| FR-07 | The system shall let users add or remove favorite recipes and retain favorite identifiers across app restarts. | Change favorites, restart, and verify the list. |
| FR-08 | The system shall allow users to request an AI recipe adjustment based on current inventory. It shall present a valid adjustment separately from the source recipe and retain the source recipe when generation fails or is unavailable. | Verify success, distinction, and failure behavior. |
| FR-09 | The system shall recommend currently unowned ingredients that increase the number of recipes that can be prepared and show the estimated benefit of adding each ingredient. | Compare suggestions and benefit counts with the recipe catalog. |
| FR-10 | The system shall build and maintain a structured recipe catalog tailored to practical meals for people living alone. YouTube Data API v3 shall be used to discover recipe videos and retrieve video metadata; public video content shall be used as the source for structuring recipe ingredients, quantities when available, servings when stated, steps, and a source video identifier. | Inspect the catalog records, source identifiers, and documented ingestion process. |
| FR-11 | The recipe catalog shall provide at least the Iteration 4 reference coverage: 124 structured recipes for 128 target dishes. The reference collection links those recipes to 365 verified YouTube video links across 353 distinct videos. These are baseline coverage counts, not a guarantee that every target dish has a usable recipe. | Count valid recipe records, target dish identifiers, and verified source links. |
| FR-12 | The system shall store structured recipe records in a database or database-backed store and associate each record with its dish identifier and source video identifier. Invalid or incomplete records shall not be published as usable recipes. | Validate schema, references, and rejection of invalid records. |
| FR-13 | The system shall provide recipe records to recommendation and detail functions, and shall expose the source video attribution needed to identify the originating YouTube content. | Verify recipe lookup, detail rendering, and source attribution. |

## 5. Non-functional Requirements

| ID     | Category                      | Requirement                                                                                                                                             | How the team will check it                                                                                                                                            |
| ------ | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| NFR-01 | Safety                        | Safety claims must be limited to ingredients with reliable allergen metadata. Unknown metadata must not be presented as verified safe.                  | Review recommendation outputs with known conflict and unknown-metadata cases.                                                                                         |
| NFR-02 | Transparency                  | AI-generated recipe adjustments must be clearly identified as suggestions rather than verified cooking instructions.                                    | Review AI-adjusted recipe displays to ensure suggested content is clearly labeled and does not imply verification.                                                    |
| NFR-03 | Security                      | API credentials must stay on the server and must not be embedded in the Android application.                                                            | Review build configuration and network architecture.                                                                                                                  |
| NFR-04 | Usability                     | The application must communicate loading, empty-result, and recoverable error states in plain language.                                                 | Exercise each state in an integrated build.                                                                                                                           |
| NFR-05 | Performance (Latency)         | Photo-to-confirmation and recipe-result response times should meet numerical targets established after baseline measurements on the deployment setup.   | Record latency on representative devices and images and compare it against the established targets.                                                                   |
| NFR-06 | Reliability (Fault Tolerance) | Failures in remote recognition or AI recipe-generation services must not prevent users from accessing their previously saved inventory and preferences. | Simulate network failures and server errors during recognition and AI recipe requests, then verify that previously saved inventory and preferences remain accessible. |
| NFR-07 | Data provenance and compliance | Every YouTube-derived recipe record must retain its source video identifier and comply with applicable YouTube API terms for data collection, storage, refresh, display, and attribution. API credentials must remain server-side. | Audit source identifiers, data retention and refresh behavior, attribution, and credential placement against applicable terms. |
| NFR-08 | Database integrity | Recipe records must conform to the documented schema, use stable dish identifiers, and pass validation before becoming available to users. The ingestion process must report the number of valid, rejected, and missing target records. | Run schema and referential-integrity validation and inspect ingestion counts. |
| NFR-09 | Coverage and maintainability | The recipe dataset and its ingestion process must be maintainable as target dishes or source videos change; the 124-of-128 Iteration 4 coverage must be reproducible from the maintained dataset. | Rebuild or validate the dataset and compare its coverage report with the stored baseline. |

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
