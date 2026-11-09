# My Little Chef

**Languages:** [[English|Home]] · [[한국어|Home-ko]]

A photo-assisted fridge inventory and recipe browsing app for small households.
**SNU SWPP Fall 2026 · Team 15**

## Start here

| Document                                                           | Read it for                                                                      |
| ------------------------------------------------------------------ | -------------------------------------------------------------------------------- |
| [Requirements and Specifications](Requirements-and-Specifications) | Product goals, user stories, acceptance criteria and non-functional requirements |
| [User Flow](User-Flow)                                             | Current screens, user actions and transitions                                    |
| [Design Documentation](Design-Documentation)                       | Android/server architecture, database, APIs and design choices                   |
| [Testing Documentation](Testing-Documentation)                     | Test plans, reproducible checks and dated results                                |
| [Project Management](Project-Management)                           | Schedule, meeting records and iteration coordination                             |
| [Research Records](Research-Records)                               | Historical alternatives and prototype evidence                                   |

## Current implementation — Iteration 3

The app recognizes ingredients from photos or short videos and lets users review and edit the detected candidates before saving them to the fridge inventory. It supports adding and deleting ingredients and configuring commonly available ingredients. Fridge inventory, profile, onboarding, and favorite recipe IDs are stored locally using DataStore.

The name-based API supports recipe recommendations, detail views, sorting, and favorites, along with recipe images and suggestions for additional ingredients to purchase. When explicitly requested by the user, the app calls the ID-based API for AI recipe Revision and allows users to compare original recipes with AI suggestions in the detail screen.

The backend uses nginx, FastAPI/Uvicorn, and PostgreSQL on Oracle ARM, with OpenRouter providing image recognition and AI recipe Revision. Cooking tools and allergy information are stored locally but are not currently included in recommendation requests. AI suggestions are not verified for cooking safety or allergy suitability.

Implementation checkpoint: 2026-11-06 `main` commit [41b2b7c](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/41b2b7c7248894240d65974dbf8b2e06e65a5b09). Implementation and test results, incomplete requirements, and API specifications are documented separately in [[Design Documentation|Design-Documentation]], [[Testing Documentation|Testing-Documentation]], and [[API Reference|API-Reference]].

## AI collaboration reports

- [[Iteration 1|AI-Collaboration-Report-Iteration-1]] — team report and linked contributor input records.
- [[Iteration 2|AI-Collaboration-Report-Iteration-2]] — team report and linked contributor input records.
- [[Iteration 3|AI-Collaboration-Report-Iteration-3]] — team report and linked contributor input records.
- Iteration 4 team report: to be prepared at the end of the iteration.

## Resources

[Code and setup](https://github.com/snuhcs-course/swpp-2026-project-team-15) ·
[Figma](https://www.figma.com/design/bxDeYMiAzC9LY7oHNj2OQV/my-little-chef?t=4IKrs5VSkKNKfJMZ-1)
