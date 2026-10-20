# My Little Chef — Design Documentation

**Team 15 · Iteration 2 implementation candidate · 2026-10-20 · version 0.4**

This page describes the integrated Android/server design for Iteration 2. The implementation candidate is verified on its feature branch and is not yet merged into main.

**Languages:** [[English|Design-Documentation]] · [[한국어|Design-Documentation-ko]]

The Korean companion reflects the same Iteration 2 checkpoint (version 0.4). Major changes are recorded below; earlier versions remain available in Wiki history.

## Document Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 0.1 | 2026-09-30 | Initial design based on the proposal and early recognition and recipe research. |
| 0.2 | 2026-10-07 | Incorporated the Android prototype, recipe database, and TA feedback; separated current components from the proposed integration. |
| 0.3 | 2026-10-09 | Refined the architecture, data model, draft interfaces, technology choices, and integration limits. |
| 0.4 | 2026-10-20 | Implemented app/server integration, versioned catalog, AI outcome handling, current source/deployment boundary |

## 1. System Architecture

![Integrated architecture](images/architecture-iter2.svg)

The Android app runs on a USB phone and FastAPI on the laptop; adb reverse maps phone localhost8000 to the server. Android uses Kotlin, Compose, CameraX, ViewModels, Retrofit/OkHttp/Gson and Hyeokjun's DataStore repositories. Backend uses uv, FastAPI/Pydantic, SQLModel/SQLite, google-genai and Suhyeon's filtering/revision modules. pytest/pytest-cov/ruff, JUnit/AndroidX/JaCoCo and pre-commit support development. python-dotenv is a development dependency for the existing experiment CLI and explicit live checker. minSdk26/target36/compile37 and Java11 source compatibility remain unchanged. The entry environment supplies JDK21; the existing Gradle daemon criteria select/provision JDK25.

Original UI/domain/repositories and author attribution are preserved. New integration modules sit at the canonical-ID, transport and presentation boundaries rather than replacing the original filtering/revision algorithms. Legacy MyLittleChefApi and its tests remain supported; app navigation explicitly injects the new RecipeSource. No fallback silently switches failed new requests to the old staple policy.

## 2. Data and APIs

![Database relationships](images/database-iter2.svg)

Recipe has metadata and text servings/cooking_time; RecipeStep holds ordered source instructions/tips; RecipeIngredient preserves repeated ingredient IDs with quantity/type/original labels. Tool/allergen associations are empty. DataStore keeps names/profile/onboarding/favorite IDs; canonical IDs are resolved against the active server catalog instead of being permanently guessed from old IDs.

The new private bundle contains 537 recipes/2870 steps/560 ingredients/5933 relationships. The old701-item runtime is preserved separately. Shared ingredient IDs change meaning, including old204=된장 versus new204=물. The importer/schema for the new bundle removes source URL/step image URL columns. Data rights are not established for redistribution; no private CSV/DB/results are committed. An immutable imported DB is used while serving.

The API supports photo analysis, versioned ingredient lookup, integrated recommendations and favorite-original restoration. See [[API Reference|API-Reference]] for usage order, generated endpoint/model contracts and the distinction from the legacy name-based endpoint.

The client resolves exact trimmed case-insensitive names, then the existing 달걀→계란 alias only if there is no exact match. Unknown or ambiguous names stay unmapped and are disclosed. It sends X-Ingredient-Catalog; a changed catalog returns409 before revision. Water must actually have the expected meaning. The hash detects catalog differences, not data provenance, schema completeness or cooking safety.

## 3. Algorithms and AI

Suhyeon's policy selects candidates with general matches≥2 or main match≥1. Filtering counts exclude water and resolved seasonings from numerator/denominator; only water is assumed available. No automatic old ten-seasoning assumption or server synonym equivalence is added. Android recommended order uses missing_count, descending matched_count, then recipe ID. Hyeokjun's other sort modes are reused with the filtering count; the full list of absent ingredients remains separate.

Vision mock chooses a recorded response by image hash. Configured Gemini recognition is distinct from that fixture. The app prepares photos to a maximum dimension 2048px, retains selected EXIF and removes GPS; the server forwards the received content. Sample image-token observations do not imply universal constant cost.

Revision uses the original provider interface, prompt/schema and bounded sequential plan. Gemini can use the existing key/model through the documented compatibility endpoint, without replacing the adapter. Default mock revision is a labeled refusal. revised/refused/failed/not_attempted and individual/shared failures remain distinct, including within HTTP200. Structural validation is not semantic repair or allergy/food-safety verification.

## 4. State, concurrency and presentation

The new recommendation client uses read 210seconds/call 240seconds, accommodating default three sequential 60-second calls with transport headroom; automatic transport retry is disabled. Refresh cancels the old coroutine, rethrows cancellation and uses a generation guard so older responses cannot replace current inventory results. This cannot guarantee cancellation of synchronous server/provider work; automatic paid retries are not used.

Loading, empty, unmapped names and transport/server errors are distinct. The existing design is retained, adding only explanatory states, retry and original/suggestion selection. Original text quantities/servings/tips remain readable. Favorites restore source originals without rerunning AI; previous suggestions are not promised after restart. Tools/allergies and reliable serving conversion remain limitations rather than fabricated capabilities.

## 5. Design decisions and current limits

Client-server keeps secrets off the APK and permits provider replacement. Versioned runtime mapping preserves the name-based repository and prevents known ID mixing. Separate adapters retain existing contributor interfaces/tests. Explicit source/suggestion views avoid silently substituting AI output for original instructions.

Allergy/tool filtering, authoritative one-serving conversion and source URLs remain unavailable. A structural AI response does not establish semantic correctness or cooking safety. The runtime archive can run independently with an external matching DB; actual cloud/beta deployment is not established by these checks. Test plans, commands and measured results are on [[Testing-Documentation]].

## Source and deployment boundary

Android's Gradle root is android/. Both API clients use BuildConfig.SERVER_BASE_URL, configured with -PserverBaseUrl=<https://your-api.example/> (trailing slash required), defaulting to USB localhost. Runtime API/filtering/revision code remains under server/. Feature exploration and benchmarks live in root research/; automatic assertions live under server/tests/, with an explicit non-collected live check in tests/manual. Existing research package names are retained for contributor compatibility. Root research supports future topic prototypes and comparison baselines; adopted features move into the product implementation with regression tests.

Dependency definitions are centralized in server/pyproject.toml and uv.lock; the old partial requirements.txt was removed. scripts/package_server.py selects only48 committed runtime files, vision mock fixtures, dependency/config metadata and instructions, recording source/file hashes. It excludes tests, research, credentials and recipe data. Install the extracted server with uv sync --locked --no-dev and provide the matching imported DB separately. This artifact does not include Docker/nginx/cloud provisioning.

## Implementation reference

Source: [PR #11](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/11), commit `236a6055e87f472056b6976ff2fdf987a03431b2`. This feature branch is verified but not merged into main.

## Supporting records

[[Research Records|Research-Records]] preserves historical alternatives and prototype findings. The data model and decisions above describe the currently adopted implementation; [[Testing Documentation|Testing-Documentation]] records verification against requirements.
