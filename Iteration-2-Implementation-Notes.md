# Iteration 2 — Implemented Integration Notes

> Historical checkpoint — this page records the 2026-10-20 integration candidate236a605. Its catalog mapping, AI toggle and favorite-source lookup were later removed when restoring the contributor app. For the current product, see [[User-Flow]] and [[Design-Documentation]].

**Languages:** [[English|Iteration-2-Implementation-Notes]] · [[한국어|Iteration-2-Implementation-Notes-ko]]

**Iteration 2 · Integrated app/server candidate · 2026-10-20**

This page explains the connected user flow, API behavior and current limits. The integration is available on the feature/demo branch; it has not yet been merged into main.

## Working flow

Camera/gallery input → review/edit unconfirmed candidates → persist confirmed refrigerator names → resolve versioned catalog IDs → request recommendations → inspect original recipe and explicit AI outcome. Sorting, saved original recipes and restart restoration are connected. Original contributor histories/UI/domain/repositories and filtering/revision algorithms are preserved.

![Ingredient entry and confirmation](images/wireframes-ingredients-iter2.svg)

![Profile, recipe detail and favorites](images/wireframes-recipes-iter2.svg)

These sketches describe current controls and failure routes; they do not establish an independent usability evaluation or add new acceptance criteria.

## Mapping and APIs

The client matches trimmed, case-insensitive exact names, then the existing 달걀→계란 alias when no exact match exists. Unknown or ambiguous names are disclosed and receive no invented ID. X-Ingredient-Catalog detects a changed catalog before revision. The current560-item catalog must not be mixed with the old701-item dataset: ID204 means water in the current catalog and soybean paste in the old one. Only water is assumed available for the new recommendation policy.

[[API Reference|API-Reference]] explains the six endpoint roles, workflow and generated contract tables.

Source boundaries: [catalog](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/236a605/server/app/recipes/catalog.py), [recommendations](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/236a605/server/app/recipes/recommendations.py), [client catalog mapping](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/236a605/android/app/src/main/java/com/example/mylittlechef/data/recipes/IngredientCatalog.kt) and [RecipeSource](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/236a605/android/app/src/main/java/com/example/mylittlechef/data/recipes/RecipeSource.kt).

## Original content, request state and favorites

Original quantities/servings/steps/tips remain separate from revised/refused/failed/not_attempted outcomes. HTTP200 can contain refusal or partial AI failure. The new transport has210s read/240s call budgets for the original sequential revision plan, disables automatic retry and uses cancellation/generation guards against old responses. Cancellation cannot guarantee stopping synchronous provider work already running on the server. Favorite IDs persist; original lookups do not regenerate AI suggestions. Previously displayed AI suggestions are not persisted.

## Source structure and runnable artifacts

Android's Gradle root is android/. Product API/filtering/revision code is under server/. Active feature exploration lives in root research/; all automated Python assertions are under server/tests/. Required mock response JSONs remain in server/fixtures/vision; the synthetic gallery input is in fixtures/demo and is excluded from the runtime archive.

scripts/package_server.py builds48 committed runtime files plus a source/file-hash manifest. Research, tests, secrets and recipe data are excluded. An independent extraction installed with uv sync --locked --no-dev and served health/catalog/recommendations using an external matching read-only DB. Both Android API clients share BuildConfig.SERVER_BASE_URL; use -PserverBaseUrl=<https://your-api.example/> with a trailing slash, defaulting to USB localhost.

See the [setup README](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/236a605/README.md), [[Design-Documentation]] and [[Testing-Documentation]] for exact commands, architecture and measured results.

## Current limits

Tool/allergy filtering, authoritative one-serving conversion and source attribution URLs are incomplete. Refresh can return the same eligible recipe. Unknown metadata and structural AI success do not establish safe cooking or semantic correctness. Normal mock operation needs no keys and does not measure real-photo recognition accuracy. The private recipe dataset is not redistributed; no actual cloud/beta deployment or independent UAT is claimed.

## Related documentation

[[Design-Documentation]] records the architecture and design decisions; [[Testing-Documentation]] records reproducible checks, results and limitations. Earlier Iteration 1 design versions remain available in Wiki history.

## Implementation and verification reference

Source commit: `236a6055e87f472056b6976ff2fdf987a03431b2` on `iteration-2-demo` and [PR #11](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/11). [Server and Android CI passed](https://github.com/snuhcs-course/swpp-2026-project-team-15/actions/runs/39295503207). This reference identifies the inspected implementation; it does not define the page structure or establish completed course submission.
