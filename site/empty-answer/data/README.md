# The empty answer: data package

These are the records for the [Empty Answer study](https://graphometer.ai/empty-answer/).
We ran the tests on 9 August 2026. Some files show 10 August because the session
crossed midnight UTC. [NUMBERS.md](NUMBERS.md) shows how to check the figures.

**Corrected 19 December 2026.** We overstated what matched across repeated runs
and gave one set of field names for two different file formats. This guide now
shows where to find each reply and which results come from session notes.
The measurements and original records are unchanged.

---

## What is in each folder

| Folder | What it holds | Feeds |
|---|---|---|
| `curve-hosted-qwen38max/` | One fixed prompt, seven budgets, hosted Qwen3.8-Max through OpenRouter. 7 request bodies, 7 response bodies, a rolled-up `budget_curve.json`, the run log. | The hosted lane of the three-lane table |
| `curve-control-glm52/` | The identical prompt and budgets against GLM-5.2 (Z.ai), a different vendor's model and a different family. Same file shape. Also holds the seven failed MiniMax-M3 rows: see "The failed controls" below. | The cross-vendor control |
| `curve-local-qwen35-397b/` | The identical prompt and budgets against a local Qwen3.5-397B-A17B (UD-IQ3_XXS) served by llama.cpp on loopback. Same file shape. | The local lane |
| `instrument-run-qwen36-27b/` | Our report (`card.md`, `card.json`) and 27 records under `raw/`. These include 25 model replies, a failed server check and a record of how we made the long test document. | The test tool section |
| `toggle-matrix-ollama/` | 36 requests and replies covering two models, two prompts and nine settings, plus `results2.json` and a separate summary of repeated runs. | The "turning it off" section |
| `task-dependence/` | Two records of the editorial task, with metadata only. The second request changed both the reasoning setting and the output limit. **Redacted. See below.** | The two editorial requests |
| `reproduce.py` | The sweep, generalised, so you can measure your own route on your own prompt. | The method |

---

## Where to find each answer

| Test | Request | Reply |
|---|---|---|
| Three output limit tests (`curve-*/`) | `*.req.json` | `*.resp.json` |
| Test tool (`instrument-run-qwen36-27b/raw/`) | `request_body` | `response_json` |
| Thinking settings (`toggle-matrix-ollama/raw/`) | `request` | `response` |

In each reply, read `choices[0].message.content` for the visible text and
`choices[0].finish_reason` for the reason the model stopped. For example, open
`instrument-run-qwen36-27b/raw/C8_rep1.json`. Its visible text is in
`response_json.choices[0].message.content`. Its reported count of 37 is in
`response_json.usage.completion_tokens`.

In the three output limit tests, the hosted services returned `null` for an
empty answer. The local server returned `""`. The summaries count an answer
as visible if it contains at least one character after trimming whitespace.
[reproduce.py](reproduce.py) counts an answer as complete only when it has
visible text and `finish_reason` is `"stop"`. In the separate test tool run,
both C7 replies correctly left the text empty and requested a tool call.

For hidden text, the hosted services and Ollama used `message.reasoning`.
The local llama.cpp server used `message.reasoning_content`. The script
checks both. The hosted replies also give a token count in
`usage.completion_tokens_details.reasoning_tokens`.

The two files in `task-dependence/` contain metadata only. Read
`visible_content_chars`, `hidden_reasoning_chars`, `finish_reason` and
`usage` directly from each file.

---

## Redactions, stated plainly

**`task-dependence/` ships metadata only: the two raw bodies are withheld.**
The two records (`f7-uncapped-12000-empty.meta.json`, the empty 12,000-token
call with the original settings, and
`f7b-effort-low-complete.meta.json`, the follow-up request) give the
response ID, model, provider, finish reason, prompt and completion token
counts, reasoning token count, visible and hidden character counts, and
charged cost. What is withheld is the prompt text, the hidden reasoning
trace and the answer body, in both records, because that request was an
internal editorial commission for this project and its contents are unpublished
working material: campaign-internal editorial text, not part of the finding.
Each record carries the SHA-256 of the complete original file so the withheld
body can be matched against the record later if we publish it.

**The two records are not a single-variable pair, and the page says so.** The
capped re-send changed the reasoning control *and* the output budget (12,000 →
16,000), and the two calls report slightly different `prompt_tokens` (3,843 and
3,831), so the prompt was not re-sent byte-for-byte either. The cost difference
between them is arithmetic on a confounded pair, not a measured effect of the
reasoning cap.

**Absolute paths on our machine were rewritten** to `<VAULT>` and `<HOME>`
throughout. Nothing else in the raw bodies was touched, added or removed. No
API keys appear anywhere in this package; the harness reads keys from the
environment only and never logs request headers.

---

## The failed controls, left in on purpose

**We aimed for three cross-vendor controls and got one.** Both hosted
`budget_curve.json` files carry seven extra rows apiece that are HTTP 404
errors: `deepseek/deepseek-r1` in `curve-hosted-qwen38max/`,
`minimax/minimax-m3` in `curve-control-glm52/`, fourteen failed calls in all.
Those were the second and third cross-vendor controls we tried and could not
run: the account routing this sweep went through had a provider allowlist that
did not include any provider serving those two models, so the aggregator
refused the call before it reached a model. That is an operator mistake on our
side and says nothing about either model. **The GLM-5.2 sweep is therefore the
only control that ran**, and the page states that where it presents the
control rather than leaving it to be discovered here. The failed rows are left
in the files because deleting a failed attempt from a raw record is how a
record stops being one. Nothing on the page rests on them. The 404 body echoed
back by the aggregator names the allowlist as it stood on the day, which is an
account routing preference and not a credential.

## Provenance and grade

- Hosted lanes: one aggregator route (OpenRouter), 2026-08-09, temperature 0,
  one call per budget. Provider as reported by the route is in every body.
- **Serving provenance of the control, stated because it limits the control.**
  Every response body in `curve-control-glm52/` carries a top-level
  `"provider": "Alibaba"`, the same label every body in
  `curve-hosted-qwen38max/` carries. Both lanes went through the same
  aggregator account and the same provider allowlist (the allowlist is visible
  in the 404 bodies above). The control is a different vendor's model on a
  different model card; from these artifacts we cannot show that it was served
  by independent infrastructure, and the page says so.
- **Two results come from session notes.** With `think: false` on
  Ollama's native `/api/chat` endpoint, we recorded a drop from 667 hidden
  characters to zero and from 258 tokens to 4. In a separate comparison on
  `/v1/chat/completions`, the same text gave 702 reported completion tokens
  without a JSON schema and 34 with one. We kept no replies for either test.
  The three saved C8 replies all used a schema. Each reported 37 completion
  tokens for 123 visible and 876 hidden characters. Their text matched, but
  their IDs and timestamps differed. These examples cannot verify the
  comparison with and without a schema.
- **Repeated settings.** `toggle-matrix-ollama/reps_n5_qwen3.6_27b.json` has
  five runs per setting on the 27B model with the short prompt. For each of
  the six accepted settings, the token count, character counts, stop reason
  and answer score matched across all five runs. Timings varied. The file
  contains measurements and errors only. The server rejected `"minimal"`
  five times with HTTP 400. We did not repeat `"medium"`, `"high"` or `"max"`.
- Local lane: llama.cpp on loopback, one call per budget, thinking left on,
  the operational serving profile for that model (`--n-cpu-moe 57`, 64K context,
  the speculation gate at 0.75). The server log for that process is a project
  record, not in this package; the model file and the profile are named on the page.
- **Ollama 0.30.10.** The test tool sent 25 requests to `qwen3.6:27b` with
  seed 42 and left temperature unspecified. The 36 requests in
  `toggle-matrix-ollama/raw/` set temperature to 0 and left the seed
  unspecified.
- Every table on the page is one call per cell unless the page says otherwise.
  These are diagnostics on one day on one machine, not a benchmark.

## Reuse

`reproduce.py` is public domain: copy it, change it, no attribution needed. The
recorded bodies are published so the page's claims can be checked; quote them
freely with a link back. Model names and marks belong to their owners.

*Graphometer · measured and assembled 2026-08-09 · disclosures and provenance
notes revised 2026-08-10, no recorded body changed · English is the canonical
record.*
