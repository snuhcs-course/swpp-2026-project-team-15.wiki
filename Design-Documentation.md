# My Little Chef — Design Documentation

**Team 15 · Iteration 4 · 2026-11-20 · version 1.0**

**Languages:** [[English|Design-Documentation]] · [[한국어|Design-Documentation-ko]]

**Implementation checkpoint:** Iteration 4 · `main` at commit [1fb701d](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/1fb701dac7875af43f6d35ce7af8094649a7bd45).

This document describes the implementation at the checkpoint above. The product requirements describe a YouTube-derived recipe database as an Iteration 4 goal. The checkpoint implementation does **not** use a relational database: it loads dish and optional structured-recipe JSON files into memory. The distinction between the target and the implemented data layer is recorded below.

## Document Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 0.1 | 2026-09-30 | Initial design based on the proposal and early recognition and recipe research. |
| 0.2 | 2026-10-07 | Incorporated the Android prototype, recipe database, and TA feedback; separated current components from the proposed integration. |
| 0.3 | 2026-10-09 | Refined the architecture, data model, draft interfaces, technology choices, and integration limits. |
| 0.4 | 2026-10-20 | Documented implemented app/server integration, the versioned catalog, AI outcome handling, and current source/deployment boundaries. |
| 0.5 | 2026-10-22 | Documented the restored name-based Android flow, separate ID revision API, Oracle/PostgreSQL deployment, and current schema. |
| 0.6 | 2026-11-03 | Updated the revision flow with assumed seasonings, compact requests, availability checks, and refusals without a model call. |
| 0.7 | 2026-11-03 | Added multi-frame video capture to the photo-recognition flow. |
| 0.8 | 2026-11-06 | Updated Android integration of AI recipe revisions, recipe image support, and request/state handling. |
| 0.9 | 2026-11-20 | Replaced the Iteration 3 database and ID-recommendation design with the YouTube-based dish architecture at checkpoint 1fb701d; documented the external recipe data pipeline and runtime limits. |
| 1.0 | 2026-11-20 | Clarified that OpenRouter selects recommendations from the prebuilt dish catalog and does not build or populate the recipe dataset. |
| 1.1 | 2026-11-20 | Incorporated the current server API contracts and endpoint behavior. |

## 1. System Architecture

```mermaid
flowchart LR
    subgraph Android[Android client]
        UI[Jetpack Compose screens] --> VM[ViewModels]
        VM <--> DS[(Preferences DataStore)]
        VM --> API[Retrofit / OkHttp]
        CAM[CameraX / photo picker] --> FRAMES[Image preparation and frame selection]
        FRAMES --> API
    end

    subgraph Server[Server runtime]
        NG[nginx] --> FAST[Uvicorn / FastAPI]
        CATALOG[dishes.json and name data] --> FAST
        RECIPES[Optional recipes.json] --> STORE[RecipeStore in memory]
        STORE --> FAST
        VIDEOS[Optional dish-videos.json] --> VSTORE[VideoStore in memory]
        VSTORE --> FAST
        FAST --> VCACHE[In-memory video and credit caches]
    end

    API -->|HTTP API| NG
    FAST -->|dish suggestions / recipe revision| LLM[OpenRouter model]
    FAST -->|image recognition when configured| VISION[Gemini or OpenRouter vision]
    FAST -->|video validation and metadata| YT[YouTube Data API v3]
    FAST -->|discover video candidates| SEARCH[Online web-search model]
    TOOLS[Offline research and recipe tools] -->|recipe and video JSON copied to runtime data folder| RECIPES
    TOOLS -->|verified video ID snapshot| VIDEOS
```

The Android application uses Kotlin, Jetpack Compose and ViewModels. User, fridge and favorite state are kept on-device in Preferences DataStore. CameraX handles photos and the five-second fridge sweep; gallery selection and manual entry are also available. Retrofit/OkHttp sends recognition, dish, recipe, video and optional usage events to the server.

The server is a FastAPI application behind nginx in Docker Compose. It loads its self-authored dish catalog and lookup data from files at startup. Structured recipes and a stored video snapshot are optional external files mounted into the runtime data folder. There is no SQL database in this checkpoint’s Compose stack.

