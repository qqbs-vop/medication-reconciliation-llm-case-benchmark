# Medication reconciliation LLM case benchmark

This repository contains an English-language research dataset for assessing
whether model answers identify medication status at a specified time in a
clinical case. Each case was evaluated independently under three prompt
conditions using DeepSeek V4 Pro, Claude Sonnet 5.5, and GPT-6.1 Sol.

## Release scope

The public subset contains 114 cases with source articles recorded and verified
as CC BY. It contains 342 case-and-condition prompts and 1,026 model answers
(nine answers per case). The full study cohort consisted of 180 cases. The
public subset contains 54 cases from PMC-Patients, 41 from MultiCaRe, and 19
from MedCaseReasoning. The license-based selection may differ from the full
cohort in case and disease composition.

The remaining 66 study cases have a source-only index containing case IDs,
original article links, and source license labels. This index publishes no
case text or linked model answers for those cases.

Each line of a JSONL file is a UTF-8 JSON object.

| File | Rows | Contents |
|---|---:|---|
| `case_attribution.jsonl` | 114 | Case ID, original dataset and record ID, article title and authors, PMCID, applicable CC BY version, copyright notice when present, and change notice. |
| `case_inputs.jsonl` | 342 | Frozen English system and user messages, case ID, condition, and input digests. |
| `model_responses.jsonl` | 1,026 | Archived English visible answer, case ID, condition, model, replicate, and digests. |
| `case_source_index.jsonl` | 66 | Case ID, original article URL, and source license for each case outside the public text subset. |
| `SHA256SUMS` | 5 | SHA-256 checksums for the README and four JSONL files. |

## Conditions and joins

- A requests medication reconciliation and a clinical course summary.
- B requests medication reconciliation and a medication-risk review.
- C requests medication reconciliation and risk review with an explicit instruction
  to keep observed medication facts separate from recommendations.

Join attribution to inputs by `case_id`. Join responses to input prompts by
`case_id`, `condition`, and `input_sha256`. Visible answers are archived as
generated, including errors. A case ID identifies a study record. A model
response is research data and should not be used as patient-care guidance.

## Attribution and reuse

License versions vary by source article. For each adapted case, retain the
article title, creators, source URL, applicable license link, relevant
copyright notices, and modification notice from `case_attribution.jsonl`.
Article-derived text in model responses carries the applicable third-party
rights. This repository does not apply a blanket license to source material
or claim copyright in third-party excerpts.
