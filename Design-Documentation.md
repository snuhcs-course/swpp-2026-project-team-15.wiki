# My Little Chef — Design Documentation

**Team 15 · Iteration 3 · 2026-10-22 · version 0.5**

**Languages:** [[English|Design-Documentation]] · [[한국어|Design-Documentation-ko]]

The Android app uses ingredient names for recipe recommendations. Photo recognition runs through the server; the separate ID-based recipe revision service remains available to API callers. This design describes source [`1962267`](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/19622674c5f0bef9fa14ae57cf98386f94a95293) deployed to Oracle ARM on 2026-10-22.

## Document Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 0.1 | 2026-09-30 | Initial design based on the proposal and early recognition and recipe research. |
| 0.2 | 2026-10-07 | Incorporated the Android prototype, recipe database, and TA feedback; separated current components from the proposed integration. |
| 0.3 | 2026-10-09 | Refined the architecture, data model, draft interfaces, technology choices, and integration limits. |
| 0.4 | 2026-10-20 | Implemented app/server integration, versioned catalog, AI outcome handling, current source/deployment boundary |
| 0.5 | 2026-10-22 | Documented the restored name-based Android flow, separate ID revision API, deployed Oracle/PostgreSQL stack, and current schema. |
| 0.6 | 2026-11-03 | Revision flow: assumed seasoning list, compact request, availability check, refusal without a model call. |
| 0.7 | 2026-11-03 | Video mode in the photo-recognition flow: several selected frames recognised in one request. |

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
    NET -->|HTTP · analyze / names recommend| NG
    CALLER[Separate ID API caller] -->|HTTP · recommendations| NG
    API -->|HTTPS · vision| OR[OpenRouter]
    ID -->|HTTPS · revision| OR
