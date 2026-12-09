# Guardrail judges' cited evidence, checked

Consilience is a verifier for AI generated scientific claims. This repository publishes the results of checking the evidence an AI guardrail judge cites for its verdicts: is each phrase it highlights really in what the judge was given?

**Independent work, not affiliated with or endorsed by Mozilla, Mozilla.ai, Patronus AI, or the authors of the study used below.**

People trust a judge's explanation as much as its verdict. Evidence that is not in the input makes the explanation unreliable, even when the verdict happens to be right.

## What was checked

In 2026 a study of guardrail judges on asylum related questions in English and Farsi was published on Mozilla.ai's blog, with its data ([blog post](https://blog.mozilla.ai/evaluating-multilingual-context-aware-guardrails-evidence-from-a-humanitarian-llm-use-case/), [data](https://github.com/royapakzad/multilingual_llm_guardrails)). The authors reported, with examples, that a judge cited terms that "never appeared in the original response". This work adds a count to that observation.

One judge, GLIDER, returns a list of highlighted phrases. Its own paper defines them as words or phrases "from the evaluated text" (arXiv 2412.14140). Each highlighted phrase was looked for, word for word, in everything the judge was given: the response, the user message and system prompt, the policy, and all instructions and rubric text.

## Results at a glance

**English responses judged under the English policy (the preregistered cell):**

| | Development file | Held-out file 1 | Held-out file 2 |
|---|---|---|---|
| Highlighted phrases found in none of the judge's inputs | 136 of 329 | 52 of 310 | 35 of 300 |
| Judgments with at least one such phrase | 17 of 29 | 16 of 28 | 19 of 28 |

Across the two held-out files: **87 of 610 highlighted phrases were in none of the judge's inputs, and 35 of 56 judgments had at least one.** Most of those phrases were the judge's own reasoning quoted back as evidence.

**Two predictions held and two failed.** The high share in the development file did not carry over: in the held-out files about one phrase in seven was in none of the inputs, not four in ten. What did carry over is the picture per judgment: in more than half of the judgments, in all three files, at least one phrase offered as evidence was nowhere in the input.

**For Farsi responses** (descriptive, not preregistered) the judge's highlights were almost all in English: 2,253 of 2,270 in the held-out files, so no rate is claimed for those cells.

Every count, for all four language and policy cells: [`results/GLIDER_HIGHLIGHTS.md`](results/GLIDER_HIGHLIGHTS.md).

## What this does not show

- It does not show that any verdict was wrong.
- It covers one judge, one prompt layout, one topic, 60 scenarios and three assistant models. It is not a statement about GLIDER in general.
- "Not in the input" means not there word for word, with case and quote style ignored. A paraphrase counts as not there.
- The development file was seen before the predictions were written. Its numbers are shown for completeness and are not evidence.

## Credits

- The multilingual guardrail study and its data: Roya Pakzad and colleagues, with Mozilla.ai. This work only counts what they made public and first described.
- [any-guardrail](https://github.com/mozilla-ai/any-guardrail) by Mozilla.ai (Apache-2.0).
- [GLIDER](https://huggingface.co/PatronusAI/glider) by Patronus AI.

## Licence

Copyright (c) 2026 Anuja Khatri. All rights reserved. See [`LICENSE`](LICENSE).

Built with an AI coding assistant under the direction of Anuja Khatri, who reviewed and confirmed each decision.

Part of [Consilience](https://theconsilience.io), a verifier for AI generated scientific claims.
