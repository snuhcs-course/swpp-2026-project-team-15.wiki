# Research Records

Research records explain hypotheses, alternatives and evidence used to make design decisions. They are distinct from the product test commitments and results in [[Testing Documentation|Testing-Documentation]]. See [[Design Documentation|Design-Documentation]] for the currently adopted architecture and data model.

## Available records

| Record | Scope | Interpretation |
| --- | --- | --- |
| [[Pipeline-Candidate-Comparative-Evaluation]] | Iteration1 candidate comparison | Simulated-input diagnostics; not current real-photo product accuracy |
| [[Vision-to-Recipe-Research-Design]] | Iteration1 research proposal | Historical alternatives and proposed workflow; not a deployment claim |
| [[Recipe-Database]] | Iteration1 DB prototype and source preparation | Historical701-ingredient catalog; current integrated560-item catalog is described in Design Documentation |
| Frame selection and name mapping studies (repository `research/experiments/capture/`, `research/experiments/name_mapping/`) | Iteration3 studies behind video mode | Screening-level: about two independent fridges; summary in [[Testing Documentation|Testing-Documentation]] section 3 |

These three original records are preserved. Their dates, dataset assumptions and implementation state must be interpreted at their historical checkpoint.

## Research versus product testing

An exploratory comparison can use changing hypotheses and baselines to decide what to build. A product evaluation records a predeclared plan, ownership, frozen cases where required, metrics/thresholds, reproducible execution, actual results and failures. AI experiments can support either role; the evaluation purpose and commitments determine where their conclusions belong.

When a research result supports a product claim, Testing Documentation includes a one-line outcome against the declared criterion and links to the detailed record. It does not duplicate the full analysis or present exploratory measurements as an already-completed formal course evaluation.

## New records

For future comparisons, record the question, alternatives, data/model/settings, method, observations, limitations and decision impact. Adopted behavior belongs in current design/API documentation with regression tests; raw personal data and private session exports are not public Wiki content.
