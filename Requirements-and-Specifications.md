# My Little Chef — Requirements and Specifications

**Team 15 · Iteration 5 · 2026-12-04 · version 1.2**

**Implementation checkpoint:** ONE Store 1.0.1 (versionCode 2), source [465f8b7](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/465f8b773fba242122d1d0cb300bf6ff24f1c761).

**Revision history.** v0.1–0.7 introduced and froze the core UAT stories. v0.8–0.9 updated recipe data and the Iteration 4 user flow. v1.0–1.1 documented permissions, guided cooking, availability and telemetry. v1.2 records the merged December 4 UI.

## 1. Project Abstract

My Little Chef helps Korean students and other people living alone decide what to cook from ingredients already at home. A user can take a photo, sweep the fridge with a short video, or type ingredient names. They review the recognized candidates and save the confirmed items to a fridge inventory stored on the phone. The app recommends dishes, shows what is missing, and suggests additions that would make more dishes possible. For a dish with a stored recipe, users can check ingredient quantities when available, open the source video, follow cooking steps, and request an AI adjustment based on the current inventory. The original recipe remains available alongside an adjustment or refusal.

## Iteration 5 acceptance changes

| ID | Requirement | Check and current status |
| --- | --- | --- |
| FR-14 | A denied camera permission shall show an intelligible recovery action. Retrying a permitted request shall restore the camera preview; gallery or manual entry shall remain available. | Replay denial, retry and grant states on the candidate APK. Four consecutive Cycle 2 steps were rejected by one tester. |
| FR-15 | Leaving and returning to the fridge shall reset manage mode while retaining inventory. Canceling a deletion shall retain stored ingredients. Undo after adding a suggested ingredient shall remove only the new item. | Cycle 2 covers navigation and deletion. Validate remaining paths on the post-change build from PR 30. |
| FR-16 | A recipe shall display quantities where available, support copying content and guide users through cooking steps. Original and AI-adjusted recipes shall remain identifiable. | Android tests exercise copy and cooking rules. Alpha exposed inconsistent card/detail feedback. [PR 33](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/33) adds regression checks for consistent mushroom availability through cooking confirmation and rejects revisions that reintroduce unavailable ingredients. Live-model outcome rates remain unmeasured. |
| NFR-10 | With consent, the system shall collect allowlisted operational and interaction events. Payloads may include a random installation ID and a random session ID. Ingredient text, recipe content, images and account identifiers are outside the allowed fields. App errors may identify failure type and location, device model and Android version, as stated in the published policy. | Verify accepted and rejected event schemas and revocation behavior. Keep on-device delivery and external-user measurements separate. |

The original catalog coverage figures remain reference targets. The Design Documentation describes the current file-backed catalog.

## 2. Customers and Use Context

The general audience is anyone who wants meal ideas from food already at home. The primary users are Korean university students and other single-person households with small refrigerators, limited cooking tools, limited portions, and little cooking experience. A secondary user is someone who has an allergy restriction and needs the application to avoid unsupported safety claims.

Two common occasions are: (1) deciding what to cook after opening the refrigerator, and (2) registering a few newly purchased ingredients without re-entering the entire inventory. The product should not require a perfect photograph or a complete inventory before the user can continue.

## 3. Competitive Landscape

Samsung Food+ offers scanning, a food list and recipe personalization. Naenggo advertises photo or text entry and AI recommendations. My Little Chef focuses on a beginner’s decision to cook now, with reviewable ingredient candidates, missing essentials shown per dish, and the original recipe available beside an AI adjustment.

