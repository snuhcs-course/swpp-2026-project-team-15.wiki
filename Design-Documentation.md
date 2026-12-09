# My Little Chef — Design Documentation

**Team 15 · Iteration 5 · 2026-12-04 · v1.4**

**Implementation:** ONE Store 1.0.1 (versionCode 2), source [465f8b7](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/465f8b773fba242122d1d0cb300bf6ff24f1c761).

**Revision history.** v0.1–0.8 documented the integrated app and data design. v0.9–1.1 described the YouTube-based catalog and runtime API. v1.2–1.3 added telemetry, design patterns and the alpha fixes. v1.4 records the merged Android redesign and summarizes the runtime contracts.

## 1. System architecture

![System architecture](images/architecture-en.svg)

*Android client, Oracle Cloud services and external providers. Icons use Simple Icons.*

| Layer | Design and rationale |
| --- | --- |
| Android | Kotlin and Jetpack Compose render the fridge, dish list and profile. ViewModels hold request state. Preferences DataStore keeps the inventory, nickname, pantry, favorites, theme and consent on the device. CameraX handles capture. Retrofit and OkHttp send HTTP requests. |
| API and data | nginx routes to FastAPI/Uvicorn in Docker Compose. The server loads the catalog, ingredient mappings and optional structured recipe and video files at startup. Read-only JSON inputs make the runtime catalog reproducible. |
| External providers | Server-side vision and language-model adapters keep API credentials out of the APK. YouTube Data API v3 verifies videos and supplies current metadata. |
| Deployment | GitHub Actions runs server, Android and ARM checks. A successful main build can deploy automatically. A failed readiness check restores the prior server release. |

[Android source](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/465f8b773fba242122d1d0cb300bf6ff24f1c761/android) · [Server setup](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/465f8b773fba242122d1d0cb300bf6ff24f1c761/server/README.md) · [Deployment](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/465f8b773fba242122d1d0cb300bf6ff24f1c761/deploy/README.md)

## 2. Data model and request flows

| State | Data and ownership |
| --- | --- |
| Personal data | The app stores fridge and profile data locally. The running ViewModels hold recipe and video responses. |
| Shared catalog | A stable dish ID joins a catalog entry with its optional recipe and video snapshot. The recipe carries amounts when available, ingredient roles, ordered steps, tips and a source video ID. Unknown or unavailable data stays identifiable. |
| Video metadata | External files retain video IDs. The server retrieves title and channel, checks playability and caches lookups temporarily. |
| Usage events | Opt-in batches use random install and session IDs. The server validates allowed names and fields and writes to a separate JSONL file. |

The offline recipe pipeline verifies videos and structures recipe details with a model. Its November reference snapshot recorded 128 dishes and 450 verified links across 440 distinct videos. These are catalog coverage counts. [Collection methods](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/465f8b773fba242122d1d0cb300bf6ff24f1c761/research/experiments/dish_recipes)

| Client action | API and resulting behavior |
| --- | --- |
| Review photo or sweep | `POST /analyze/review` validates one photo or 2–15 frames and returns candidates. Saving the reviewed list changes the local inventory. |
| Browse dishes | `POST /dishes/suggest` selects from the catalog. A stored recipe and the current inventory determine availability on the card. |
| Read or revise a recipe | `POST /dishes/recipe` returns the recipe and per-ingredient availability. `POST /dishes/revise` checks whether revision is feasible and validates eligible model replies. The response identifies a revision, refusal or failure and retains the original. |
| Browse videos and ingredients | `POST /dishes/videos` returns verified candidates. `GET /recipes/ingredients` supports completion, and `POST /recipes/ingredient-suggestions` ranks additions. |
| Send usage data | `POST /telemetry/events` accepts validated usage batches. `GET /health` and `GET /ready` report service and catalog status. |

The running API serves generated schemas at `/openapi.json` and interactive documentation at `/docs`. Camera denial leaves gallery and manual entry available. A video lookup failure leaves stored recipe details available. Model and network errors have retry or original-recipe paths where applicable.

![Recipe revision validation](images/revision-flow-en.svg)

*The revision gate checks ingredient availability and retries a rejected model response once.*

## 3. Design patterns

### Strategy — ingredient recognition

**Where.** `VisionProvider` in `app/vision/providers.py` defines the strategy interface. The app factory in `app/main.py` selects OpenRouter, Gemini or a deterministic fixture. The recognition route validates the upload and delegates detection.

**Why.** A single provider interface avoids branching on the vendor in each route and lets validation and review tests exercise the same route with a fixture. Multi-image support can extend the strategy while preserving the image contract.

```python
class VisionProvider(Protocol):
    def detect(self, image: bytes, mime_type: str) -> list[DetectedItem]: ...
```

[Provider implementations](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/465f8b773fba242122d1d0cb300bf6ff24f1c761/server/app/vision)

### Decorator — recipe video credit

**Where.** `RecipeStore` implements `RecipeBook`. `CreditedRecipes`, in `app/dishes/recipes.py`, implements the same contract and wraps the store. The app composition installs the wrapper when YouTube verification is configured.

**Why.** The decorator lets callers read the same recipe interface with or without verified credits. It keeps external lookup out of persistence, retains the recipe on lookup failure and uses separate caches for successful and failed lookups.

```python
def get(self, dish_id: str) -> SourceRecipe | None:
    recipe = self._recipes.get(dish_id)
    if recipe is None or recipe.video is None:
        return recipe
    title, channel = self._credit(recipe.video.id)
    video = RecipeVideo(id=recipe.video.id, title=title, channel=channel)
    return recipe.model_copy(update={"video": video})
```

[Recipe store and decorator](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/465f8b773fba242122d1d0cb300bf6ff24f1c761/server/app/dishes/recipes.py) · [Composition](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/465f8b773fba242122d1d0cb300bf6ff24f1c761/server/app/dishes/dependencies.py)

## 4. Iteration 5 changes and verification

- **Telemetry.** PR 31 added crash and ANR reporting, cooking, video and favorite events, plus beta filters. The app sends usage batches after consent; account data, ingredient text and photos are excluded.
- **Alpha fixes.** PR 33 aligned tour highlights, reconciled missing ingredients between the card and recipe, and caught unavailable ingredients in revised instructions.
- **Android redesign.** PR 34 updated navigation styling, fridge layout, recipe controls, profile appearance and Compose previews. The merge changed Android UI files. The Testing Documentation gives the build-specific evidence.

Strategy and Decorator were already present in Iteration 4. The current implementation and its tests are documented above; a separate Iteration 5 refactor has no verified implementation in this snapshot.

[PR 31](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/31) · [PR 33](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/33) · [PR 34](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/34) · [Main CI](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/47336988020)

[Earlier Wiki revision](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Design-Documentation/e6991c854b2885a25ed67156918d59e3db66e845)
