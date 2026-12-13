# My Little Chef

An Android app that recommends dishes from ingredients you already have.
**SNU SWPP Fall 2026 · Team 15**

## Start here

| Document                                                           | Read it for                                                                      |
| ------------------------------------------------------------------ | -------------------------------------------------------------------------------- |
| [Requirements and Specifications](Requirements-and-Specifications) | Product goals, user stories, acceptance criteria and non-functional requirements |
| [Design Documentation](Design-Documentation)                       | Android and server architecture, recipe catalog, APIs and design choices                   |
| [Testing Documentation](Testing-Documentation)                     | Test plans, reproducible checks and dated results                                |
| [Beta Testing Plan](Beta-Testing-Plan)                             | Objectives, testers, telemetry and AI evaluation for the 7–11 December beta      |
| [Release Readiness Report](Release-Readiness-Report) | Beta evidence, remaining risks and provisional release decision |
| [Project Management](Project-Management)                           | Schedule, meeting records and iteration coordination                             |
| [Research Records](Research-Records)                               | Historical alternatives and prototype evidence                                   |

## Current implementation

My Little Chef accepts a photo, a short sweep video or typed ingredients. Users review the candidates before saving them to their fridge on the phone. The app recommends dishes, shows missing ingredients and opens the source recipe and video. An optional AI adjustment adapts a recipe to available ingredients. The source recipe remains available after an adjustment or refusal.

Android keeps inventory, profile and favorites in local DataStore. FastAPI loads a file-backed catalog of dishes, structured recipes and YouTube video references. The app sends allowlisted usage and reliability events after consent. [Privacy Policy](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Privacy-Policy)

The beta uses ONE Store version 1.0.1 (versionCode 2), built from [465f8b7](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/465f8b773fba242122d1d0cb300bf6ff24f1c761). [Install from ONE Store](https://m.onestore.co.kr/v2/ko-kr/app/0001013254)

## AI collaboration reports

- [[Iteration 1|AI-Collaboration-Report-Iteration-1]] — team report and linked contributor input records.
- [[Iteration 2|AI-Collaboration-Report-Iteration-2]] — team report and linked contributor input records.
- [[Iteration 3|AI-Collaboration-Report-Iteration-3]] — team report and linked contributor input records.
- [[Iteration 4|AI-Collaboration-Report-Iteration-4]] — team report and linked contributor input records.
- [[Iteration 5|AI-Collaboration-Report-Iteration-5]] — team report and linked contributor input records.

## Resources

[Code and setup](https://github.com/snuhcs-course/swpp-2026-project-team-15) ·
[Figma](https://www.figma.com/design/bxDeYMiAzC9LY7oHNj2OQV/my-little-chef?t=4IKrs5VSkKNKfJMZ-1)
