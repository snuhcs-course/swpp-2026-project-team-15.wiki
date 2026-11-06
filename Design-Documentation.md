# My Little Chef — Design Documentation

**Team 15 · Iteration 3 · 2026-11-06 · version 0.8**

**Languages:** [[English|Design-Documentation]] · [[한국어|Design-Documentation-ko]]

The Android app uses ingredient names for recipe recommendations. Photo recognition runs through the server; the ID-based recipe revision service is also integrated into the app. This design reflects the Iteration 3 implementation as of 2026-11-06.

## Document Revision History

| Version | Date       | Changes                                                                                                                           |
| ------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------- |
| 0.1     | 2026-09-30 | Initial design based on the proposal and early recognition and recipe research.                                                   |
| 0.2     | 2026-10-07 | Incorporated the Android prototype, recipe database, and TA feedback; separated current components from the proposed integration. |
| 0.3     | 2026-10-09 | Refined the architecture, data model, draft interfaces, technology choices, and integration limits.                               |
| 0.4     | 2026-10-20 | Implemented app/server integration, versioned catalog, AI outcome handling, current source/deployment boundary                    |
| 0.5     | 2026-10-22 | Documented the restored name-based Android flow, separate ID revision API, deployed Oracle/PostgreSQL stack, and current schema.  |
| 0.6     | 2026-11-03 | Revision flow: assumed seasoning list, compact request, availability check, refusal without a model call.                         |
| 0.7     | 2026-11-03 | Video mode in the photo-recognition flow: several selected frames recognised in one request.                                      |
| 0.8     | 2026-11-06 | Updated Android integration of AI recipe revisions, recipe image support, and request/state handling.                             |

## 1. System Architecture

```mermaid
flowchart LR
    subgraph Phone[Android client]
        UI[Jetpack Compose screens] --> VM[ViewModels]
        VM --> LR[User / Fridge repositories]
        LR <--> DS[(Preferences DataStore)]
        VM --> NET[Retrofit / OkHttp]
        CAM[CameraX / gallery] --> UP[IngredientAnalyzer / upload preparation]
        UP --> NET
    end
    subgraph Oracle[Oracle ARM VM]
        subgraph Docker[Docker Compose]
            NG[nginx :80] --> API[Uvicorn / FastAPI :8000]
            API --> DB[(PostgreSQL 17)]
            API --> ID[ID recommendation service]
            ID --> DB
            IMP[Dataset importer] --> DB
        end
    end
    NET -->|HTTP · analyze / names recommend / ID revision| NG
    API -->|HTTPS · vision| OR[OpenRouter]
    ID -->|HTTPS · revision| OR
```

The Kotlin app uses Compose for UI, ViewModels for screen state, CameraX for capture, and Retrofit/OkHttp/Gson for transport. User and fridge repositories persist preferences through DataStore. `AppNavHost` creates the local repositories and `RecipeViewModel`, which supports both name-based recommendations and ID-based AI recipe revisions using a local ingredient ID mapping.

On the VM, nginx forwards requests to Uvicorn/FastAPI. PostgreSQL holds recipe source data; OpenRouter is configured for image recognition and server-side revision. The app calls `/analyze` for ingredient recognition, `/recipes/recommend` for ordinary recipe recommendations, and `/recipes/recommendations` for AI recipe revisions using ingredient IDs.

Source: [Android navigation](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/android/app/src/main/java/com/example/mylittlechef/navigation/AppNavHost.kt), [API client](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/android/app/src/main/java/com/example/mylittlechef/data/remote/MyLittleChefApi.kt), [AI revision API](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/android/app/src/main/java/com/example/mylittlechef/data/remote/BatchRecipeApi.kt), [application factory](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/server/app/main.py), [Compose](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/compose.yaml).

## 2. Runtime Data Model

```mermaid
erDiagram
    recipe ||--o{ recipe_step : has
    recipe ||--o{ recipe_ingredient : uses
    ingredient ||--o{ recipe_ingredient : appears_in
    recipe ||--o{ recipe_cooking_tool : requires
    cooking_tool ||--o{ recipe_cooking_tool : linked_by
    ingredient ||--o{ ingredient_allergen : contains
    allergen ||--o{ ingredient_allergen : linked_by
    recipe {
        int recipe_id PK
        string name
        text description
        string cuisine_type
        string category
        string cooking_time
        string calories
        string servings
        string difficulty
        string main_image_url
    }
    recipe_step {
        int step_id PK
        int recipe_id FK
        int step_number
        text instruction
        text tip
    }
    ingredient {
        int ingredient_id PK
        string name UK
    }
    recipe_ingredient {
        int recipe_ingredient_id PK
        int recipe_id FK
        int ingredient_id FK
        string quantity_text
        string ingredient_type_code
        string ingredient_type
        string original_name
    }
    cooking_tool {
        int tool_id PK
        string name
    }
    recipe_cooking_tool {
        int recipe_id PK,FK
        int tool_id PK,FK
    }
    allergen {
        int allergen_id PK
        string name
    }
    ingredient_allergen {
        int ingredient_id PK,FK
        int allergen_id PK,FK
    }
```