```

The Kotlin app uses Compose for UI, ViewModels for screen state, CameraX for capture, and Retrofit/OkHttp/Gson for transport. User and fridge repositories persist preferences through DataStore. `AppNavHost` creates the local repositories and the original `RecipeViewModel`; there is no client-side ingredient catalog or ID mapping layer.

On the VM, nginx forwards requests to Uvicorn/FastAPI. PostgreSQL holds recipe source data; OpenRouter is configured for image recognition and server-side revision. The app calls `/analyze` and `/recipes/recommend`. `/recipes/recommendations` accepts IDs independently and is not wired into the current app UI.

Source: [Android navigation](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/android/app/src/main/java/com/example/mylittlechef/navigation/AppNavHost.kt), [API client](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/android/app/src/main/java/com/example/mylittlechef/data/remote/MyLittleChefApi.kt), [application factory](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/main.py), [Compose](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/compose.yaml).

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

The deployed dataset contains 537 recipes, 560 ingredients, 5,933 recipe-ingredient rows, and 2,870 steps. Dataset files are supplied separately from code and images. PostgreSQL uses a named volume; the API reads sources while the importer handles explicit dataset replacement. With no `DATABASE_URL`, local development uses a separate read-only SQLite file.

DataStore holds nickname, tools, allergies, onboarding state, fridge names, and favorite recipe IDs. Recommendation objects live in the ViewModel's `seen` map. After a process restart, saved favorite IDs become displayable when their recipe objects are seen again; the app does not fetch originals by ID.

Source: [SQL schema](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/db/schema.sql), [DB engine](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/database.py), [local repositories](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/19622674c5f0bef9fa14ae57cf98386f94a95293/android/app/src/main/java/com/example/mylittlechef/data/local), [RecipeViewModel](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/android/app/src/main/java/com/example/mylittlechef/viewmodel/RecipeViewModel.kt).

## 3. Request Flows and Algorithms

| Flow | Current behavior |
| --- | --- |
| Photo recognition | The app prepares a photo and posts multipart `image` to `/analyze`. In video mode the capture screen records a 5 s sweep, keeps the sharpest frame of each of 10 time bins (blur gate at half the median sharpness), resizes them to 1024 px / JPEG 85 and posts them as repeated `images`; the server recognises all views in one model request. The server returns ingredient candidates; the user confirms or edits them before local fridge storage. |
| App recipe recommendation | `/recipes/recommend` accepts names, expands the existing synonyms/prepared forms, and assumes the ten configured staples. It requires at least one fridge ingredient, limits missing ingredients, and ranks by missing count, descending fridge matches, then recipe ID. No LLM revision runs on this route. |
| Server ID recommendation | `/recipes/recommendations` accepts registered ingredient IDs. The policy uses general matches ≥2 or main matches ≥1 and assumes water and ten configured seasonings (an editable list; other seasonings count like any ingredient). A candidate whose dish name contains an unavailable ingredient is refused in code. The others get a compact request that marks each source ingredient `owned`, `assumed` or `unavailable`, and a deterministic check rejects a revised recipe that uses an unavailable ingredient. Up to three candidates by default, five maximum, receive one attempt each, sequentially unless `RECIPE_REVISION_WORKERS` is set. |
| AI results | The server ID response keeps originals and per-candidate `revised`, `refused`, `failed`, or `not_attempted` states. These are API outcomes, not current app screens. |

The app's recommended sort preserves server order. Cooking-time and fewest-missing modes use the original client sorter. Profile tools/allergies are stored locally and are not sent in the current recommendation request. Source and AI output parsing preserve structure; neither establishes cooking safety or allergy suitability.

Photo resizing targets a maximum side of 2048 pixels. Resized JPEGs copy selected capture metadata without GPS; small or undecodable images retain original bytes. Mock vision replays a matching fixture; mock revision returns a labeled refusal. Live provider/model selection is explicit server configuration.

Source: [name-based query](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/recipes/service.py), [naming/staples](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/recipes/constants.py), [ID policy](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/recipes/policy.py), [revision service](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/recipes/recommendations.py), [photo preparation](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/android/app/src/main/java/com/example/mylittlechef/data/UploadImage.kt).

## 4. State and Execution

Refreshing recommendations cancels the previous coroutine and starts a name-based request. The original `runCatching` path converts failures to an empty list; it has no generation counter or separate recommendation-error state. `seen` retains recipe objects during the ViewModel lifetime. Current detail screens display the existing recipe model rather than a server original/suggestion selector.

Retrofit methods are `suspend`; file reading and photo preparation use `Dispatchers.IO`. Backend routes are synchronous `def`, so FastAPI runs them in its threadpool. Each ID recommendation loads a source snapshot, closes the DB session, and then performs external AI calls (sequentially by default, concurrently with `RECIPE_REVISION_WORKERS`). One API worker does not mean all requests are processed serially.

The app client uses a 60-second read timeout. nginx allows 30 seconds between upstream reads on the name route and 210 seconds on recognition/ID revision routes. The ID adapter's default per-call timeout is 60 seconds; maximum-five sequential attempts need their own end-to-end budget. They are not part of the current app recommendation call.

## 5. Deployment and Decisions

| Decision | Reason and boundary |
| --- | --- |
| Local personal state; server recipe sources | Keeps the current app's persistence behavior while sharing one source dataset. No server account synchronization is implemented. |
| Two recommendation contracts | Preserves the contributor name-based app and the independently implemented ID/revision core with their distinct policies. |
| PostgreSQL deployment; SQLite development | Shares the repository boundary while keeping deployment persistence outside the API image. |
| Server-owned AI providers | Keeps credentials outside the APK and allows explicit mock/live selection. |
| Locked runtime image and exact revision deployment | `uv.lock` defines dependencies; CI checks server, Android, and ARM runtime. CD uses the successful main-push SHA and readiness checks. |

The deployed development endpoint uses HTTP port 80. Only nginx publishes a host port; API/DB communicate on the Compose network. Debug/cloudTest permit the configured development address. Release distribution requires a domain/TLS configuration and an explicit HTTPS endpoint.

`/health` checks API liveness. `/ready` loads a nonempty complete recipe source through `load_catalog([], 204)` and checks the assumed water ID exists; PG import separately validates its water name. Dataset reset takes a backup and replaces tables transactionally. Code/image rollback and dataset restoration are separate operations.

Deployment checks for `1962267` confirmed liveness, readiness, and the name-based recommendation route; that deployment did not reset the DB or make paid AI calls. See [[Testing Documentation|Testing-Documentation]] for measured scope, [[API Reference|API-Reference]] for contracts, and [[Research Records|Research-Records]] for earlier experiments.

Source: [Dockerfile](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/Dockerfile), [nginx](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/deploy/nginx.conf), [deployment guide](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/deploy/README.md), [CD workflow](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/.github/workflows/deploy.yml), [dataset importer](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/db/postgres.py).
