> Project: My Little Chef (SNU SWPP Fall 2026, Team 15)<br>
> Maintainer: Recipe Database<br>
> Milestone: Iteration 1 (Planning & Prototyping)<br>
> Status: SQLite prototype implemented; data refinement and integration ongoing.

## Overview

This database is built from publicly available data collected from CSV format. The raw data is converted into entity-specific CSV files based on the designed ER schema, which can then be imported into SQLite using a Python script. Further data processing and refinement are still needed.

## Data Sources

- Ingredient data: [레시피 재료정보](https://data.mafra.go.kr/opendata/data/indexOpenDataDetail.do?data_id=20150827000000000465)
- Recipe information data: [레시피 기본정보](https://data.mafra.go.kr/opendata/data/indexOpenDataDetail.do?data_id=20150827000000000464)
- Recipe data: [레시피 과정정보](https://data.mafra.go.kr/opendata/data/indexOpenDataDetail.do?data_id=20150827000000000466)

## Schema and data

### ER Diagram

```mermaid
erDiagram
    Recipe ||--|{ RecipeStep : has
    Recipe ||--o{ RecipeIngredient : uses
    Ingredient ||--o{ RecipeIngredient : appears_in
    Recipe ||--o{ RecipeCookingTool : requires
    CookingTool ||--o{ RecipeCookingTool : used_in
    Ingredient ||--o{ IngredientAllergen : associated_with
    Allergen ||--o{ IngredientAllergen : associated_with

    Recipe {
        int recipe_id PK
        varchar(100) name
        text description
        varchar(50) cuisine_type
        varchar(50) category
        varchar(20) cooking_time
        varchar(20) calories
        varchar(20) servings
        varchar(50) difficulty
        varchar(2048) main_image_url
        varchar(2048) source_url
    }

    RecipeStep {
        int step_id PK
        int recipe_id FK
        int step_number
        text instruction
        varchar(2048) image_url
        text tip
    }

    Ingredient {
        int ingredient_id PK
        varchar(100) name
    }

    RecipeIngredient {
        int recipe_ingredient_id PK
        int recipe_id FK
        int ingredient_id FK
        varchar(100) quantity_text
        varchar(7) ingredient_type_code
        varchar(50) ingredient_type
        varchar(255) original_name
    }

    CookingTool {
        int tool_id PK
        varchar(100) name
    }

    RecipeCookingTool {
        int recipe_id PK, FK
        int tool_id PK, FK
    }

    Allergen {
        int allergen_id PK
        varchar(100) name
    }

    IngredientAllergen {
        int ingredient_id PK, FK
        int allergen_id PK, FK
    }
```

### Data

| Table                                 | Purpose                                       |  Rows |
| ------------------------------------- | --------------------------------------------- | ----: |
| `recipe`                              | Recipe details and source URL                 |   537 |
| `recipe_step`                         | Cooking instructions                          | 2,870 |
| `ingredient`                          | Distinct ingredient names                     |   701 |
| `recipe_ingredient`                   | Ingredients, quantities, and types per recipe | 5,933 |
| `cooking_tool`, `recipe_cooking_tool` | Tools and recipe–tool links                   |     0 |
| `allergen`, `ingredient_allergen`     | Allergens and ingredient–allergen links       |     0 |

`recipe` has a one-to-many relationship with `recipe_step`. The three link tables represent many-to-many relationships between recipes and ingredients, recipes and tools, and ingredients and allergens.

`recipe_step` uses a separate `step_id` because source step numbers are not always unique within a recipe. `recipe_ingredient` uses a separate `recipe_ingredient_id` so repeated occurrences of the same ingredient retain their own quantities and types. The prepared CSV uses the source ingredient row number for this ID.

`Ingredient.name` removes group prefixes such as `[양념장]`; `RecipeIngredient.original_name` preserves the source text. `quantity_text` preserves amounts such as `200g` or `약간`. The source classifications (main ingredient, secondary ingredient, seasoning) are retained in `ingredient_type_code` and `ingredient_type`. They do not indicate whether an ingredient is required or which step uses it. There is no separate `Source` table; a recipe URL is stored in `recipe.source_url`.

The row counts reflect the current SQLite prototype and may change as the source data is updated.

## Build the database

The eight entity CSVs (`Recipe.csv`, `RecipeStep.csv`, `Ingredient.csv`, `RecipeIngredient.csv`, `CookingTool.csv`, `RecipeCookingTool.csv`, `Allergen.csv`, and `IngredientAllergen.csv`) must be supplied separately; they are not committed to the repository. Place them in `data/recipes/`, then run from the repository root:

```powershell
python server/db/import_recipes.py
```

To use another CSV folder or database path:

```powershell
python server/db/import_recipes.py --csv-dir "path/to/csvs" --db "path/to/new-recipes.sqlite3"
```

The importer uses Python's standard library. It checks CSV headers, positive integer IDs, string lengths, and foreign keys; blank cells become SQL `NULL`. It refuses to overwrite an existing database and removes a newly created database if import fails. The default database path is `data/recipes/recipes.sqlite3`.

## Current limits

- Recipe servings and ingredient quantities in the current entity CSVs reflect the source data so they need to be converted for one-person serving.
- Ingredient synonyms and source typos have not been fully normalized.
- Cooking-tool and allergen tables have no data yet.
- The data provider confirmed that the source recipe and step image URL fields are unused. Images for selected recipes need another source.
- SQLAlchemy models, Alembic migrations, and recipe APIs are outside this DB implementation.

## Related commits

| Commit                                                                                 | Change                                             |
| -------------------------------------------------------------------------------------- | -------------------------------------------------- |
| [`95b3836`](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/95b3836) | Added the SQLite schema                            |
| [`d2bee8e`](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/d2bee8e) | Documented CSV import                              |
| [`b67692c`](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/b67692c) | Added the CSV importer                             |
| [`2e4732c`](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/2e4732c) | Preserved source ingredient row IDs and type codes |
| [`0405ffc`](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/0405ffc) | Documented ingredient-name handling                |
