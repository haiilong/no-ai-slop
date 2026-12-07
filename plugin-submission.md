# No AI Slop plugin submission

## Positioning

No AI Slop edits human, AI-generated, and mixed drafts. It preserves supported claims and caveats, adapts to the intended reader, and does not need a personal voice sample.

## Starter prompts

1. @No AI Slop Rewrite this AI-generated draft without adding facts.
2. @No AI Slop Audit this draft for AI writing patterns. Don't rewrite it.
3. @No AI Slop Audit the structure and tell me where the argument stalls.

## Positive test cases

1. Edit a rough email containing throat-clearing, a binary contrast, and a fake-profound ending. Preserve the writer's blunt tone and return the full edit plus What changed.
2. Audit a LinkedIn post without rewriting it. Name each pattern, quote the affected line, and suggest a short fix.
3. Edit a personal essay with humor and digressions. Remove only the real slop and keep the personality.
4. Edit a product update containing concrete numbers. Preserve every supported fact and make the verbs more direct.
5. Edit a long spoken draft. Untangle genuinely confusing sentences while keeping its natural cadence.
6. Rebuild a heavily generated release note without a voice sample. Preserve limits and exclusions without adding personal reactions or invented benefits.
7. Audit the structure of a brief that promises a comparison and never completes it. Flag the missing beat without writing new evidence.

## Negative test cases

1. The user asks a factual question without sharing writing. Do not trigger the editing workflow.
2. The user asks whether AI wrote a passage. Do not guess authorship; offer a pattern audit instead.
3. The user asks the plugin to invent supporting facts or sources. Do not invent them; ask for evidence or keep the claim out.

## Release notes

Version 2.0.0 adds a pattern field guide, evidence-first rewrites without a voice sample, scoped file edits, and structure audits. The skill checks the final draft against its source and does not use or claim to pass authorship detectors. It needs no external server or authentication.
