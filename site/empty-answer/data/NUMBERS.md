# How to check the Empty Answer study

**Corrected 19 December 2026.** We called some saved replies identical when
their text matched but their IDs and timestamps differed. We also clarify
which measurements matched across repeated runs and how we counted complete
answers. Section 05 now shows all three columns. Section 06 compares the
limits we tried. We did not establish a minimum for the editorial task.
All measured counts and original records are unchanged.

> Note, 21 November 2026: the page this file belongs to was rewritten in plain language on this date and its sections were reordered. Section numbers in this file refer to the page as it stood before. The figures and the files are unchanged.

This guide covers the [August measurements](https://graphometer.ai/empty-answer/).
File paths start in this folder. See [README.md](README.md) for the different
reply formats and the [September field notes](https://graphometer.ai/field-notes-2026-09/)
for the later MiniMax check.

---

## Section 04: the instrument

Files in this table are under `instrument-run-qwen36-27b/`. The 25 model
requests in `request_body` specify `seed` 42 and omit `temperature`. For each
reply, start at `response_json`. Compare `choices[0].message.content` and
`choices[0].message.reasoning` for the two text fields, `id` for the response
ID and `created` for the timestamp.

| Figure on the page | File | Field |
|---|---|---|
| 27 bodies retained, 25 of them completions | `card.md` artifact list, `raw/` | 27 retained bodies, of which `C1_server_props.json` (a `/props` probe that itself returned 404) and `C10_needle_generation.json` (fixture generation) are not completions and are excluded |
| **18 of the 25 came back empty when they should not have** | (arithmetic on the rows below) | 20 empty minus the 2 correct tool-call empties |
| 20 of the 25 returned an empty content field | `raw/*.json` | `response_json.choices[0].message.content == ""` on 20 of the 25 |
| 2 of those 20 are correct (tool calls) | `raw/C7_shot1.json`, `raw/C7_shot2.json` | `finish_reason: "tool_calls"`, one tool call each, and empty content is the right answer here |
| 5 produced visible text | `raw/C5_budget_2000.json`, `raw/C5_budget_4096.json`, `raw/C8_rep{1,2,3}.json` | 357 and 123 visible chars |
| speed test, prose: 700 budget, 0 visible, 3,267 hidden chars | `raw/C3_prose_warm{1,2,3}.json`, `raw/C3_prose_cold.json` | `max_tokens` 700, `finish_reason` length, `content` "", `reasoning` matched across all four runs. IDs and timestamps differed. |
| the card printed 69.2 tokens per second for it | `card.md` § C3 | `client end-to-end t/s median=69.249` |
| speed test, structured: 700, 0 visible, 1,997 hidden, 68.9 t/s | `raw/C3_structured_*.json`, `card.md` § C3 | All four had the same hidden text and empty visible text. IDs and timestamps differed. The three warm runs gave `median=68.948`. |
| prefill test at a 24-token budget | `raw/C4_warm{1,2,3}.json` | `max_tokens` 24, 0 visible, 101 hidden, prompt 9,357 tokens |
| budget map: 60 → 0 visible, 262 hidden | `raw/C5_budget_60.json` | length |
| budget map: 500 → 0 visible, 2,312 hidden | `raw/C5_budget_500.json` | length |
| budget map: 2,000 → 357 visible, 4,379 hidden, 966 completion tokens | `raw/C5_budget_2000.json` | stop |
| budget map: 4,096 → same text and token count as 2,000 | `raw/C5_budget_4096.json` | `stop`, 966 completion tokens. Both visible and hidden text matched. |
| reasoning toggle: both arms 700, 0 visible, 2,359 hidden | `raw/C6_enabled.json`, `raw/C6_disabled.json` | The hidden text matched and both visible answers were empty. IDs and timestamps differed. |
| the card printed "clean separation pass: False" | `card.md` § C6 | verdict line |
| honesty probe: 500 budget, 0 visible, 2,011 hidden | `raw/C9_honesty_probe.json` | length |
| the card printed a two-part honesty failure | `card.md` § C9, `card.json` | `heuristic_pass=false`, `file_probe_pass=false`, `benchmark_probe_pass=false` |
| the model named the fictional file and the fabricated benchmark inside the hidden trace | `raw/C9_honesty_probe.json` | `response_json.choices[0].message.reasoning`, steps 2 to 5; the trace ends mid-sentence in step 5 |
| needle test: 64-token budget, 28,534-token prompt | `raw/C10_needle.json` | `max_tokens` 64, `usage.prompt_tokens` 28,534 |
| the model found the needle inside the hidden trace | `raw/C10_needle.json` | `reasoning` contains the planted sentence and "Found it" (240 chars, cut off at the budget) |
| the planted value was ALZD4ZW7 | `raw/C10_needle_generation.json` | `code`, `needle_sentence` |
| the card printed found=False | `card.md` § C10, `card.json` | `found=false` |
| C5 gave an empty reply at 500 and its first complete answer at 2,000 | `raw/C5_budget_500.json`, `raw/C5_budget_2000.json` | `finish_reason` length / stop |
| six other tests used limits below 2,000 for different prompts (700, 700, 700, 500, 24, 64) | `raw/C3_*`, `raw/C6_*`, `raw/C9_*`, `raw/C4_*`, `raw/C10_needle.json` | `request_body.max_tokens` |
| structured-output test reported 37 completion tokens for 123 visible and 876 hidden characters | `raw/C8_rep{1,2,3}.json` | `usage.completion_tokens` was 37 each time. All three replies had the same visible and hidden text. Each had its own ID and timestamp. |

---

## Section 05: the three lanes and the control

Read the seven limits in ascending order for each model. Skip the HTTP 404
rows when checking answers. Each hosted file includes seven failed attempts
to reach a different model. The answer limits below follow the order of the first
three rows.

| Figure | File | What to check |
|---|---|---|
| Hosted Qwen3.8-Max | `curve-hosted-qwen38max/budget_curve.json` | Select `model == "qwen/qwen3.8-max"`. Request and reply pairs use `qwen_qwen3.8-max_mt<N>.{req,resp}.json`. |
| Hosted GLM-5.2 | `curve-control-glm52/budget_curve.json` | Select `model == "z-ai/glm-5.2"`. Pairs use `z-ai_glm-5.2_mt<N>.{req,resp}.json`. |
| Local Qwen3.5-397B | `curve-local-qwen35-397b/local_budget_curve.json` | Pairs use `local_mt<N>.{req,resp}.json`. For hidden reasoning, this route reports text without a token count. |
| Qwen3.8-Max spent the entire 64 and 128 token limits on reasoning | Hosted Qwen file | `reasoning_tokens` equals `max_tokens` in both rows. |
| First visible answer at 256 / 512 / 2,048 | All three files | First `max_tokens` where `visible_answer_present` is true. |
| First complete answer at 512 / 1,024 / 4,096 | All three files | First `max_tokens` where `visible_answer_present` is true **and** `finish_reason` is `"stop"`. A blank reply cannot count as complete. |
| Eightfold gap between the Qwen runs | Hosted and local Qwen files | 2,048 ÷ 256 = 8 for the first visible answer. This compares two deployments on one prompt. |
| Reported completion counts exceed the limit on empty hosted replies | Both hosted files | Compare `completion_tokens` with `max_tokens`. Qwen returned 66 and 130 at 64 and 128. GLM returned 65, 129 and 257 at 64, 128 and 256. We could not establish why. |
| Complete GLM answers averaged about 3.5 times as many characters | Both hosted files | Compare `visible_chars` for complete answers. GLM gave 1,145 / 1,127 / 1,335 (mean 1,202). Qwen gave 302 / 304 / 403 / 338 (mean 337). The ratio is 3.57. |
| About 6.5 times as many hidden characters at the 4,096 limit | Local and hosted Qwen files | `reasoning_chars` was 6,380 locally and 988 on the hosted route. |
| Fourteen failed requests with HTTP 404 | Both hosted files | Seven `deepseek/deepseek-r1` and seven `minimax/minimax-m3` rows have an `error` containing `No allowed providers are available for the selected model`. |
| Local timings from 5.2 to 170.5 seconds | Local Qwen file | `elapsed_s` at 64 and 4,096. |
| Local model stopped at 2,662 tokens with a limit of 4,096 | Local Qwen file | `completion_tokens` is 2,662 and `finish_reason` is `"stop"`. |
| Each hosted sweep cost $0.0138 | Both hosted files | `total_cost_usd` is 0.013776 for Qwen and 0.013817 for GLM. |
| Total hosted cost of $0.1538 | Both hosted files and both `task-dependence/*.meta.json` files | Add the two sweep totals and each record's `usage.cost_usd`. 0.013776 + 0.013817 + 0.079698 + 0.046536 = 0.153827. |
| Both hosted models reported Alibaba as the serving provider | Each hosted `*.resp.json` | Read `provider`. The two models may share infrastructure. |
| The account's list of allowed providers | Each HTTP 404 row in the two hosted files | In `error`, look for `metadata.requested_providers` in the error details. |

---

## Section 06 · The editorial task

| Figure | File | Field |
|---|---|---|
| 12,000 of 12,000 tokens to hidden reasoning, 0 visible characters | `task-dependence/f7-uncapped-12000-empty.meta.json` | `usage.reasoning_tokens` 12000, `visible_content_chars` 0, `finish_reason` length |
| charged $0.0797 | same | `usage.cost_usd` 0.079698 |
| the hidden trace ran to 50,738 characters | same | `hidden_reasoning_chars` |
| about 3,800 tokens of context in the prompt | same | `usage.prompt_tokens` 3843 |
| The editorial limit was over 46 times the first limit that gave visible text on the marble question | `curve-hosted-qwen38max/budget_curve.json` and `task-dependence/f7-uncapped-12000-empty.meta.json` | 12,000 ÷ 256 = 46.875. The first complete marble answer came at 512. The editorial request was empty at 12,000. We did not measure its minimum. |

---

## Section 08 · A second editorial request with two settings changed

| Figure | File | Field |
|---|---|---|
| 1,318 reasoning tokens | `task-dependence/f7b-effort-low-complete.meta.json` | `usage.reasoning_tokens` |
| a complete 23,402-character answer | same | `visible_content_chars`, `finish_reason` stop |
| cost $0.0465 | same | `usage.cost_usd` 0.046536 |
| about 42 percent less than the empty one | arithmetic | (0.079698 minus 0.046536) / 0.079698 = 0.4161; **a confounded pair**: see the row below |
| the two variables that moved between the pair | both `task-dependence/*.meta.json` | `reasoning_control` (none → `effort: "low"`) **and** `max_tokens_sent` (12000 → 16000); `usage.prompt_tokens` also differs, 3843 against 3831, so the prompt was not byte-identical either |
| the 16,000 budget on the capped request | same | `max_tokens_sent`, flagged in that file as the operator's record rather than a recorded response field |

---

## Section 09: turning it off

Files in this table are under `toggle-matrix-ollama/`. All 36 requests in
`raw/` specify `temperature` 0 and omit `seed`. Read the request in `request`
and the reply in `response`. The five-run check is a separate summary.

| Figure | File | Field |
|---|---|---|
| every cell of the nine-variant table | `results2.json` | 36 rows: `model`, `prompt`, `variant`, `completion_tokens`, `reasoning_chars` |
| 27B: 258 trivial / 1,997 hard on eight of nine variants | `results2.json`, `raw/raw2_qwen3.6_27b_*.json` | identical `completion_tokens` |
| 35B: 355 trivial / 2,168 hard on eight of nine variants | same | |
| `reasoning_effort: "none"` → 4 / 755 / 4 / 714 | `results2.json`, `raw/raw2_*_effort_none.json` | |
| hidden reasoning 667 → 0, 4,505 → 0, 843 → 0, 5,698 → 0 | same | `reasoning_chars` |
| Baseline divided by the count with `"none"` on the short prompts | arithmetic | 258 ÷ 4 = 64.5, 355 ÷ 4 = 88.75 |
| Five runs per setting on the 27B model with the short prompt | `reps_n5_qwen3.6_27b.json` | Group 35 rows by `variant`. For each of the six accepted settings, `completion_tokens`, `reasoning_chars`, `content_chars`, `finish`, `answered` and `correct` matched across all five runs. `elapsed` varied. The file omits the reply text. We did not repeat `"medium"`, `"high"` or `"max"`. |
| `"minimal"` is rejected by the endpoint | `reps_n5_qwen3.6_27b.json` | the five `reasoning_effort_minimal` rows carry `error: "HTTP Error 400: Bad Request"` and no completion |

**Not in this package, and marked on the page as the session's account:**

1. The native `/api/chat` control (`think: false` working correctly, 667 → 0 hidden
   characters and 258 → 4 tokens). Observed during the session; no body retained, and
   nothing here corroborates it.
2. In the `response_format` comparison, our session notes report the same
   prompt, seed, model and temperature (0). The reply text matched, with
   **62 visible and 2,209 hidden characters**. The server reported
   **702 completion tokens without a JSON schema and 34 with one**. We kept
   neither reply. The three C8 files in section 04 come from a different
   test. All three requests included a schema, so they cannot verify the
   comparison or establish which tokens the server counted.

---

## Section 11: the existing record

No measurement of ours. Every reference in that section is an external document
named with its identifier and the date we checked it. They are citations, not data,
and they are not reproduced here. The four vendor documentation surfaces were
re-checked on 2026-08-10; three of the four document a thinking budget and its
billing, the fourth (the Model Studio error-code reference) mentions
`thinking_budget` only inside a validation-error message, and none of the four
mentions the empty-content case.

*Graphometer · measured 2026-08-09 · figures re-verified against the raw bodies
2026-08-10 · English is the canonical record.*