At request time, OpenRouter selects dishes from the prebuilt catalog based on the user's fridge ingredients. It does not create or populate the catalog or recipe dataset. A separate on-demand endpoint can ask the model to revise one already-stored recipe; the original recipe remains available. Ingredient recognition uses the configured vision provider (mock, Gemini, or OpenRouter). Video lookup combines a web-search model with YouTube Data API v3 validation and metadata lookup. Keys stay in server configuration and are not embedded in the Android client.

Source: [Android navigation](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/1fb701dac7875af43f6d35ce7af8094649a7bd45/android/app/src/main/java/com/example/mylittlechef/navigation/AppNavHost.kt), [Android dish API](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/1fb701dac7875af43f6d35ce7af8094649a7bd45/android/app/src/main/java/com/example/mylittlechef/data/remote/DishApi.kt), [server README](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/1fb701dac7875af43f6d35ce7af8094649a7bd45/server/README.md), [server composition](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/1fb701dac7875af43f6d35ce7af8094649a7bd45/server/app/dishes/dependencies.py), [deployment](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/1fb701dac7875af43f6d35ce7af8094649a7bd45/deploy/README.md).

## 2. Data Model and Recipe Dataset

### On-device state

Preferences DataStore holds the user profile and app state, including nickname, cooking tools, allergy selections, onboarding completion, fridge ingredients, favorite dish IDs, appearance and usage-data preference. Recipe and video response objects are held by ViewModels while the app is running; the app does not maintain a server account or synchronize personal data.

### Server-side file model

| File or store | Contents and role |
| --- | --- |
| `server/app/dishes/dishes.json` | Self-authored dish catalog: stable dish ID, name, category, key ingredients, aliases, and ingredient relationship data. It contains dish summaries, not recipe instructions. |
| `recipe_names.json`, `staples.json` | Ingredient-name mapping and assumed pantry items used by the suggestion and ingredient-index logic. |
| `DISH_RECIPES` (`schema: 1`) | Optional JSON object keyed by dish ID. Each validated recipe contains a source video ID, servings when known, ingredient rows (name, amount, role), ordered steps, tips, uncertain items, caption-gap flag, and source method. |
| `DISH_VIDEOS` (`schema: 1`) | Optional video snapshot keyed by dish ID, with `fetched_at` and YouTube video IDs. Entries older than 30 days are ignored; the server rechecks IDs before serving API metadata. |
| In-memory stores and caches | The recipe and video files are read at startup. Video results and recipe-video title/channel credits are cached in memory for up to 24 hours; they are not written back to the files. |

The runtime recipe object is keyed to a dish ID and references one source video ID. YouTube titles, channel names and thumbnails come from live YouTube Data API responses rather than being retained in the recipe file. A recipe file that fails schema validation or whose key does not match the embedded dish ID prevents server startup. If `DISH_RECIPES` is unset, dishes remain available for suggestions, but none has a stored recipe for the detail endpoint.

### YouTube-derived recipe data

The separate research pipeline discovers or verifies YouTube videos and uses a Gemini model to structure recipe details from public video content (or, in older records, captions). The YouTube Data API provides video metadata and validates existence/public/embed status; it does not itself return recipe instructions. Recipe and video data derived from third-party videos are kept outside Git and copied to the server by hand.

At the Iteration 4 reference snapshot, the maintained research set covers 128 target dishes with 124 structured recipe records and 365 verified video links across 353 distinct videos. These are dataset coverage counts, not evidence that every recipe is complete or that the runtime server is configured with those files.

**Database status:** The requirements document defines a database-backed recipe catalog as the target. At checkpoint 1fb701d the runtime uses schema-validated JSON and in-memory stores; PostgreSQL, SQL migrations, a database importer, and automatic ingestion are not part of this implementation.

Sources: [dish catalog](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/1fb701dac7875af43f6d35ce7af8094649a7bd45/server/app/dishes/dishes.json), [recipe store](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/1fb701dac7875af43f6d35ce7af8094649a7bd45/server/app/dishes/recipes.py), [recipe schema](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/1fb701dac7875af43f6d35ce7af8094649a7bd45/server/app/dishes/schemas.py), [recipe collection tools and coverage](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/1fb701dac7875af43f6d35ce7af8094649a7bd45/research/experiments/dish_recipes).

