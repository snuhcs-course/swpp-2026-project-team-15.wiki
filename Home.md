# My Little Chef

**Languages:** [[English|Home]] · [[한국어|Home-ko]]

A photo-assisted fridge inventory and recipe browsing app for small households.
**SNU SWPP Fall 2026 · Team 15**

## Start here

| Document | Read it for |
| --- | --- |
| [Requirements and Specifications](Requirements-and-Specifications) | Product goals, user stories, acceptance criteria and implementation status |
| [User Flow](User-Flow) | Current screens, user actions and transitions |
| [Design Documentation](Design-Documentation) | Android/server architecture, database, APIs and design choices |
| [Testing Documentation](Testing-Documentation) | Test plans, reproducible checks and dated results |
| [Project Management](Project-Management) | Schedule, meeting records and iteration coordination |
| [Research Records](Research-Records) | Historical alternatives and prototype evidence |

## Current implementation — Iteration 3

The app recognizes ingredient candidates, lets users review and save names, and
uses the original name-based recipe API for lists, detail, sorting and favorites.
Fridge/profile/onboarding/favorite IDs use the contributor DataStore implementation.
There is no original/AI suggestion toggle or catalog-ID mapping in the current app.
The contributor ID-based recipe revision API remains a separate server capability.

The development backend runs on Oracle ARM with nginx, FastAPI/Uvicorn and
PostgreSQL. OpenRouter handles live photo recognition; local/CI tests use mocks.
See [[Design Documentation|Design-Documentation]] and [[API Reference|API-Reference]].

**Checkpoint:** source/deployed candidate `1962267`, 2026-10-22;
[PR #12](https://github.com/snuhcs-course/swpp-2026-project-team-15/pull/12) is open.
The previous integration PR #11 is merged. Current implementation is distinct from
unimplemented product requirements and the [[Iteration 2 checkpoint|Iteration-2-Implementation-Notes]].

## AI collaboration reports

- [[Iteration 1|AI-Collaboration-Report-Iteration-1]] — team report and linked contributor input records.
- [[Iteration 2|AI-Collaboration-Report-Iteration-2]] — team report and linked contributor input records.
- Iteration 3 team report: prepare at iteration close.

## Resources

[Code and setup](https://github.com/snuhcs-course/swpp-2026-project-team-15) ·
[Figma](https://www.figma.com/design/bxDeYMiAzC9LY7oHNj2OQV/my-little-chef?t=4IKrs5VSkKNKfJMZ-1)
