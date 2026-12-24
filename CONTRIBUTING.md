# How to Help

You do not need to be an expert. If a sentence confused you, it will confuse someone else too. Telling us is a real contribution.

## Report a step that failed

[Open an issue](https://github.com/abhishekdubey331/AI-Engineer-RoadMap/issues) with:
1. The week and day, for example "Week 5, Day 4".
2. Your system: Windows, Mac or Linux, and how much memory it has.
3. The exact command you ran.
4. The full error text. Remove your name, keys and passwords first.

## Fix a link or a mistake

Small fixes can go straight to a pull request. (A pull request is a change that you offer to a project on GitHub.) Say what was wrong. For a fact, add the page that proves it.

## Suggest a resource

It must be free to open, still correct, and clear for a beginner. Open it yourself first. Then tell us its type and length, one reason it is worth a student's time, and **which link it should replace**. We keep the lists short on purpose.

## Style rules

- Short sentences, about 15 words. One idea in each. Speak to "you".
- Give an everyday example first, then the formal idea, then the symbol.
- Explain a new word in one line at first use, and add it to [GLOSSARY.md](./GLOSSARY.md).
- No hype, and no promises about jobs or pay.
- Never invent a link, number, quote or result. Mark sample output "Example output. Yours will differ."
- Say what you ran and on what system. If you did not run it, say so.
- [TOOLS.md](./TOOLS.md) is the main list of model names and prices. When you change one there, search the whole repo for the old name or price, and update the week files too. `git grep "qwen3.5:2b"` shows every place. Hosted models and their prices should be named only in TOOLS.md where possible.
- In TOOLS.md and the week files, start projects with `uv init --no-package --python 3.12 <name>`.
- Do not rename the week files. Other websites link to them.

## Check the links

We use [lychee](https://github.com/lycheeverse/lychee), a free link checker. Install it (Mac: `brew install lychee`; Windows: `winget install --id lycheeverse.lychee`), then run this in the main folder:

```bash
lychee --include-fragments --accept 200,202,403,406,429 README.md PREREQUISITES.md PHASE-0.md TOOLS.md GLOSSARY.md APPENDIX.md CONTRIBUTING.md weeks
```

Some sites block scripts and answer 403, 406 or 429. Open those in a browser. A link that opens can still show the wrong page, so look at the page too.

By sending a change you agree to share it under the [MIT licence](./LICENSE).