This diagram follows the eight recipe tables. `recipe_ingredient` preserves individual source rows, including repeated ingredient IDs, quantities, and type/original labels. `recipe_step` retains ordered instructions and optional tips. Servings, cooking time, calories, and quantities are source text rather than normalized numerical measurements. Tool and allergen relationships exist in the schema; the current dataset has no populated associations for these features.

The deployed dataset contains 537 recipes, 560 ingredients, 5,933 recipe-ingredient rows, and 2,870 steps. Recipe image URLs are stored in the `recipe` table, while image files are served separately through the `/recipe-images` endpoint. PostgreSQL uses a named volume; the API reads sources while the importer handles explicit dataset replacement. With no `DATABASE_URL`, local development uses a separate read-only SQLite file.

DataStore holds nickname, tools, allergies, onboarding state, fridge names, and favorite recipe IDs. Recommendation objects live in the ViewModel's `seen` map. After a process restart, saved favorite IDs become displayable when their recipe objects are seen again; the app does not fetch originals by ID. AI-generated recipe adjustments are kept in the current ViewModel session and are not persisted in DataStore.

Source: [SQL schema](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/server/db/schema.sql), [DB engine](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/server/app/database.py), [local repositories](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/main/android/app/src/main/java/com/example/mylittlechef/data/local), [RecipeViewModel](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/android/app/src/main/java/com/example/mylittlechef/viewmodel/RecipeViewModel.kt), [AI revision session](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/android/app/src/main/java/com/example/mylittlechef/viewmodel/CloudRecipeRevisionSession.kt).

## 3. Request Flows and Algorithms

| Flow                              | Current behavior                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Photo recognition                 | The app prepares a photo and posts multipart `image` to `/analyze`. In video mode the capture screen records a 5 s sweep, keeps the sharpest frame of each of 10 time bins (blur gate at half the median sharpness), resizes them to 1024 px / JPEG 85 and posts them as repeated `images`; the server recognises all views in one model request. The server returns ingredient candidates; the user confirms or edits them before local fridge storage.                                                                                                                                                                                                                                                                                      |
| App recipe recommendation         | `/recipes/recommend` accepts names, expands the existing synonyms/prepared forms, and assumes the ten configured staples. It requires at least one fridge ingredient, limits missing ingredients, and ranks by missing count, descending fridge matches, then recipe ID. No LLM revision runs on this route.                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ID recommendation and AI revision | `/recipes/recommendations` accepts registered ingredient IDs. The policy uses general matches ≥2 or main matches ≥1 and assumes water and nine configured seasonings (an editable list; other seasonings count like any ingredient). A candidate whose dish name contains an unavailable ingredient is refused in code. The others get a compact request that marks each source ingredient `owned`, `assumed` or `unavailable`, and a deterministic check rejects a revised recipe that uses an unavailable ingredient. Up to three candidates by default, five maximum, are selected for revision, sequentially unless `RECIPE_REVISION_WORKERS` is set above 1. The Android app requests revision of one candidate per explicit AI request. |
| AI results                        | The server ID response keeps originals and per-candidate `revised`, `refused`, `failed`, or `not_attempted` states. The app displays AI revision availability in the recipe list and allows users to compare original and revised recipes in the detail screen.                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Additional ingredient suggestions | `/recipes/ingredient-suggestions` accepts available ingredient names and ranks additional ingredients by the number of newly available recipes, followed by overall recipe frequency.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |

The app's recommended sort preserves server order. Cooking-time and fewest-missing modes use the original client sorter. Profile tools/allergies are stored locally and are not sent in the current recommendation request. Source and AI output parsing preserve structure; neither establishes cooking safety or allergy suitability. AI revisions are requested explicitly from the recipe list, with the server selecting which recipes to revise.

Photo resizing targets a maximum side of 2048 pixels. Resized JPEGs copy selected capture metadata without GPS; small or undecodable images retain original bytes. Mock vision replays a matching fixture; mock revision returns a labeled refusal. Live provider/model selection is explicit server configuration.

