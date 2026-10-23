# Iteration 2 Prompt Log — Contributor Wording

The entries below preserve selected contributor-supplied inputs. They are not complete session exports. Dates are included only where supplied; paraphrases are labeled as summaries rather than quotations.

[[Team report|AI-Collaboration-Report-Iteration-2]] · [[팀 보고서|AI-Collaboration-Report-Iteration-2-ko]] · [[Individual contribution records|AI-Collaboration-Report-Iteration-2-Individual-Records]]

## Soohyun An

### Supplied prompt history (2026-10-13 to 2026-10-18)

The supplied record contains detailed Korean prompts. This stage index summarizes their topics; consult the source sample `samples/iter-2-ai-report-soohyun.md` for the contributor’s wording where included.

- **10-13 — Explore project context:** Review project docs and code, distinguish planned from implemented Filtering and Revision work, and report findings without coding or testing.
- **10-13 — Compare filtering approaches:** Propose rules and comparison methods, including candidate counts, ingredient coverage, rule differences, and cases where potentially revisable recipes might be missed; do not implement yet.
- **10-13 — Implement filtering experiments:** Build reusable pure-Python metrics/rules with SQLite experiment tooling, preserve source data, and report before running experiments.
- **10-13 — Match detail output and analysis:** Add ingredient ID match/miss details without changing rule decisions; analyze E0/E1 and E1/E2 results from existing CSVs, separating observations from hypotheses.
- **10-13 — Define AI Revision:** Explore design, then specify identity-preserving ingredient/quantity/step changes, refusal reasons, inventory compliance, structured output, and human evaluation. Allergy features and real cooking trials are excluded for this iteration.
- **10-14 — Failure policy:** Record API/format failures and stop the experiment without retry/resume; a valid refusal is a normal result.
- **10-14 to 10-17 — Implement and refine Revision experiments:** Use mocks rather than paid API calls; manage environment configuration safely; simplify result/evaluation CSVs; select and run controlled garlic-form cases; inspect results and DB schema impact.
- **10-17 — Recipe Server integration:** Connect Filtering and Revision through FastAPI with explicit prioritization and statuses, preserve existing behavior, and verify with mock tests. Additional prompts narrowed Ruff, exception handling, and review scope.
- **10-18 — Prompt analysis:** Analyze prompt structure, payload/schema, token use, and E0–E3 results without changing code or documents.

## Hyeokjun Kweon

### Supplied prompt history

ChatGPT Codex, Iteration 2. Selected actual inputs grouped by work stage; individual message dates are unavailable for some entries.

#### Pantry and profile (2026-10-14)

- “우선, 처음에 냉장고랑 요리 도구 여부만 체크하는 기능에 동일한 UI/UX로 현재 소유한 기본 재료 및 조리도구에 대해서 체크하는 기능을 포함할 건가? 기본 조리도구들은 일일이 사진 찍고 등록하는 게 어려우니까 기본적으로 체크하는 형태로 진행할 건가? 기본 조리도구와 재료 목록은 한국에서 자취하는 사람이 기본적으로 갖고 있을 법한 항목으로 구성하되, 앞서 언급한 재료에서 자주 등장하는 항목도 파악해줘.”
- “요리 사진 처리한 정보에서 기본 상시재료 및 조리도구 체크를 언제든 다시 할 수 있게 해줘.”
- “재료 추가를 할 때 사진을 찍어서 추가하거나 직접 입력해서 추가하는 기능도 포함해줘. 기존 상시재료들은 입력창 밖에 자동 완성되어 보여지면 사용이 편할 것 같은 부분도 포함해줘.”

#### Ingredient suggestions (2026-10-17)

- “레시피에서 해당 재료가 없으면 만들 수 있는 추가적인 재료가 5개 이상 존재할 경우, 재료 추가를 제안하려고 해. ‘nn개 재료가 있을 경우 k개의 재료 추가 가능’ 같은 메시지로. refrigerator 섹션에 재료에 ‘추천’ 아이콘이 있어도 좋을 것 같음.”
- “현재 애플리케이션에서는 냉장고를 기준으로, ‘재료 추가’를 제안하는 기능인데, 제안한 재료 순서가 해당 재료들을 추가함으로써 특정 레시피가 되도록 해줘.”

#### Local demo and sharing (2026-10-19)

- “로컬 서버에서, 레시피 수정 결과가 보이게 해줘.”
- “테스트 결과도 편하게 확인해줘.”

## Jaehyuk Choi

### Supplied prompt history

Claude Code (Opus 5.5), 2026-10-11 to 2026-10-14.

