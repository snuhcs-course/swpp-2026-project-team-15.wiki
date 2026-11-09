# Meeting Logs

**Languages:** [[English|Meeting-Logs]] · [[한국어|Meeting-Logs-ko]]

These are the previously published Iteration1 summaries. Dates were confirmed by the then-PM; exact meeting times were not supplied. New meetings and current assignments require actual team records.

## Early planning: 2026-09-09 to 2026-09-25

Source: team discussion summary, proposal documents, and dates supplied by the Iteration 1 PM. This is a period summary, not verbatim minutes.

### Timeline

| Date      | Discussion and outcome                                                                                                                                                     |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Sep 9     | Team organized and began project coordination.                                                                                                                             |
| Sep 14    | Brainstormed everyday difficulties, especially the effort of deciding what to cook while living alone and using a small fridge.                                            |
| Sep 16    | Discussed candidate themes after the team presentation and chose to develop the cooking idea.                                                                              |
| Sep 17–18 | Prepared the first proposal. The product direction focused on using available ingredients to recommend practical recipes.                                                  |
| Sep 21    | Prepared the team schedule and iteration work allocation.                                                                                                                  |
| Sep 23    | Developed user stories and criteria to describe the ingredient-registration and recommendation flow.                                                                       |
| Sep 24–25 | Refined wireframes and final proposal. The [Figma canvas](https://www.figma.com/design/bxDeYMiAzC9LY7oHNj2OQV/my-little-chef?t=4IKrs5VSkKNKfJMZ-1) records the planned UI. |

### Decisions and questions carried forward

- The application targets one-person/small-household cooking with limited ingredients and tools.
- The team wanted photo-assisted entry to reduce typing, while keeping user review because detection can be wrong.
- The complete inventory model, recommendation ranking, and AI adaptation rules required later technical work.

The first and final proposal files are managed as course submission sources outside this repository. See [Iteration 1 status](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/a27bf0a/docs/iterations/iteration-1-status.md) for implementation evidence.

## Research and implementation: 2026-09-27 to 2026-10-06

Source: team discussion summary, branch commits, recipe database Wiki, and dates supplied by the Iteration 1 PM. These notes summarize progress; they do not claim an integrated release.

### Timeline

| Date      | Discussion and evidence                                                                                                                                                                                               |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Sep 27–30 | Explored recipe data and image-recognition approaches. The research branch later added candidate pipelines and a benchmark. The benchmark uses simulated ingredient mentions and is not a real-photo accuracy result. |
| Oct 4     | Discussed the recipe DB structure. SQLite was chosen for local schema/import experiments; a server DB and ORM remain open.                                                                                            |
| Oct 5     | Shared Android work in progress and recipe DB progress. The DB branch added schema, importer, and setup notes.                                                                                                        |
| Oct 6     | Shared the Android prototype, further recipe data progress, and server responsibilities. The Android screens use mock data; the server and client are not yet connected.                                              |

### Recipe data findings

- The source has recipe basics, cooking steps, and ingredients with main/secondary/seasoning categories. The ingredient quantities describe a whole recipe, not each step.
- The current local DB has 537 recipes, 2,870 steps, 701 unique ingredients, and 5,933 recipe-ingredient rows. Tool and allergen relation tables still have no rows.
- The source recipe and step image URLs were confirmed by the provider to be unused. Images for selected recipes will be sourced separately.
- One-person serving conversion, recipe selection, synonym cleanup, and tool/allergen mapping are later work.

### Open integration work

- Specify image-to-candidate-ingredients and inventory-to-recipes API contracts.
- Determine where inventory is stored and how the Android client saves confirmed changes.
- Test recognition against real photos before selecting a production model or reporting detection accuracy.

Related: [Recipe Database Wiki](https://github.com/snuhcs-course/swpp-2026-project-team-15/wiki/Recipe-Database), [Iteration 1 status](https://github.com/snuhcs-course/swpp-2026-project-team-15/blob/a27bf0a/docs/iterations/iteration-1-status.md).

## TA meeting and Iteration 2 follow-up — 2026-10-07

Source: Iteration 1 PM's summary of the TA meeting and team follow-up. Items marked **proposal** were discussed but not yet implemented or finalized.

### TA feedback

- Keep the schedule granular. Add new work as `A1`, `A2`, etc. without renumbering existing `P` tasks; list only actual participants and workers.
- Track team meetings and decisions so later PMs can reconstruct why the project changed.
- Make the difference from generic recipe apps concrete: easy ingredient registration and recommendations tailored to a person living alone.
- Check the tradeoff between registration convenience and accuracy. Try practical alternatives when recognition quality is uncertain.
- Complete enough of the single-person recommendation flow that the project purpose is visible.
- Consider proactive suggestions such as an additional ingredient that unlocks more dishes.

### Team follow-up and proposed behavior

| Topic                  | Discussion                                                                                                                                                                                  | State                                    |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| Serving size and tools | Curate recipes and quantities for one person; connect recipes to required cooking tools.                                                                                                    | Iteration 2 data/product work            |
| Refresh                | Offer another feasible recipe when a user dislikes a result, following the filtered order.                                                                                                  | Proposal; ranking details open           |
| AI substitution        | Consider limited ingredient and serving changes for similar ingredients; show when an unavailable ingredient would enable a recipe. The server would send the adapted result to the client. | Proposal; boundaries and validation open |
| Server flow 1          | Receive a photo, analyze it, return candidate ingredient names for user confirmation.                                                                                                       | Direction agreed; API pending            |
| Server flow 2          | Receive confirmed fridge contents and user constraints; return feasible recipes from the DB.                                                                                                | Direction agreed; API pending            |
| User profile           | Include allergies, cooking tools, and ingredients as recommendation inputs.                                                                                                                 | Data contract pending                    |
| Seasonings             | Consider a checklist for commonly held seasonings that fridge photos may not reveal.                                                                                                        | Option to evaluate                       |

### Next actions

1. Specify the two API contracts and mock replacement sequence with Android and server owners.
2. Choose a small pilot recipe set and record one-person serving, tool, allergen, and missing-ingredient rules.
3. Run a limited real-photo recognition study; document correction burden and fallback entry paths.
4. Write safe boundaries for AI recipe adjustment and distinguish original source content from generated changes.
5. Keep the schedule, decision log, and Wiki aligned as these choices are resolved.

Source: [Iteration1 meeting summaries](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/a27bf0a/docs/meetings).

## Scrum — 2026-10-14

### Progress

- **Hyeokjun:** Working locally on the frontend and backend. Ingredient records will store ingredient type/name only, without expiration dates. User profile persistence is in progress.
- **Soohyun:** Ran Filtering and Revision locally. Depending on the source data, Filtering sometimes returned too many or too few recipes. The team may need to clean or select source records and rerun the experiments. After adding a dish-identity constraint to the Revision prompt, revisions appeared to work without changing the identity of the dish.
- **Jaehyuk:** Working locally through an existing branch.

### Discussion and decisions

The team discussed whether users should enter basic items individually, including essentials such as knives, cooking oil, and water. The decision was to assume essential items are available and let users select commonly owned ingredients and seasonings from a checklist during onboarding. The team also proposed a client-side suggestion screen when the same missing ingredient appears in at least a certain number of recipes, with a message such as “Buy this ingredient to make this dish.” The threshold remained to be set.

## Midterm presentation — 2026-10-21

### Professor feedback and team response

- **How will the team ultimately judge whether a recipe is feasible to cook?** The current direction accepts recipes that seem reasonable from a cooking perspective, but a larger body of data may be needed to establish success and failure criteria.
- **Will success be based on human experience? How will the criteria be established?** This remained an open question for further evaluation.
- **How should onboarding photo capture work?** Student A was considering burst capture rather than taking photos one by one. The system currently checks whether an ingredient is present, not its quantity. For packaged items, the proposed approach was to focus on the label and contents; common pantry items could instead be confirmed when the app starts. Burst capture for items deep inside the fridge was discussed as a convenience with known limitations.
- The professor emphasized making the process as easy to operate as possible.

## TA meeting — 2026-10-21

### Questions and discussion

- **Is typing the easiest input method?** The response emphasized wanting to improve recognition quality.
- The group discussed that first-time setup is the hardest; later additions are usually one item at a time. Showing likely ingredients as a checklist could make initial setup easier.
- Photo recognition may be more useful when adding new ingredients later than during initial onboarding. For bulk first-time setup, text input or a checklist of common ingredients may be more suitable.
- The current design includes seasonings and allows Revision to adapt recipes through ingredient substitution or omission.
- A final note raised whether ingredient and dish images should be represented with icons; no decision was recorded.

## Iteration 3 — 2026-10-26 to 2026-11-05

### 10/26

The team discussed the main tasks for Iteration 3: fridge ingredient deletion, recipe images and ingredient icons, improvements to AI recipe Revision, multi-ingredient photo recognition, and UI/UX improvements. Revision needed shorter prompts and a more efficient recipe input format, along with internal criteria and user evaluations to measure success. To address the limitations of single-photo recognition, the team also planned to explore burst capture or selecting frames from short videos.

### 10/27–10/29

The team attempted to obtain images for approximately 500 recipes using the Pixabay API, but stock image searches returned irrelevant results for some uncommon dishes. The team discussed excluding recipes unsuitable for students living alone and experimenting with AI-generated images when suitable images were unavailable for practical dishes. One proposal was to prioritize image support for 30–40 recipes aligned with the user persona and scenarios during Iteration 3.

Drafts of shared AI collaboration guidelines and a PR template were also circulated. The team planned to check for conflicts with the existing `AGENTS.md` and `CLAUDE.md` files and consider GitHub AI review after confirming integration feasibility.

### 10/30

Implementation of ingredient deletion was reported, while the cooking-tool selection feature was retained because its removal had not been decided. The team chose to represent approximately 30 ingredient categories using monochrome line icons.

The team proposed recording whether users completed a dish to collect feedback on Revision and allowing users to remove consumed ingredients after cooking. Bulk deletion of fridge ingredients was also considered. Before HE, the team noted the need to verify Android integration with `/recipes/recommendations` and provide understandable messages for errors such as rate limits.

### 10/31

The team discussed distinguishing original recipes from recipes eligible for AI Revision and showing AI suggestions only when explicitly requested by the user. Candidate selection and how to present previously generated revisions when users revisit recipes remained open until integration testing. The proposal at this stage involved selecting a specific recipe for revision; this was not a finalized implementation decision.

Three initial app icon concepts were shared: a fridge, a fridge with a chef, and a chef. The final icon was left undecided.

### 11/1–11/2

The team shared a draft applying icons and colors to fridge ingredients using approximately 30 categories. Some icons did not exactly match individual ingredients, but the team planned to retain them initially because category and ingredient names would also be displayed, then reconsider them after HE feedback.

Remaining tasks included Android Revision API integration and loading indicators, collection of photo and video recognition data, and further Revision improvements. External recipe data and dark-mode design refinements were mentioned as possible work for the next iteration.

### 11/3–11/4

- PRs for video input and Revision API improvements were merged, and basic functionality was reported to work in the updated app.
- Recipe images were initially stored in a server directory and served through a static path. This approach could change if the team later adopted an external recipe service.
- Android UI integration of Revision responses was still pending at the time. The team discussed how to explain AI-generated ingredient substitutions and omissions to users, while leaving serving-size adjustment guidance for later.
- PRs covering ingredient icons, sorting, bulk deletion, display modes, and onboarding layout improvements were shared.

#### HE and TA feedback — 11/3

The HE session identified several issues: recognition of ingredients unrelated to the photo, insufficient visual evidence for recognized items, poor discoverability of manual entry, and the absence of an undo option for deletion. Additional feedback concerned ingredient names and preparation forms, recommendation quality, explanations and loading/cancellation states for AI suggestions, recipe search and refresh, post-cooking inventory cleanup, UI wording and layout, and error recovery.

In follow-up discussions, the team proposed a flow of selecting ingredients to use → exploring dish types or recipes → distinguishing feasible recipes from those requiring additional ingredients → updating inventory after cooking. Search, ingredient/category filters, and recipe-specific inventory deletion were also considered, but none was committed for immediate implementation.

During the TA meeting, the team was advised to establish clear metrics and a rubric for evaluating AI features and to consider multiple evaluation criteria.

### 11/5

The team discussed finalizing the Key User Stories for the upcoming UAT. A draft was shared that retained the existing user stories while considering splitting complex stories and refining their acceptance criteria (AC). The final selection is documented in [[Requirements and Specifications|Requirements-and-Specifications]].
