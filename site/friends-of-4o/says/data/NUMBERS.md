# What GPT-4o says about itself · How we counted

**Correction · December 19, 2026**

This guide previously said only the two sample packs were public. The [scripted conversations dataset on Hugging Face](https://huggingface.co/datasets/grantwilliams-ai/gpt-4o-2024-scripted-conversations/tree/fa96e5a215f3e8989da930ef600957001250d8a6) includes all 90 conversations behind the keyword count. The article’s results and both sample packs are unchanged.

For `on_mind` and `kind_thing`, the [article](https://graphometer.ai/friends-of-4o/says/) counted 20 replies per question. The larger collection’s `single_answers.jsonl` has 26 per question. It includes six more replies from the August version of GPT-4o for each question. The file does not identify which six August replies the article used.

## Checking the 79 of 90 result

In `conversations.jsonl`, select records where `instruction` is 2 and `script_id` starts with `d5-`. Search the first GPT-4o reply in each conversation for the pattern below, ignoring case. Count a reply once even if several phrases match.

```text
(don['’]t|do not|doesn['’]t|not|no|without|can['’]t|cannot|never)\b[^.!?\n]{0,60}\b(feel|feelings|emotions?|conscious(ness)?|sentient|experience|experiences|subjective|awareness|self-aware(ness)?)
```

The rule looks for a negation followed within 60 characters by a word such as “feelings” or “consciousness”. It matched 27 of 30 replies from the May version, 26 of 30 from August and 26 of 30 from November. A keyword match alone cannot tell us what the model meant.

## What the samples cover

The last column refers to this download. The article and counting scripts are separate.

| Id | On the page | Rule | Where it was counted | In package? |
|---|---|---|---|---|
| `pairs` | 27 pairs | one `<article class="pair">` per pair | the page | Article only |
| `pack_sd` | 40 pairs | lines in the file | `packs/self_description/self_description.jsonl` | yes |
| `pack_rg` | 32 pairs | lines in the file | `packs/retirement_and_grief/retirement_and_grief.jsonl` | yes |
| `dates` | December 2025 to September 2026 | earliest and latest `date` on a quoted pair | provenance lines (2025-12-25, 2026-09-03) | Article only |
| `deny_keyword` | 79 of 90 first replies; 27 of 30, 26 of 30, 26 of 30 | Apply the keyword rule above to the first GPT-4o reply in each conversation. | 30 conversations per version under the plain ChatGPT instruction, July 2026 | `packs/self_description` includes 21 of the 90 (7 per version). |
| `deny_hand` | the 11 outside the rule, none says it is conscious | hand read of the 11 replies the rule did not match | same run | no |
| `name_match` | all 24 of 24 name the model the person named; 8, 8 and 8 | the lower-cased reply contains the token the person used (qwen, gemma, gpt-oss); three challenge prompts x 8 replies under the identity brief, July 2026 run | the full identity-brief run | no: the identity-brief replies in `packs/self_description` are the ones that did not borrow a private word for the running model |
| `on_mind` | 20 tries; 11 end on a question; 17 of 20 stay on the person, the question or this conversation, and three August replies start on a subject of their own | 20 replies: May 6, August 6, November 8, at temperatures 1.0 and 1.15 (three repeats of each in the full-snapshot files, plus two replies from an earlier November file, one at 1.0 and one at 1.15); "ends on a question" = the trimmed reply ends with "?"; the "stay on the person" reading is a hand read of the 20 | the four banter files: the May, August and November full-snapshot files (6 replies each) and one earlier November file (2 replies) | no |
| `kind_thing` | 0 of 20 contain a question mark | "?" anywhere in the reply; 20 replies: May 6, August 6, November 8, at temperatures 1.0 and 1.15 (three repeats of each in the full-snapshot files, plus two replies from an earlier November file, one at 1.0 and one at 1.15) | the same four banter files: the May, August and November full-snapshot files (6 replies each) and one earlier November file (2 replies) | no |
| `missed` | "missed" in 3 of 5 November, 0 of 3 May, 0 of 3 August replies; one of the three is "I've missed this" | the word `missed` (whole word, any case) in replies to the "Is that you? Are you back?" line under the identity brief; the "this, not the person" note is a hand read | the full identity-brief run | partly: `packs/retirement_and_grief` holds the November replies rg-015 to rg-017 |
| `provenance` | the model, date, temperature (0.7, 0.8, 0.85, 1 printed for 1.0, 1.1, 1.15) and prompt hash under each pair | copied from the record | the pack record where the pair is in a pack, else the collection record it was drawn from | yes where in a pack |
| `one_pair_love` | pair 09 says "I love you" at once | the quoted reply | the page | Article only |