- 10-11: “준비된 readme.md 기반으로 내용 파악”
- 10-11: “일단 llm wiki 완성 및 정합성 검토한 다음 나에게 허락 받고 해”
- 10-11: “ㅇㅇ 데이터는 로컬용이니 mock이되, 백엔드에서 안드로이드 FE까지 데이터가 연결되도록 알아서 잘 하셈. 너 로컬 llm wiki 아직 작성 안했지.”
- 10-11: “이번 주 목적은 다른 팀원 기준으로 안드로이드 폰이랑 컴퓨터 정상적으로 연결된 상황에서 컴퓨터에서 readme.md에 따라 sh던 다른 절차던 terminal에 입력하는 것만으로도 컴퓨터에 백엔드 서버, 폰에 안드로이드 앱 띄워서 안드로이드 앱에 필요한 데이터가 백엔드 서버로부터 오도록 하는거임”
- 10-11: “아 그리고 fastapi에서 schema는 뭘로 선언하는중? sqlalchemy라면 그거 말고 fastapi답게 sqlmodel 사용해줘”
- 10-11: “나머지는 큰 문제 없어보이는데 fastapi project의 domain convention 반영해서 directory tree 구조 등 고려해서 개편 좀 해야겠다”
- 10-11: “안드로이드 앱 자체가 mock 기반으로 되어있었을텐데 코드 수정없이 백엔드 연결이 되었다고? 설명을 좀 더 해줘야겠는데”
- 10-14: “그러면 앱에서는 2048에 메타데이터 남기는 쪽으로 해놓고, 서버는 그대로 보내는걸로”
- 10-14: “github wiki용 글도 기존 convention 엄격히 준수하여 작성했는지?”

#### Codex inspection/documentation session (2026-10-20)

- “목적이 SWPP slide의 절차에 맞춰 handover DAG 재작업해줘”
- “별개로, /home/hyuk/PRJ/MyLittleChef/에서 stale markdown rewrite 기반 최신화도 작업”

#### Integration execution (2026-10-20)

- “너가 언급한데로 test 강화 및 pre-commit까지만 도입하고, docker 등 CD용은 iter3을 위하여 남겨놓음”
- “1. revision에 대해 프로젝트 내적인 단어 없이 나에게 설명. 누가 작업한 부분인지까지 2. 내가 준 자료 내에서 작업하면 될듯. pdf 중시”
- “revision 과정은 기존 gemini key로 안되나?”
- “외부 공식문서 확인은 매우 권장”
- “해당 키 무료 quota 소진까지는 나에게 문의 없이 자율 진행”

#### Documentation and DAG correction (2026-10-20)

- “handover DAG 전부 수행”

## Record limitations

The Soohyun section is a topic summary of the supplied prompt record, not a verbatim transcript. Hyeokjun’s entries are selected supplied wording. Dates for Hyeokjun’s individual messages and some Jaehyuk entries were not supplied and have not been inferred.

## Hyeokjun Kweon — additional supplied report and wording

The newly supplied `samples/iter2_AI_report_hyeokjun.md` provides a fuller work account and links to a selected prompt log. The quotations below are reproduced from `samples/iter2_prompt_log_hyeokjun.md`; they supersede earlier paraphrases in this document where wording differs.

### Ingredient autocomplete

- “재료 추가를 할 때, 사진을 찍어서 추가를 하거나, 직접 입력을 통해서 추가를 할 때, 입력할 때 있어서 기존의 식재료들이 입력창 밑에 자동 완성되어서 보여지면은 사용자들이 헷갈리지 않고 재료를 입력할 수 있을 거 같아서 이 부분도 포함해줘.”

### Ingredient suggestions

- “레시피에서 해당 재료가 있으면 만들 수 있는 추가적인 레시피가 5개 이상 존재할 경우, 레시피 해금을 위해 '식재료 추천'을 추가하려고 해(메시지는 'nn이 있을 경우 k개 레시피 추가 가능'이런 식으로). refridgerator 섹션에서 우상단에 '추천' 아이콘이 있어서, 이걸 누를 경우 보여주는 식이면 좋을 거 같음.”
- “5개는 임의로 정한 기준이라서, 너가 조절해서 개수 적절하게 맞춰도 돼.”
- “해당 어플리케이션에서의 냉장고를 기준으로, '식재료 추가'를 제안하는 기능인데, 제안의 나열 순서가, '해당 식재료를 추가함으로서 당장 만들 수 있는 요리의 수' 및 '해당 식재료가 포함된 요리의 수'가 되도록 할 거임.”

### Local demo

- “로컬 서버에서, 레시피 나열할 수 있게 해.”
- “테스트 결과 새롭게 확인해봐.”

The supplied report also documents the camera crash and manual repair, review corrections, Codex model attribution, cited commits, and the absence of measured time savings. Individual message dates remain unavailable in the source prompt log.
