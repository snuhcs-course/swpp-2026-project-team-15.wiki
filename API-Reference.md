# API Reference

**Languages:** [[English|API-Reference]] · [[한국어|API-Reference-ko]]

This page explains how the Android client uses the current server API. Endpoint and model tables below are generated from OpenAPI; workflow notes describe behavior that schemas alone cannot express. See [[Design Documentation|Design-Documentation]] for architecture and [[Testing Documentation|Testing-Documentation]] for verification.

## Usage sequence

1. Send a photo as multipart field `image` to `POST /analyze`. Results are unconfirmed names; the user reviews/edits them before saving.
2. Read `GET /recipes/catalog`. Resolve confirmed names to the returned IDs; the client uses trimmed, case-insensitive exact matching with the existing 달걀→계란 fallback. Disclose unmapped names.
3. Send `ingredient_ids` and optional `revision_limit` to `POST /recipes/recommendations`, with the catalog's `version` in `X-Ingredient-Catalog`. The Android client sends this header; the server currently permits omission.
4. Render source originals separately from `revised`, `refused`, `failed` and `not_attempted`. HTTP200 does not imply AI revision succeeded. Server array order is not a client display-sort contract.
5. Restore a saved original through `GET /recipes/source/{recipe_id}` without regenerating AI suggestions. `/recipes/recommend` remains the legacy name-based endpoint with a different staple policy.

Only water is assumed available under the integrated policy. The current560-ingredient dataset is incompatible with the older701-item ID catalog; do not copy IDs across datasets. Mock vision replays fixtures and mock revision returns a labeled refusal.

## Interactive documentation and schema

After starting the server using the repository README, open the configured server base URL plus `/docs` (Swagger UI), `/redoc` or `/openapi.json`. These paths are relative to your running server; no publicly deployed server is implied. This Wiki provides a readable contract without requiring a running server.

The [OpenAPI snapshot](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-15/api/openapi.json) is generated from the same application factory without running requests or reading private recipe data. It is a generated artifact, not a second manually maintained specification. Python generation converts schema structure into Markdown; it does not translate English/Korean prose. Edit route/schema declarations for contract changes and regenerate the reference.

## Runtime-error notes and declaration gaps

The current source handlers also return409 on catalog-version mismatch,422 for unknown IDs/invalid revision limits,404 for a missing original and503 for unavailable catalog/source data. `POST /analyze` rejects unsupported media with415 and empty uploads with422, and distinguishes provider502/503 failures. Some responses are not explicitly declared in OpenAPI, so the generated response tables are incomplete as a description of runtime behavior. This reference records the gap rather than inventing schema declarations; the missing declarations remain a source-documentation follow-up.

Python validators also enforce behavior not completely expressible in OpenAPI, including outcome-field consistency and deduplicating ingredient IDs. Structural validation is not food-safety or semantic validation. [[Testing-Documentation]] records the actual test scope.

<!-- openapi-generated:start -->

## Generated API contract

This section is generated from FastAPI's declared OpenAPI schema, not translated by a language model.

Source: `236a6055e87f472056b6976ff2fdf987a03431b2`. OpenAPI `3.1.0`; app metadata version `0.1.0`.

Schema SHA-256: `e6b94190047680136b817a4ae85b759a4099ee6bd07ea9290e65ecbaf3f55075`.

Only declared responses appear below; see the runtime-error notes above for known declaration gaps.

### POST `/analyze`

Detect ingredients in a photo

Return ingredient candidates for the user to confirm; nothing is saved to the fridge.

Request body: `multipart/form-data`, required `true`, schema `Body_analyze_photo`.

| Declared response | Description | Body schema |
| --- | --- | --- |
| 200 | Successful Response | application/json: AnalyzeResponse |
| 415 | Not a JPEG, PNG, WebP, HEIC or HEIF image | application/json: ErrorResponse |
| 422 | Validation Error | application/json: HTTPValidationError |
| 502 | Recognition failed or returned bad output | application/json: ErrorResponse |
| 503 | Recognition temporarily unavailable; retry | application/json: ErrorResponse |

### GET `/health`

Liveness check

| Declared response | Description | Body schema |
| --- | --- | --- |
| 200 | Successful Response | application/json: object |

### GET `/recipes/catalog`

Get the versioned ingredient catalog

| Declared response | Description | Body schema |
| --- | --- | --- |
| 200 | Successful Response | application/json: IngredientCatalog |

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

| Parameter | In | Required | Type | Constraints |
| --- | --- | --- | --- | --- |
| X-Ingredient-Catalog | header | false | string / null | — |

Request body: `application/json`, required `true`, schema `RecommendationsRequest`.

| Declared response | Description | Body schema |
| --- | --- | --- |
| 200 | Successful Response | application/json: RecommendationsResponse |
| 422 | Validation Error | application/json: HTTPValidationError |
| 503 | Recipe source is unavailable | — |

### GET `/recipes/source/{recipe_id}`

Restore a saved recipe original without AI

| Parameter | In | Required | Type | Constraints |
| --- | --- | --- | --- | --- |
| recipe_id | path | true | integer | — |

| Declared response | Description | Body schema |
| --- | --- | --- |
| 200 | Successful Response | application/json: SourceRecipe |
| 422 | Validation Error | application/json: HTTPValidationError |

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
| image | yes | string | — | Fridge or pantry photo, sent unchanged |

### CatalogIngredient

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| ingredient_id | yes | integer | — | — |
| name | yes | string | — | — |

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

### IngredientCatalog

| Field | Required | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| ingredients | yes | array&lt;CatalogIngredient&gt; | — | — |
| version | yes | string | — | — |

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