## 3. Request Flows and Algorithms

| Flow | Checkpoint behavior |
| --- | --- |
| Ingredient recognition | The app sends a photo as multipart `image` or two to fifteen selected views as repeated `images` to `POST /analyze`. Sweep mode records five seconds, selects usable sharp frames and sends them in one recognition request. The server returns candidates; the user reviews and edits them before they are saved to the local fridge. |
| Dish recommendations | `POST /dishes/suggest` receives confirmed ingredient names. The prebuilt catalog is loaded from a file; the server builds closed choices from its existing dishes, ingredient names, key ingredients and assumed staples, then asks the configured model which listed dishes fit and what is missing. The model selects from existing data; it does not create or write recipe records. The server drops invalid or duplicate names and orders accepted results by missing count while preserving model order for ties. There is no deterministic recommendation fallback if the model call fails. |
| Recipe detail and availability | `POST /dishes/recipe` receives a dish ID and current fridge names. The server returns the stored structured recipe with each ingredient labeled `owned`, `assumed`, or `unavailable`; a known dish without a stored recipe returns 404. The app displays the recipe, source-video credit when available, ingredient availability, and cooking steps. |
| Per-dish AI revision | `POST /dishes/revise` receives one dish ID and current ingredient names. When no ingredients are missing, the server avoids a model call. Otherwise it asks the model for a revision, retains the original, and checks the returned ingredients and changes against the source recipe before returning `revised`, `refused`, or `failed`. |
| Video discovery and playback | `POST /dishes/videos` serves a fresh stored video snapshot when available and confirms IDs with YouTube Data API v3. Otherwise a web-search model proposes candidates and YouTube validation keeps public, embeddable videos. The response includes IDs, current titles, channels, thumbnails and a search URL. The app embeds the selected video and can show other videos or open YouTube search. |
| Ingredient suggestions | `POST /recipes/ingredient-suggestions` uses the local dish catalog and ingredient index to rank ingredients that would complete more dishes. `GET /recipes/ingredients` supplies ingredient-name completion. |
| Optional usage telemetry | When enabled by server configuration and the in-app setting, the app sends usage-event batches to `POST /telemetry/events`. The server can append event summaries to a JSONL file; telemetry is separate from recipe and fridge state. |

## 4. API Reference

The server exposes FastAPI's generated schema at `/openapi.json`, with interactive docs at `/docs` and `/redoc`. The tables below summarize the implemented routes at checkpoint `1fb701d`; they describe the JSON/file-backed runtime, not the database target in Requirements and Specifications.

### Dish and recipe routes

| Method and path | Request | Response and behavior |
| --- | --- | --- |
| `GET /dishes` | None | `DishList`: catalog entries (`id`, `name`, `category`, `key_ingredients`, `aliases`) and count. |
| `POST /dishes/suggest` | `{"ingredients":["..."]}` (1–60 names, each at most 20 characters) | `SuggestResponse`: source and suggested catalog dishes with available/missing ingredients and optional thumbnail/search details. Selects from the existing catalog; it does not create recipes. |
| `POST /dishes/adapt` (deprecated) | Dish ID and ingredient names | Legacy substitution response; retained for older clients. |
| `GET /dishes/{dish_id}/recipe` | None | Stored `SourceRecipe`, including video/source, servings, ingredients, ordered steps, tips, and uncertainty fields. 404 if no stored recipe; 422 for an unknown dish. |
| `POST /dishes/recipe` | `{"dish_id":"...","ingredients":["..."]}` (ingredients may be empty) | Recipe plus `owned`, `assumed`, or `unavailable` availability for each ingredient. 404 if no stored recipe; 422 for an unknown dish. |
| `POST /dishes/revise` | Dish ID and 1–60 ingredient names | Original recipe, availability, and `revised`, `refused`, or `failed` outcome; a revision is returned only when accepted. The original is not changed. 404 if no stored recipe; 422 for an unknown dish. |
| `POST /dishes/videos` | `{"dish_id":"..."}` | Dish ID, video candidates (`video_id`, title, channel, thumbnail), search URL, and `stored` or `discovered` source. 422 for an unknown dish. |

