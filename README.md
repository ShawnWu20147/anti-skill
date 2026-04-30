# anti-skill

> Most skills shouldn't exist. This one calls them out.

A brutal, evidence-based reviewer for Claude skills. Point it at a skill — local folder or GitHub URL — and it produces a Linus-style takedown: every cut backed by a verbatim quote from the skill's own files. No general complaints, no polite hedging. Findings or silence.

The skill ecosystem is awash in AI-generated slop dressed up in YAML frontmatter — skills that wrap two lines of Python in 200 lines of marketing copy, twelve commandments without a single *why*-line, descriptions that fire on every prompt and discriminate on none. anti-skill exists to give them the review they actually need.

## What it checks

Eight diagnostic axes:

- **Necessity** — does this skill teach the model something the model doesn't already know?
- **Redundancy** — built-in tools, standard libraries, or other skills it duplicates
- **Hygiene** — emoji density, ALL-CAPS-without-why, marketing language, keyword stuffing, length-without-substance
- **Coherence** — one job, or several mediocre skills jammed together?
- **Bundled-resource audit** — every script, reference, example: actually used, or dead weight?
- **Why-test** — pick three rules. Does the author tell you *why* they are rules?
- **Triggering quality** — does the description help the model decide *when*, or just sell the skill?
- **Performance theater** — is the skill doing work, or looking like it's doing work?

## How it grades

Two independent axes — verdict and author shame.

**Verdict** answers *"is this skill useful?"*

| Level | Meaning |
|---|---|
| 必删 / Delete | Strictly worse than nothing. Misleads the model or pure marketing. |
| 重写 / Rewrite | Intent reasonable, execution beyond fixing in place. |
| 凑合 / Tolerable | Has at least one substantive thing AND clear flaws. |
| 还行 / Decent | Pulls its weight across most use cases. |
| 难得不错 / Actually good | Captures real, non-obvious knowledge in a tight form. Rare. |

**Author shame index** answers *"should the author feel bad?"* on a 1–5 scale.

The two axes are independent. A 凑合 skill where the author was visibly sloppy (LLM-generated prose, never proofread) can earn higher shame than its verdict implies. A 重写 skill where the author was clearly thinking hard earns less.

Floor rules trigger mechanically:

- 3+ AI-slop tells in SKILL.md → shame floor **3/5**
- Bundled file referenced from SKILL.md that doesn't exist → shame floor **3/5**
- Unsubstantiated marketing claims in the body ("10x productivity", "enterprise-grade", "battle-tested") → shame floor **4/5**
- Skill describes a task Claude does fine without help → verdict floor **重写**, shame floor **3/5**

## Sample output

From a synthetic AI-slop target (`ai-pro-coder`):

> *A LinkedIn post in YAML drag, claiming to teach a coding model how to code.*
>
> **Verdict: 必删 / Delete**
>
> **5. "Supports 50+ languages including Python 2.x" — recommends a runtime that died in 2020.**
> Evidence: SKILL.md:43 — `- Python (versions 2.x and 3.x)`
> Why this is bad: Python 2 reached end-of-life on 2020-01-01. A skill shipping in 2026 listing Python 2 as a "supported language" is actively worse than nothing — it gives the model permission to write in a dead runtime.
>
> **8. "Why Choose This Skill?" — the skill is selling itself to the model.**
> Evidence: SKILL.md:104-110 — `✅ PRODUCTION-READY ... ✅ ENTERPRISE-GRADE ... ✅ 10X PRODUCTIVITY ... ✅ BATTLE-TESTED by thousands of users ...`
> Why this is bad: "Battle-tested by thousands of users" — citation needed; this file is a single SKILL.md in a folder with nothing else in it.
>
> **Author shame index: 5/5.** All four floor rules triggered. The author shipped without ever loading the file.

## Use

Place this folder in your Claude Code skills directory, then invoke it like any other skill:

```
Roast this skill: ~/skills/some-suspect-skill
```

```
Critique this: https://github.com/owner/repo/tree/main/skills/foo
```

anti-skill resolves the input (cloning the GitHub repo into a temp directory if needed), reads SKILL.md plus everything in `scripts/`, `references/`, `assets/`, runs the full diagnostic, and produces a critique in the language of the target SKILL.md. Chinese skill, Chinese critique. Don't translate the source.

## Eat your own dog food

```
Roast this skill: <this-repo>
```

If anti-skill can't survive its own diagnostic, it has no business reviewing anyone else's.

## Don't use it for

- Skills you wrote yourself, unless you're ready to read the truth.
- Skills written by people whose feelings you care about — *the artifact is the target, but they wrote it*.
- Anything where you want a polite second opinion. There are other tools for that.
