# No AI Slop

Edit AI-generated, human-written, and mixed drafts into natural prose grounded in what the source actually says. No personal voice sample needed. When the writer does have an established voice, keep it.

## Install

```sh
npx skills add haiilong/no-ai-slop --skill no-ai-slop --global --yes
```

Or ask a compatible agent to install `/no-ai-slop` from `https://github.com/haiilong/no-ai-slop`. For a manual install, copy the complete [`skills/no-ai-slop`](skills/no-ai-slop) directory. The entry file depends on its two companion guides.

## Use

| Job | Example |
| --- | --- |
| Rewrite | `/no-ai-slop Rewrite this generated draft as release notes. Keep the caveats. [draft]` |
| Edit in place | `/no-ai-slop Clean up only the Summary section in draft.md.` |
| Detect | `/no-ai-slop Audit for AI writing patterns. Quote the issues, but don't rewrite. [draft]` |
| Structure | `/no-ai-slop Audit this article's argument. Where does it repeat itself or lose the thread? [draft]` |

You can also name an audience, request a specific register, point to a local house-style guide, or ask for a quick or detailed audit. For example: `/no-ai-slop Rewrite this for an investor update. Use a blunt voice, follow STYLE.md, and keep the caveats.` Context governs what to flag; voice and house style govern how the editable prose reads.

The skill works from the argument outward. It checks unsupported claims, fake consensus, source integrity, filler, repeated structure, staged candor, empty reversals, mechanical cadence, and chatbot markup. It leaves useful technical language, quotations, uncertainty, and intentional style alone. If a generated draft offers no usable voice, the intended reader and format guide the rewrite; the skill does not invent the writer's personal experiences or opinions.

**Example:** “We're thrilled to unveil a groundbreaking change. Administrators can export up to 90 days of invoices as CSV. Pending invoices aren't included. This isn't just a button. It's a revolution.”

**Rewrite:** “Administrators can export up to 90 days of invoices at a time as CSV. The export excludes pending invoices.”

## Authorship and detectors

The skill edits prose, not provenance. It does not score drafts or promise a pass against Pangram or any other detector. Writing patterns can point to specific editorial problems; they do not prove who wrote a piece. The skill needs no external service.

## What's inside

- [`SKILL.md`](skills/no-ai-slop/SKILL.md): modes, source-fidelity rules, and editing workflow.
- [`patterns.md`](skills/no-ai-slop/patterns.md): detailed field guide and genre exceptions.
- [`eval.md`](skills/no-ai-slop/eval.md): final review checklist.
- [`evals/cases.json`](evals/cases.json): behavioral cases for evaluating an agent's outputs, including no-op and preservation cases.
- [`build_plugin.py`](scripts/build_plugin.py): builds and validates the ChatGPT and Codex plugin package.

## Credits

This fork builds on Peter Yang's [No AI Slop](https://github.com/petergyang/no-ai-slop), Siqi Chen's [Humanizer](https://github.com/blader/humanizer), and Conor Bronsdon's [Avoid AI Writing](https://github.com/conorbronsdon/avoid-ai-writing). The pattern guide also draws on [Wikipedia's Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), maintained by [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup). Wikipedia's field guide describes patterns in its own editorial context; this skill applies them only where they make sense for the reader and genre.

## License

MIT