Sources: [Samsung Food+](https://samsungfood.com/food-plus/), [Samsung Food Help: ingredient-based search](https://support.samsungfood.com/hc/en-us/articles/30251599415956-How-to-Search-for-Recipes-Using-Your-Available-Ingredients), [Naenggo on Google Play](https://play.google.com/store/apps/details?id=com.naengo.app).

## 4. Functional Requirements

The following requirements specify externally observable product behavior and the recipe data that supports it. FR-01 through FR-09 describe the core app; FR-10 through FR-13 specify the YouTube-derived recipe catalog and its historical coverage targets.

| ID | Requirement specification | Verification |
| --- | --- | --- |
| FR-01 | The system shall let users create and update a profile containing a nickname and commonly available ingredients and seasonings. | Save, reopen, and update each profile field. Cooking tools and allergy selections belong to the earlier requirement. |
| FR-02 | The system shall accept a captured or selected photo/video for ingredient recognition and present recognition candidates for review before inventory storage. Users shall be able to remove candidates, add names manually, retry, or use manual entry when recognition fails or returns no candidates. | Exercise successful, empty, and failed recognition paths. |
| FR-03 | The system shall let users add, view, and delete refrigerator ingredients. Saving reviewed candidates or preset ingredients shall update the inventory without unintended duplicates; recipe results shall reflect inventory changes. | Add duplicates, delete items, and request updated results. |
| FR-04 | The system shall recommend recipes using the confirmed inventory and identify the ingredients missing for each result. | Compare results and missing-item lists against known inventories. |
| FR-05 (historical) | The system shall identify recipes requiring unavailable cooking equipment and exclude recipes with allergy conflicts supported by recipe metadata. Unknown allergen metadata shall not be treated as evidence of safety. | Check known tool and allergy conflicts plus unknown metadata. |
| FR-06 | For a recipe with stored details, the system shall display its ingredients, quantities when available, stated servings, cooking steps, and missing ingredients. | Inspect details for recipes with complete and partial source data. |
| FR-07 | The system shall let users add or remove favorite recipes and retain favorite identifiers across app restarts. | Change favorites, restart, and verify the list. |
| FR-08 | The system shall allow users to request an AI recipe adjustment based on current inventory. It shall present a valid adjustment separately from the source recipe and retain the source recipe when generation fails or is unavailable. | Verify success, distinction, and failure behavior. |
| FR-09 | The system shall recommend currently unowned ingredients that increase the number of recipes that can be prepared and show the estimated benefit of adding each ingredient. | Compare suggestions and benefit counts with the recipe catalog. |
| FR-10 | The system shall build and maintain a structured recipe catalog tailored to practical meals for people living alone. YouTube Data API v3 shall be used to discover recipe videos and retrieve video metadata; public video content shall be used as the source for structuring recipe ingredients, quantities when available, servings when stated, steps, and a source video identifier. | Inspect the catalog records, source identifiers, and documented ingestion process. |
| FR-11 | The recipe catalog shall provide at least the Iteration 4 reference coverage: 128 structured recipes for 128 target dishes. The reference collection links those recipes to 450 verified YouTube video links across 440 distinct videos. These are baseline coverage counts, not a guarantee that every target dish has a usable recipe. | Count valid recipe records, target dish identifiers, and verified source links. |
| FR-12 | The system shall store structured recipe records in a schema-validated, file-backed catalog and associate each record with its dish identifier and source video identifier. Invalid or incomplete records shall not be published as usable recipes. | Validate schema, references, and rejection of invalid records. |
| FR-13 | The system shall provide recipe records to recommendation and detail functions, and shall expose the source video attribution needed to identify the originating YouTube content. | Verify recipe lookup, detail rendering, and source attribution. |

## 4.1 Frozen UAT baseline

These five Connextra stories and eleven Given/When/Then criteria preserve the approved Iteration 3 baseline verbatim. The separate Cycle 2 workbook records the later tester-step results. The crosswalk below identifies the corresponding current requirement; it does not treat the two test instruments as interchangeable.

| Frozen story | Current requirement | Cycle 2 evidence and gap |
| --- | --- | --- |
| US-02 Recognition and correction | FR-02 and FR-14 | Photo and video groups; the camera permission sequence needs a fresh-install re-test. |
| US-03 Ingredient inventory | FR-01 and FR-03, FR-15 | Text and delete groups; duplicate handling, cancellation and manage-state reset need follow-up. |
| US-04 Recommendations | FR-04 | Recipe groups plus the alpha observation of a card/detail mismatch. [PR 33](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/33) verifies one fixed recipe and inventory through the card, detail, and cooking confirmation. |
| US-06 Recipe detail | FR-06 and FR-16 | The frozen criterion remains in scope. Current copy and guided-cooking checks supplement it. |
| US-08 AI recipe adjustment | FR-08 and FR-16 | Personalized recommendation group; one expected-ingredient check was not tested. Alpha also reported intermittent issues. |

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

### US-06 — View Recipe Details [Key]

**User Story**

**As** a beginner cook, **I want** to view the required ingredients and quantities, cooking steps, and cooking requirements for a recipe **so that** I can determine whether I can prepare the dish and understand how to cook it.

**Acceptance Criteria**

**AC1 — Display Recipe Details**

- **Given** the user is viewing recommended recipes
- **When** the user opens a recipe's detail screen
- **Then** the user can view the required ingredients and quantities, the recipe's specified number of servings, cooking steps, and missing ingredients.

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
| NFR-08 | Recipe data integrity | Recipe records must conform to the documented schema, use stable dish identifiers, and pass validation before becoming available to users. The ingestion process must report the number of valid, rejected, and missing target records. | Run schema and referential-integrity validation and inspect ingestion counts. |
| NFR-09 | Coverage and maintainability | The recipe dataset and its ingestion process must be maintainable as target dishes or source videos change; the 128-of-128 Iteration 4 coverage must be reproducible from the maintained dataset. | Rebuild or validate the dataset and compare its coverage report with the stored baseline. |

## 6. User Interface Requirements and User Flow

The diagram shows the main navigation and recovery paths at the submission checkpoint.

![Current navigation and recovery paths](images/requirements-flow.png)

| Screen or area | Current input and behavior | Navigation and states |
| --- | --- | --- |
| Onboarding | Enter a nickname and select or skip pantry basics and seasonings. | Completing onboarding opens the main app. Saved user and fridge data are local. |
| Main navigation | Three bottom tabs: **냉장고**, **레시피**, and **내 정보**. | Tab state is retained when switching tabs. |
| Fridge | View ingredient shelves and count; sort and filter by category; manage selected ingredients; undo a recent removal; open additional-ingredient suggestions. | Add opens capture or manual entry. Empty inventory has guidance. Suggestions can be added to the fridge. |
| Capture and entry | Take a photo, choose a gallery image, sweep the fridge for five seconds to select frames, or enter ingredient names manually. | Camera permission can be granted in system settings. Captured or selected media opens the review sheet. |
| Ingredient review | Review, correct, remove, or add recognized candidates before saving. | Saving returns to the fridge. Users can retake, switch to manual entry, or retry after recoverable recognition errors. Unsaved candidates do not change inventory. |
| Recipe list | Browse server-suggested dishes; search within the loaded results; sort, bookmark, or swipe to hide a result and undo. A separate **즐겨찾기** tab lists saved dishes. | Loading, retryable error, empty-fridge, no-match, no-search-result, and empty-favorites states are shown. Selecting a card opens detail. |
| Recipe detail | View the structured recipe, ingredient availability, quantities when provided, servings when stated, steps, tips, source video credit, and other videos. Request an AI adjustment for the selected dish and switch between the suggestion and original. | Recipe/video loading and retry states are available. The user may play the source or another video, or return to the list. |
| Cooking completion | Select which owned ingredients were consumed after cooking. | Only selected items are removed; the removal can be undone. |
| My Info | Edit nickname, pantry items, appearance, and the usage-data setting. Reset app data after confirming the reset. | Profile edits return to the profile screen; reset requires confirmation. |

### Screen references and recovery

[PR 34](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/34) shows the merged fridge, recipe and profile screens. It updates navigation, spacing, search, sorting, favorites and light/dark styling. [PR 33](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/33) aligns the first-use guide and checks missing ingredients against the stored recipe.

Refresh displays a loading state and restores the prior list after an error. AI refusal and invalid output have distinct messages, and the original recipe remains available. The 4124662 emulator run confirmed gallery selection after camera permission denial. The UAT analysis records the remaining permission-retry check.

[Earlier Wiki revision](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Requirements-and-Specifications/e6991c854b2885a25ed67156918d59e3db66e845)
