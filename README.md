# STE + EARS Writing

A Claude skill that rewrites or reviews text that someone, or something, must follow exactly: SOPs, runbooks, call scripts, system prompts, CLAUDE.md files, and feature specs.

It uses two proven standards and picks the right one for each part of the document:

- **Simplified Technical English (based on ASD-STE100)** for procedures, agent instructions and descriptions. Short sentences, one action per step, conditions before commands, warnings before steps.
- **EARS (Easy Approach to Requirements Syntax)** for requirements. Five sentence patterns (always, When, While, If...then, Where), one "shall" per requirement, testable responses.

By Ryan Grissinger, [Polaris Pixels](https://polarispixels.com).

## Why this one

There are good STE skills already. Most of them make an AI write in STE. This skill does three things they don't:

1. **It routes the text.** One document often mixes steps, agent rules and requirements. The skill labels each part and applies STE, STE with triggers, or EARS to the right section. It refuses to flatten marketing copy or your personal voice unless you confirm.
2. **It finds the gaps first.** Most misreads come from missing facts, not bad grammar. The skill flags words like "quickly", "properly", "as needed" and "clean up", and replaces them with a number, a name, or a placeholder such as `[TIME LIMIT?]`. It never invents a threshold. It asks before it finishes a rewrite that deletes, sends, charges, or touches anything electrical or chemical.
3. **It writes for agents, not just people.** Extra rules turn behavior into triggers ("When the user asks for X, do Y"), state scope as prohibitions, name the approval point, and put the most important prohibition first. That makes it a good fit for system prompts, skills, AGENTS.md and CLAUDE.md files.

It also has a review mode: ask it to check or grade text and you get a table of problems, ordered by risk (destructive or safety issues first).

## Install

### Claude Code (plugin)

```
/plugin marketplace add polarispixels/ste-ears-writing
/plugin install ste-ears-writing@polarispixels
```

### Claude Code (manual)

Copy the skill folder into your personal skills directory:

```bash
git clone https://github.com/polarispixels/ste-ears-writing.git
mkdir -p ~/.claude/skills
cp -r ste-ears-writing/skills/ste-ears-writing ~/.claude/skills/
```

Use `.claude/skills/` inside a repository instead to share it with your team.

### Claude.ai and the Claude desktop app

1. Download `ste-ears-writing.zip` from the [latest release](https://github.com/polarispixels/ste-ears-writing/releases/latest).
2. Go to **Settings > Plugins**.
3. Choose **Add > Upload plugin** and select the zip.

Skills require a paid Claude plan with code execution turned on.

## Use

Ask in plain words. The skill loads on its own when the request fits.

- "Rewrite this SOP so a new hire can't get it wrong."
- "Review my system prompt with STE and EARS. Give me the table."
- "Turn these feature notes into EARS requirements."
- "Clean up this CLAUDE.md so the agent reads it literally and still does the right thing."

You get the rewritten text, a list of open questions for every placeholder, and a short note on the main changes.

## Examples

See [examples/](examples/) for full before and after rewrites:

- [An office SOP](examples/sop-new-client-onboarding.md)
- [An AI receptionist system prompt](examples/agent-system-prompt.md)
- [A feature spec turned into EARS requirements](examples/ears-feature-spec.md)

## What it is not

- It is not the official ASD-STE100 standard and does not include the official controlled dictionary (about 900 approved words). If you have the dictionary, tell Claude to follow its approved words. You can request the standard free from ASD at [asd-ste100.org](https://www.asd-ste100.org).
- It is not for marketing, persuasive writing, fiction, or emails in your own voice. These standards remove voice on purpose.

## References

### Simplified Technical English

- [ASD-STE100 official site](https://www.asd-ste100.org), run by ASD's Simplified Technical English Maintenance Group (STEMG).
- [STE downloads](https://www.asd-ste100.org/STE_downloads.html). The current specification, Issue 9 (January 2025), is free on request.
- [tekom](https://www.tekom.de), the European association for technical communication, which runs STE training.
- [Plain language guides](https://digital.gov/guides/plain-language) from Digital.gov (formerly PlainLanguage.gov), the US federal plain language guidance.

### EARS and requirements

- Mavin, A., Wilkinson, P., Harwood, A. and Novak, M. "Easy Approach to Requirements Syntax (EARS)." 17th IEEE International Requirements Engineering Conference (RE'09), 2009, pp. 317-322. [doi:10.1109/RE.2009.9](https://doi.org/10.1109/RE.2009.9)
- [EARS summary by Alistair Mavin](https://alistairmavin.com/ears/), the canonical description of the patterns.
- [ISO/IEC/IEEE 29148:2018](https://www.iso.org/standard/72089.html), Systems and software engineering, Life cycle processes, Requirements engineering.
- [INCOSE Requirements Working Group](https://www.incose.org/group/requirements-working-group/), publisher of the INCOSE Guide to Writing Requirements. A free [v4 summary sheet](https://www.incose.org/docs/default-source/working-groups/requirements-wg/guidetowritingrequirements/incose_rwg_gtwr_v4_summary_sheet.pdf) is available.
- [Adopting the EARS Notation to Improve Requirements Engineering](https://www.jamasoftware.com/requirements-management-guide/writing-requirements/adopting-the-ears-notation-to-improve-requirements-engineering/) (Jama Software), a practical primer.

## Credits and trademarks

ASD-STE100 is a specification of ASD (Aerospace, Security and Defence Industries Association of Europe), and STE and ASD-STE100 are its trademarks. This project is independent. It is not affiliated with, reviewed by, or endorsed by ASD. It applies the publicly described core writing principles and does not reproduce the specification.

EARS was created by Alistair Mavin and colleagues at Rolls-Royce and published at IEEE RE'09 (2009).

## License

[MIT](LICENSE). Use it, change it, ship it. A link back is appreciated.

Issues and pull requests are welcome, especially new before and after examples.