Source: [Name-based query](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/server/app/recipes/service.py), [Naming/staples](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/server/app/recipes/constants.py), [ID policy](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/server/app/recipes/policy.py), [Revision service](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/server/app/recipes/recommendations.py), [Photo preparation](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/android/app/src/main/java/com/example/mylittlechef/data/UploadImage.kt), [Seasoning policy](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/server/app/recipes/seasonings.py), [Ingredient recognition client](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/android/app/src/main/java/com/example/mylittlechef/data/IngredientAnalyzer.kt), [Recipe UI](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/android/app/src/main/java/com/example/mylittlechef/ui/recipe/RecipeScreen.kt), [AI revision API](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/android/app/src/main/java/com/example/mylittlechef/data/remote/BatchRecipeApi.kt).

## 4. State and Execution

Refreshing recommendations cancels the previous coroutine and starts a name-based request. Request failures are tracked in a separate error state, and a generation counter prevents stale responses from overwriting newer results. `seen` retains recipe objects during ViewModel lifetime. AI revision results are cached during the current session, and the detail screen allows users to switch between the original recipe and an available AI suggestion.

Retrofit methods are `suspend`; file reading and photo preparation use `Dispatchers.IO`. Backend routes are synchronous `def`, so FastAPI runs them in its threadpool. Each ID recommendation loads a source snapshot, closes the DB session, and then performs external AI calls (sequentially by default, concurrently with `RECIPE_REVISION_WORKERS`). One API worker does not mean all requests are processed serially.

The app client uses a 150-second read timeout. nginx allows 30 seconds between upstream reads on the name route and 210 seconds on recognition/ID revision routes. The ID adapter's default per-call timeout is 60 seconds; maximum-five sequential attempts need their own end-to-end budget. AI revision calls are initiated separately from ordinary recipe recommendations.

Source: [RecipeViewModel](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/android/app/src/main/java/com/example/mylittlechef/viewmodel/RecipeViewModel.kt), [AI revision session](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/android/app/src/main/java/com/example/mylittlechef/viewmodel/CloudRecipeRevisionSession.kt), [Ingredient recognition client](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/android/app/src/main/java/com/example/mylittlechef/data/IngredientAnalyzer.kt), [API client](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/android/app/src/main/java/com/example/mylittlechef/data/remote/MyLittleChefApi.kt), [API routes](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/server/app/recipes/router.py), [Revision service](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/server/app/recipes/recommendations.py), [nginx configuration](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/deploy/nginx.conf), [AI revision adapter](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/server/recipe_revision/adapters.py).

## 5. Deployment and Decisions

| Decision                                           | Reason and boundary                                                                                                                    |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Local personal state; server recipe sources        | Keeps the current app's persistence behavior while sharing one source dataset. No server account synchronization is implemented.       |
| Two recommendation contracts                       | Preserves the contributor name-based recommendation flow alongside the integrated ID/revision core with their distinct policies.       |
| PostgreSQL deployment; SQLite development          | Shares the repository boundary while keeping deployment persistence outside the API image.                                             |
| Server-owned AI providers                          | Keeps credentials outside the APK and allows explicit mock/live selection.                                                             |
| Locked runtime image and exact revision deployment | `uv.lock` defines dependencies; CI checks server, Android, and ARM runtime. CD uses the successful main-push SHA and readiness checks. |

The deployed development endpoint uses HTTP port 80. Only nginx publishes a host port; API/DB communicate on the Compose network. Debug/cloudTest permit the configured development address. Release distribution requires a domain/TLS configuration and an explicit HTTPS endpoint.

`/health` checks API liveness. `/ready` loads a nonempty complete recipe source through `load_catalog([], 204)` and checks the assumed water ID exists; PG import separately validates its water name. Dataset reset takes a backup and replaces tables transactionally. Code/image rollback and dataset restoration are separate operations.

Deployment checks for `1962267` confirmed liveness, readiness, and the name-based recommendation route; that deployment did not reset the DB or make paid AI calls. See [[Testing Documentation|Testing-Documentation]] for measured scope, [[API Reference|API-Reference]] for contracts, and [[Research Records|Research-Records]] for earlier experiments.

Source: [Dockerfile](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/Dockerfile), [nginx](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/deploy/nginx.conf), [deployment guide](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/deploy/README.md), [CD workflow](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/.github/workflows/deploy.yml), [dataset importer](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/main/server/db/postgres.py).
