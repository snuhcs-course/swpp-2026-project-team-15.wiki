# API Reference

**Team 15 · 2026-10-22 · version 0.5**

**Languages:** [[English|API-Reference]] · [[한국어|API-Reference-ko]]

The Android app uses photo recognition and name-based recipe recommendations. The server also exposes the contributor ID-based filtering/revision contract independently. Source: [`1962267`](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/19622674c5f0bef9fa14ae57cf98386f94a95293). See [[Design Documentation|Design-Documentation]] for architecture and [[Testing Documentation|Testing-Documentation]] for measured results.

## Document Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 0.5 | 2026-10-22 | Regenerated the deployed contract; documented the name-based app, separate ID API, readiness, and current runtime errors. Earlier reference revisions remain in Wiki history. |
| 0.6 | 2026-11-03 | Documented the revision checks, the assumed seasonings in `assumed_ingredient_ids` and the revision settings of the ID recommendation API. |
| 0.7 | 2026-11-03 | Documented `images` (2–15 views) on `POST /analyze`, its limits and error codes; regenerated the contract. |

## App usage

1. Send a photo to `POST /analyze` as multipart field `image`, or 2–15 views of the same fridge as repeated fields `images` (the app's video mode sends the sharpest frames of a 5 s sweep). Several views are recognised in one model request and merged into one candidate list; the response shape is the same. Limits: 15 images and 15 MiB in total per request, 16 MiB per image; `image` and `images` cannot be combined. Review/edit returned candidates before storing confirmed names in the local fridge.
2. Send those names to `POST /recipes/recommend`. The response contains recipe metadata, ingredient names, steps, missing names, and the server's assumed staples.
3. Display the current recipe model and retain favorite IDs locally. Recipe objects are cached in the ViewModel's `seen` map; there is no automatic original-by-ID restoration after restart.

```json
{"ingredients":["달걀","대파","밥"],"max_missing":3,"limit":20}
```

`ingredients` is required; `max_missing` defaults to 3 (0–5), and `limit` defaults to 20 (1–100). This name route expands the configured synonyms/prepared forms and assumes ten staples. At least one actual fridge ingredient must match. Ranking is missing count, descending fridge matches, then recipe ID. It does not run LLM revision.

The original app cancels the previous refresh Job and converts request failures to an empty list with `runCatching`; it has no separate recommendation-error state or generation guard. Its API client has a 60-second read timeout. nginx uses 30 seconds between upstream reads for the name route and 210 seconds for recognition/ID revision.

## Separate ID recommendation API

`POST /recipes/recommendations` accepts `ingredient_ids` and optional `revision_limit` (default 3, range 1–5). IDs must be registered in the server's matching dataset; duplicates are removed. The current app does not call this endpoint. `/recipes/catalog`, `/recipes/source/{recipe_id}`, and `X-Ingredient-Catalog` are not part of the current API.

This policy assumes water and ten configured seasonings, listed in `assumed_ingredient_ids`; every other ingredient, including other seasonings, must be submitted. It selects candidates with general matches ≥2 or main matches ≥1 and returns all filtered candidates. Each selected candidate gets one revision attempt, sequentially by default. A candidate whose dish name contains an unavailable ingredient is refused without a model call. Server array order is not a client display-sort contract.

| Revision state | Meaning |
| --- | --- |
| `revised` | A structured revision result was returned. |
| `refused` | The model declined, or the dish name contains an unavailable ingredient (decided without a model call). |
| `failed` | An attempted candidate failed or its revised recipe used an unavailable ingredient; the response includes allowlisted error metadata. |
| `not_attempted` | Outside the selection limit or skipped after a shared failure. |

HTTP 200 can contain revision failures. Originals remain in the response. A revised recipe is rejected as `failed` (`response_format`, stage `revision`) when its ingredient list contains an unavailable ingredient or a step or tip still names one. The server does not verify source-reference semantics, allergies, or cooking safety. Individual failures allow later candidates to proceed; shared authentication/configuration/quota/provider failures stop the remaining plan. A retry after a rejected answer is an opt-in setting (off by default); silent mock fallback is not used. `RECIPE_REVISION_WORKERS`, `RECIPE_REVISION_PRESCREEN`, `RECIPE_REVISION_RETRY` and the seasoning list are described in the server README. Mock vision replays a fixture; mock revision returns a labeled refusal.

## Health and runtime errors

| Route / condition | Runtime behavior |
| --- | --- |
| `GET /health` | 200 when the API responds; no DB/AI check. |
| `GET /ready` | 200 after loading complete, nonempty sources with water ID 204 present; 503 if unavailable. It does not call AI. |
| Analyze input | Unsupported MIME 415, empty body 422, image over 16 MiB 413. nginx also limits the entire request body to 16 MiB. |
| Analyze provider | Recognition failure 502; temporary provider unavailability 503. |
| ID recommendation input | Unknown IDs or invalid revision limits 422. |
| ID source availability | 503 when the source cannot be read or validated. |
| nginx AI rate limit | IP-based frequency rejection 429; the connection limit has its own default 503 response. |

Some runtime statuses, including `/ready` 503 and image-size 413, are not explicitly declared in OpenAPI. Generated tables list declarations only. Python validators also enforce ID deduplication and revision-field consistency beyond the schema representation.

## Interactive documentation and schema

The deployed development service uses HTTP port 80; domain/TLS configuration remains a release step. Append `/docs`, `/redoc`, or `/openapi.json` to the configured server base URL for interactive documentation. No paid request is needed to view the schema.

The [local snapshot](api/openapi.json) below is generated deterministically from the application factory without recipe-data reads or provider calls. Route/schema declarations are the contract source. The Korean companion shares these generated endpoint/model tables; explanatory prose is maintained in both languages.

Source: [routes](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/recipes/router.py), [schemas](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/recipes/schemas.py), [vision route](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/vision/router.py), [name policy](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/recipes/constants.py), [ID service](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/recipes/recommendations.py), [health checks](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/server/app/main.py), [nginx](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/19622674c5f0bef9fa14ae57cf98386f94a95293/deploy/nginx.conf).

Development service: [Swagger UI](http://158.101.141.165/docs) · [OpenAPI JSON](http://158.101.141.165/openapi.json).

<!-- openapi-generated:start -->

## Generated API contract

This section is generated from FastAPI's declared OpenAPI schema, not translated by a language model.

Source: `0cd7589c4e1528dd355fd9bcfbe88869b68feba3`. OpenAPI `3.1.0`; app metadata version `0.1.0`.

Schema SHA-256: `49435f35baf32a1bd5ff5ddb525d55dccc5bf61fb563aa2df944fdd8f3c019f3`.

Only declared responses appear below; see the runtime-error notes above for known declaration gaps.

### POST `/analyze`

Detect ingredients in a photo or in several views of the same fridge

Return ingredient candidates for the user to confirm; nothing is saved to the fridge.

Send `image` (one photo) or `images` (2 to 15 views of the same fridge).

Request body: `multipart/form-data`, required `false`, schema `Body_analyze_photo`.

| Declared response | Description | Body schema |
| --- | --- | --- |
| 200 | Successful Response | application/json: AnalyzeResponse |
| 413 | An image or the total upload is too large | application/json: ErrorResponse |
| 415 | Not a JPEG, PNG, WebP, HEIC or HEIF image | application/json: ErrorResponse |
| 422 | No image, empty image or too many images | application/json: ErrorResponse |
| 502 | Recognition failed or returned bad output | application/json: ErrorResponse |
| 503 | Recognition temporarily unavailable; retry | application/json: ErrorResponse |

### GET `/health`

Liveness check

| Declared response | Description | Body schema |
| --- | --- | --- |
| 200 | Successful Response | application/json: object |

### GET `/ready`

Database and recipe readiness

| Declared response | Description | Body schema |
| --- | --- | --- |
| 200 | Successful Response | application/json: object |

### POST `/recipes/ingredient-suggestions`

Suggest an ingredient that expands recipe options

Request body: `application/json`, required `true`, schema `IngredientSuggestionRequest`.

| Declared response | Description | Body schema |
| --- | --- | --- |
| 200 | Successful Response | application/json: IngredientSuggestionResponse |
| 422 | Validation Error | application/json: HTTPValidationError |

### GET `/recipes/ingredients`

List known ingredient names

| Declared response | Description | Body schema |
| --- | --- | --- |
| 200 | Successful Response | application/json: IngredientCatalogResponse |

### POST `/recipes/recommend`

Recommend recipes for the fridge

Return recipes that use the given ingredients, fewest missing ingredients first.

Request body: `application/json`, required `true`, schema `RecommendRequest`.

| Declared response | Description | Body schema |
| --- | --- | --- |
| 200 | Successful Response | application/json: RecommendResponse |
| 422 | Validation Error | application/json: HTTPValidationError |

### POST `/recipes/recommendations`

Filter all recipes and revise selected candidates

Return all candidates; client display sorting is independent of AI priority.

Request body: `application/json`, required `true`, schema `RecommendationsRequest`.

| Declared response | Description | Body schema |
| --- | --- | --- |
| 200 | Successful Response | application/json: RecommendationsResponse |
| 422 | Validation Error | application/json: HTTPValidationError |
| 503 | Recipe source is unavailable | — |

## Generated model schemas

Required means the field must be present; a required field can still allow null. Custom Python validators and semantic guarantees are not fully represented by OpenAPI.

### AnalyzeResponse

Unconfirmed candidates: the user must review them before they enter the fridge.

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| candidates | yes | array&lt;IngredientCandidate&gt; | — | — |

### Body_analyze_photo

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| image | no | string / null | — | Fridge or pantry photo, sent unchanged |
| images | no | array&lt;string&gt; / null | — | 2 to 15 views of the same fridge, recognised in one request |

### ErrorResponse

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| detail | yes | string | — | — |

### FilteringCounts

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| main_matched_count | yes | integer | — | — |
| matched_count | yes | integer | — | — |
| missing_count | yes | integer | — | — |

### HTTPValidationError

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| detail | no | array&lt;ValidationError&gt; | — | — |

### IngredientCandidate

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| confidence | yes | number | — | Highest model confidence among merged items, 0-1 |
| name | yes | string | — | Generic ingredient name used for recipe matching |
| raw_texts | yes | array&lt;string&gt; | — | Labels or descriptions seen in the photo |

### IngredientCatalogResponse

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| names | yes | array&lt;string&gt; | — | — |

### IngredientSuggestion

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| name | yes | string | — | — |
| ready_recipe_count | yes | integer | — | — |
| ready_recipe_names | yes | array&lt;string&gt; | — | — |
| recipe_count | yes | integer | — | — |

### IngredientSuggestionRequest

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| ingredients | yes | array&lt;string&gt; | — | Confirmed names in the user's fridge |

### IngredientSuggestionResponse

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| suggestions | yes | array&lt;IngredientSuggestion&gt; | — | — |

### ModelResult

Typed representation of the existing parsed model result, without semantic repair.

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| can_revise | yes | boolean | — | — |
| changes | yes | array&lt;RevisionChange&gt; | — | — |
| reason | yes | string | — | — |
| revised_recipe | yes | RevisedRecipe / null | — | — |

### RecipeRecommendation

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| id | yes | integer | — | — |
| ingredients | yes | array&lt;string&gt; | — | — |
| missing | yes | array&lt;string&gt; | — | Ingredients beyond the fridge and staples |
| name | yes | string | — | — |
| servings | yes | integer / null | — | — |
| steps | yes | array&lt;string&gt; | — | — |
| time_minutes | yes | integer / null | — | — |

### RecipeRevision

An attempted judgment/error or an explicit reason for not attempting.

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| error | no | RevisionError / null | — | — |
| not_attempted_reason | no | enum &#91;"outside_revision_limit", "shared_failure"&#93; / null | — | — |
| result | no | ModelResult / null | — | — |
| status | yes | enum &#91;"revised", "refused", "failed", "not_attempted"&#93; | — | — |

### RecommendRequest

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| ingredients | yes | array&lt;string&gt; | {"examples": &#91;&#91;"달걀", "대파", "밥"&#93;&#93;} | Confirmed ingredient names from the fridge |
| limit | no | integer | {"default": 20, "maximum": 100.0, "minimum": 1.0} | Maximum number of recipes |
| max_missing | no | integer | {"default": 3, "maximum": 5.0, "minimum": 0.0} | Most ingredients a recipe may lack (staples aside) |

### RecommendResponse

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| recipes | yes | array&lt;RecipeRecommendation&gt; | — | — |
| staples_assumed | yes | array&lt;string&gt; | — | Seasonings assumed to be at home |

### RecommendationEntry

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| filtering | yes | FilteringCounts | — | — |
| original | yes | SourceRecipe | — | — |
| recipe_id | yes | integer | — | — |
| revision | yes | RecipeRevision | — | — |

### RecommendationsRequest

Explicit registered inventory; revision_limit bounds attempts, not returned recipes.

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| ingredient_ids | yes | array&lt;integer&gt; | — | — |
| revision_limit | no | integer | {"default": 3, "maximum": 5.0, "minimum": 1.0} | — |

### RecommendationsResponse

Full filtered catalog; array order is not a client display-sort contract.

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| assumed_ingredient_ids | yes | array&lt;integer&gt; | — | — |
| recipes | yes | array&lt;RecommendationEntry&gt; | — | — |
| revision_summary | yes | RevisionSummary | — | — |

### RevisedIngredient

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| ingredient_id | yes | integer | — | — |
| name | yes | string | — | — |
| quantity_text | yes | string / null | — | — |

### RevisedRecipe

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| ingredients | yes | array&lt;RevisedIngredient&gt; | {"minItems": 1} | — |
| name | yes | string | — | — |
| servings | yes | string / null | — | — |
| steps | yes | array&lt;RevisedStep&gt; | {"minItems": 1} | — |

### RevisedStep

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| instruction | yes | string | — | — |
| step_number | yes | integer | — | — |
| tip | yes | string / null | — | — |

### RevisionChange

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| kind | yes | enum &#91;"omission", "substitution", "quantity", "servings", "step"&#93; | — | — |
| reason | yes | string | — | — |
| source_ingredient_row_ids | yes | array&lt;integer&gt; | — | — |
| source_step_ids | yes | array&lt;integer&gt; | — | — |

### RevisionError

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| code | yes | enum &#91;"authentication", "permission", "configuration", "rate_limit", "quota_exceeded", "provider_unavailable", "timeout", "connection", "response_format", "api_error", "internal"&#93; | — | — |
| http_status | no | integer / null | — | — |
| message | yes | string | — | — |
| scope | yes | enum &#91;"individual", "shared"&#93; | — | — |
| stage | yes | enum &#91;"configuration", "api_request", "provider_response", "response_parsing", "revision"&#93; | — | — |

### RevisionSummary

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| attempted_count | yes | integer | — | — |
| limit | yes | integer | — | — |
| selected_count | yes | integer | — | — |
| stopped_error | no | RevisionError / null | — | — |

### SourceIngredient

One original relationship row, including repeated normalized IDs.

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| ingredient_id | yes | integer | — | — |
| ingredient_type | yes | string / null | — | — |
| ingredient_type_code | yes | string | — | — |
| name | yes | string | — | — |
| original_name | yes | string / null | — | — |
| quantity_text | yes | string / null | — | — |
| recipe_ingredient_id | yes | integer | — | — |

### SourceRecipe

Full original recipe snapshot; quantities and servings stay as text.

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| calories | yes | string / null | — | — |
| category | yes | string / null | — | — |
| cooking_time | yes | string / null | — | — |
| cuisine_type | yes | string / null | — | — |
| description | yes | string / null | — | — |
| difficulty | yes | string / null | — | — |
| ingredients | yes | array&lt;SourceIngredient&gt; | — | — |
| name | yes | string | — | — |
| recipe_id | yes | integer | — | — |
| servings | yes | string / null | — | — |
| steps | yes | array&lt;SourceStep&gt; | — | — |

### SourceStep

An original step with its stable source identity and nullable context.

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| instruction | yes | string | — | — |
| step_id | yes | integer | — | — |
| step_number | yes | integer | — | — |
| tip | yes | string / null | — | — |

### ValidationError

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| ctx | no | object | — | — |
| input | no | unspecified | — | — |
| loc | yes | array&lt;string / integer&gt; | — | — |
| msg | yes | string | — | — |
| type | yes | string | — | — |
<!-- openapi-generated:end -->