### Recognition, ingredient, and telemetry routes

| Method and path | Request | Response and behavior |
| --- | --- | --- |
| `POST /analyze` | Multipart `image` (one image) or repeated `images` (2–15); JPEG, PNG, WebP, HEIC, or HEIF; each file up to 16 MiB and total up to 15 MiB | Candidate names, raw recognized text, and confidence. The two multipart forms are mutually exclusive. |
| `GET /vision/capabilities` | None | Recognition provider mode and review capability information. |
| `POST /analyze/review` | Multipart image input; JPEG, PNG, or WebP; total up to 15 MiB | Candidates plus review status, provider mode, confidence threshold, and image count. |
| `GET /recipes/ingredients` | None | Ingredient names for client-side completion. |
| `POST /recipes/ingredient-suggestions` | `{"ingredients":["..."]}` (up to 60 names) | Suggestions ranked with ready-recipe and recipe counts and matching dish names. |
| `POST /telemetry/events` | Installation/session IDs, app version, and up to 100 events | HTTP 202 with accepted-event count; accepts zero when telemetry is disabled. |
| `GET /health`, `GET /ready` | None | Liveness (`ok`) and readiness (`ready`); readiness also requires a nonempty dish catalog. |

Validation errors generally return 422. Model or upstream-provider failures return 502; unavailable providers/configuration can return 503. Oversized recognition payloads return 413 and unsupported image types return 415. Exact schemas and per-route details are generated from the running server's OpenAPI document. The former `/recipes/recommend` and `/recipes/recommendations` routes in the old API Reference are not part of this checkpoint.

## 5. State, Failure Handling, and Limits

- Profile, fridge ingredients, favorites, appearance and usage-data preference are local. Recipe/video responses and AI revision state are held in the active app ViewModels.
- Camera denial does not block manual entry or gallery selection. Recognition results remain provisional until the user saves them.
- Dish suggestion and revision calls depend on the configured model provider. Failures are returned as API errors; the app presents retryable errors where supported.
- A source recipe is still returned if YouTube credit lookup fails, but title/channel may be blank. Video search can fail independently of recipe retrieval.
- The catalog and optional JSON files are loaded into process memory at startup. Changing an external file requires a server restart; there is no online database update path.
- Recipe data may be incomplete, and model-generated revisions are suggestions, not verified cooking or allergy advice. Cooking tools and allergies are not applied to dish suggestions in this checkpoint.
- The demo server has no user authentication or general rate limit. API credentials remain server-side. HTTP is permitted only for the demo server IP and localhost; a different production host requires HTTPS configuration.

## 6. Deployment and Design Decisions

| Decision | Reason and boundary |
| --- | --- |
| Personal state stays on device | Avoids server accounts and keeps fridge/profile/favorites separate from shared dish data. |
| Dish catalog and recipes are files at runtime | Small, deterministic read-only inputs can be schema-validated at startup. Bulk data is mounted from an external directory and is not committed. This is the current implementation, not the database target in the requirements. |
| YouTube metadata is looked up live | The recipe file retains only video IDs; title/channel metadata is fetched and cached temporarily rather than stored indefinitely. |
| AI services are server-owned | Keeps API keys out of the APK and allows deployment to choose mock or live providers. |
| Compose deployment has no database service | nginx proxies to one FastAPI/Uvicorn service. Recipe/video files are mounted read-only; optional telemetry has a separate writable directory. |

The reference deployment uses Docker Compose with nginx and FastAPI/Uvicorn; it has no database service, authentication, or general API rate limit. The team demo uses HTTP on port 80. Runtime secrets are supplied through a protected environment file, and recipe/video artifacts are supplied separately from the source checkout.

See [[Testing Documentation|Testing-Documentation]] for checks at the checkpoint and [[Research Records|Research-Records]] for data collection and evaluation history. For the running service's generated schema, open `/openapi.json`; interactive API documentation is available at `/docs` and `/redoc`.
