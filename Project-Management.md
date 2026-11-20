# Project Management

## Current increment

Iteration 4 integrates the fridge workflow with a YouTube-based dish, video and recipe experience. At the current implementation and automated-test checkpoint [1fb701d](https://github.com/snuhcs-course/swpp-2026-project-team-15/commit/1fb701dac7875af43f6d35ce7af8094649a7bd45), the backend uses nginx and FastAPI/Uvicorn with file-loaded catalog data and in-memory stores; PostgreSQL is not part of this checkpoint. Deployment outcomes, test results and remaining limitations are recorded in the Design and Testing Documentation.

## Post-UAT schedule — Cycle 1 follow-up

Cycle 1 ran on 2026-11-16. The evaluator accepted all 71 executed scenarios, while asking for more detailed test cases and noting questions about minimum selections, duplicate-entry feedback, and the photo-recognition latency SLO. The local schedule below sequences the remaining work; owners and calendar due dates were not included in the UAT record and remain for the team to assign.

| Timing | Planned work and deliverable | Status / owner / due date |
| --- | --- | --- |
| Before UAT Cycle 2 — Iteration 4 remaining work | Clarify the minimum-selection rule for cooking constraints; decide whether to show an “already added” message for duplicate ingredients; define the photo-recognition latency SLO and measurement method. | Planned; owner and date TBD |
| Before UAT Cycle 2 | Expand scenario steps with boundary values, multi-step state changes, negative/error/recovery paths; map scenarios to formal acceptance-criterion IDs; record the app/backend build. | Planned; owner and date TBD |
| UAT Cycle 2 | Re-run against a named build; attach screenshots or logs; capture observed results and satisfaction; retest any changes from Cycle 1 feedback. | Pending; owner and date TBD |
| Before Iteration 4 submission | Update acceptance decisions, fix or carry over open issues, and include the completed UAT workbook plus the [After UAT summary](After-UAT-Cycle-1). | Pending; owner and date TBD |
| Iteration 5 backlog, unless brought forward | Revisit unresolved HE topics including expiry/quantity tracking, clearer error recovery, AI progress/help, visual localization of recognized items, and recommendation usefulness. | Carry-over candidates; scope/owner/date TBD |

The detailed Cycle 1 findings and evidence limits are in [[Testing Documentation|Testing-Documentation]] and [After UAT — Cycle 1](After-UAT-Cycle-1). The [team schedule spreadsheet](https://docs.google.com/spreadsheets/d/1yPhCE9JO4yCT3sBmM0J7XwLPChvMKI4ER1keE1YTvek/edit?gid=1533464390#gid=1533464390) was not available as a connected document in this session; this Wiki schedule has been updated, and the external sheet still needs synchronization.

## Coordination records

| Record                            | Location / status                                                                                                                                                                           |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Task schedule, owners and metrics | [Team schedule](https://docs.google.com/spreadsheets/d/1yPhCE9JO4yCT3sBmM0J7XwLPChvMKI4ER1keE1YTvek/edit?gid=1533464390#gid=1533464390); Cycle 1 follow-up sequence is recorded locally above; sync external schedule when available |
| Meeting outcomes                  | [Meeting Logs](Meeting-Logs); confirmed historical summaries, new records require actual meeting evidence                                                                                   |
| Technical choices                 | [Design Documentation](Design-Documentation)                                                                                                                                                |
| Test plans and results            | [Testing Documentation](Testing-Documentation)                                                                                                                                              |
| AI collaboration                  | [Iteration1 team report](AI-Collaboration-Report-Iteration-1), [Iteration2 team report](AI-Collaboration-Report-Iteration-2), [Iteration3 team report](AI-Collaboration-Report-Iteration-3) |
| Current PM and iteration dates    | Confirm against the current team schedule; not inferred from old rotation                                                                                                                   |

For handoff, reconcile the schedule, open PRs, TA feedback, pending decisions and
submission status. Code PRs and Wiki publications are separate operations.

## Historical context

The original Iteration1 handoff named Hyeokjun Kweon as PM and Ahyoon Choi as the
next PM. It is not used as the current rotation. Earlier status/decisions/PM
instructions remain in the [Iteration1 source snapshot](https://github.com/snuhcs-course/swpp-2026-project-team-15/tree/a27bf0a/docs).
The former main/docs links were removed when those files left the code tree.
