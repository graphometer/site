# Data package: Mistral Medium 3.5, one longer prompt on a desktop and a laptop (16 September 2026)

If a number on the page disagrees with a file in this package, the file is right.

## What this package covers, and what it does not

It holds the one result file behind the figures the page gained in its 26 September 2026 update: a
32,509-token prompt sent on 16 September 2026 to a Q3_K_S copy of Mistral Medium 3.5 running across the
desktop and the laptop. `NUMBERS.md` maps each of those figures to its field in the file.

It does not hold the page's other measurements. The page says so in its "Data and sources" section: they
rest on dated logs and records not published as files. The placement of the model across the two machines,
the context size and the helper model were read from the run's launch record, which is not in this package
either; `NUMBERS.md` marks each figure that comes from there.

## Files

| File | What it is |
|---|---|
| `pair16-depth-draft-simple-32000.result.json` | The run's own output: 333 streamed events, ending with the usage and timings block. |
| `NUMBERS.md` | Each figure from the update, the file and the field it came from, and the redactions. |
| `README.md` | This file, added 28 November 2026. The two other files are unchanged since 26 September 2026. |

## Redactions

Two, both described in full in `NUMBERS.md`: an internal file path in each event's `model` field, replaced
with `<REDACTED_PATH>/` and the file's own name, and the completion `id`, replaced with `<REDACTED_ID>`.
The prompt and the reply are a made-up volunteer-scheduling ledger with no private content.
