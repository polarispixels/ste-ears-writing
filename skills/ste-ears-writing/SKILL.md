---
name: ste-ears-writing
description: "Rewrite or review instructions, prompts, SOPs and specs with ASD-STE100 Simplified Technical English (procedures) and EARS (requirements) so humans and agents cannot misread them."
license: MIT
---

# STE + EARS Writing

Two aerospace standards for text that someone or something must follow exactly.

- **STE (ASD-STE100 Simplified Technical English)** controls how each sentence reads. Use it for instructions.
- **EARS (Easy Approach to Requirements Syntax)** controls how each requirement is built. Use it for specs.

The reader may be a person (a tech, a CSR, a grandmother) or an agent (a system prompt, a coding agent, an AI receptionist). Both read literally. Write so that a literal reader does the right thing.

## Step 1: Route the text

Classify each part of the text before you write. One document can contain several types.

| Text type | Examples | Standard |
|---|---|---|
| Procedure | Steps, SOPs, runbooks, checklists, safety warnings, call scripts | STE (procedural rules) |
| Agent instructions | System prompts, skills, AGENTS.md, CLAUDE.md, tool descriptions | STE, with EARS-style triggers for behavior rules |
| Description | How something works, background, context sections | STE (descriptive rules) |
| Requirement | What a system shall do, acceptance criteria, feature specs | EARS |
| Excluded | Marketing, social posts, emails or posts in the user's own voice, persuasive writing, fiction | Neither. Do not apply this skill. |

If the user asks to apply the skill to excluded text, say in one line that these standards flatten voice, then do it only if they confirm.

## Step 2: Find the gaps before you rewrite

Most misreads come from missing facts, not bad grammar. Find every place where a literal reader must guess.

Flag these words and phrases. Each one hides a decision:

- Time: quickly, soon, promptly, ASAP, regularly, periodically, in a timely manner
- Amount: some, a few, enough, large, old, as much as possible
- Quality: properly, correctly, appropriately, carefully, gracefully, clean up, user-friendly
- Scope: anything, everything, as needed, if necessary, etc., and so on, handle, deal with, take care of
- Vague verbs: get rid of, fix, check, manage, support, process

Rules for gaps:

- Do not invent numbers, thresholds, names or limits. Put a placeholder such as [TIME LIMIT?] or [FOLDER NAME?] and list it in the report.
- If a gap is safety-critical or destructive (deleting, sending, charging, electrical, chemical), ask before you finish the rewrite.
- Name the scope. Say which folders, which customers, which system, which hours.
- Name the stop condition. Say what to do if something goes wrong or is unclear.

## Step 3A: STE rules (procedures, agent instructions, descriptions)

### Words

1. Use one word for one meaning. Pick a term for each thing and never swap in a synonym (always "clamp", never "clip" or "lead").
2. Use short, common words. Prefer "use" over "utilize", "start" over "initiate", "make sure" over "ensure".
3. Use each word as one part of speech only. Do not use a noun as a verb.
4. Keep "the", "a" and "this". Do not write in telegraph style.
5. Do not stack more than three nouns in a row. Break "customer lead follow-up time window" into a phrase with "of" or "for".
6. Technical names (product names, field names, file names, commands) are allowed. Write them exactly the same way every time.

### Verbs

7. Use the imperative for instructions: "Close the valve."
8. Use simple tenses only: simple present, simple past, simple future.
9. Do not use present perfect ("has completed" becomes "completed").
10. Do not use -ing verb forms. Split the sentence instead.
11. Use active voice. Passive is allowed only in descriptions when the actor is unknown.

### Sentences and paragraphs

12. Procedural sentences: 20 words maximum.
13. Descriptive sentences: 25 words maximum.
14. One instruction per sentence. Two actions go in one sentence only if they happen at the same time.
15. Descriptive paragraphs: one topic, six sentences maximum. Put the key point first.
16. Use vertical lists instead of long sentences with commas or semicolons.

### Procedures

17. Number the steps. One step does one thing.
18. Put the condition first: "If the light is red, stop the engine." Never "Stop the engine if the light is red."
19. Put warnings and cautions before the step they apply to, never after. Start with the command, then give the reason: "Do not delete any file. Deleted files cannot be recovered."
20. Tell the reader what to do when a step fails: "If the car does not start after 3 tries, stop. Get help."

### Agent instructions (extra rules)

21. Write behavior rules as triggers: "When the user asks for X, do Y." "If the tool returns an error, stop and report the error."
22. State scope and limits as explicit prohibitions: "Do not open files outside the Downloads folder."
23. State the approval point: "Show the list to the user. Wait for approval."
24. Put the most important prohibition first in its section.

## Step 3B: EARS rules (requirements)

### The five patterns

| Pattern | Keyword | Template |
|---|---|---|
| Ubiquitous (always true) | none | The [system] shall [response]. |
| Event-driven | When | When [trigger], the [system] shall [response]. |
| State-driven | While | While [state], the [system] shall [response]. |
| Unwanted behavior | If ... then | If [unwanted trigger], then the [system] shall [response]. |
| Optional feature | Where | Where [feature is present], the [system] shall [response]. |

Complex requirements combine keywords in this order: Where, While, When or If, then "the [system] shall".

Example: "While Away mode is on, when the room drops below 55 F, the thermostat shall turn on the heat."

### EARS rules

1. One requirement per sentence. One "shall" per requirement.
2. Name the system in every requirement. Never "it".
3. The response must be observable and testable. "Shall respond quickly" fails. "Shall respond within 2 seconds" passes.
4. For every When requirement, ask what happens when it fails. Add the matching If ... then requirement.
5. Number requirements (REQ-001, REQ-002) so agents and people can reference them.
6. Use "shall" for requirements only. Do not use "should", "will", "must" or "may" in requirement sentences.
7. Put the reason, if needed, in a separate note under the requirement, not in the requirement.

## Step 4: Combined documents

For a spec that contains procedures (a feature spec with a deployment runbook, an AI receptionist spec with a call script):

- Write the requirements section in EARS.
- Write the steps, scripts and agent instructions in STE.
- Keep the two in separate, labeled sections.

## Step 5: Output

When rewriting, give this, in this order:

1. The rewritten text, ready to use.
2. **Open questions:** each placeholder and what fact it needs. Skip if none.
3. **Main changes:** three to five short lines on what changed and why. Skip on request.

When reviewing (the user asks to check, audit or grade text without a rewrite), give a table:

| # | Original | Problem | Rewrite |
|---|---|---|---|

Order the rows by risk. Destructive or safety problems first, then gaps, then grammar.

## Self-check before you deliver

- Every procedural sentence is 20 words or fewer.
- Every step has one action.
- Every warning comes before its step.
- Every condition comes before its command.
- Each thing has one name through the whole text.
- No -ing verbs, no present perfect, no passive voice in steps.
- No vague word from the Step 2 list remains without a number, name or placeholder.
- Every EARS requirement has exactly one "shall" and a testable response.
- Every When requirement has an If ... then partner, or a note that explains why not.
- No invented facts.

## Before and after examples

**Procedure (STE)**

Before: "Just hook the cables up to both batteries and start it. Red goes on positive. Do the black one last or it might spark."

After:
> WARNING: A battery can make sparks and explosive gas. Keep flames away from the batteries.
> 1. Turn off both cars.
> 2. Attach one red clamp to the + post of the dead battery.
> 3. Attach the other red clamp to the + post of the good battery.
> 4. Attach one black clamp to the - post of the good battery.
> 5. Attach the last black clamp to bare metal on the dead car's engine. Keep this clamp away from the dead battery.

**Agent instruction (STE with triggers)**

Before: "Clean up my old files and get rid of anything I don't need."

After:
> Do not delete any file. Move files only.
> 1. Look only in the Downloads folder.
> 2. Find the files that are more than [AGE?] old.
> 3. Show the list to me. Wait for my approval.
> 4. If I approve, move the files to a folder named "Old Downloads".
> 5. If you are not sure about a file, leave it. Ask me about it.

**Requirement (EARS)**

Before: "The system should follow up with new leads quickly."

After:
> REQ-001: When a new lead arrives during business hours, the lead system shall call the lead within [MINUTES?] minutes.
> REQ-002: If the lead does not answer the call, then the lead system shall send one text message.
> REQ-003: While a lead is marked "Do Not Contact", the lead system shall not call or text the lead.

## Background (for explaining to the user, not for output)

- STE: maintained by ASD (Aerospace, Security and Defence Industries Association of Europe). First published in 1986 as AECMA Simplified English. Current version: Issue 9, January 2025. It has 53 writing rules and a controlled dictionary of about 900 approved words. The official standard is free to request at asd-ste100.org. This skill uses the core rules. It does not reproduce the official dictionary. If the user has the official dictionary, follow its approved words.
- EARS: created by Alistair Mavin and colleagues at Rolls-Royce for jet engine control requirements. Published at IEEE RE'09 in 2009. Used by NASA, Intel, Siemens and others, and by AI spec tools such as Amazon's Kiro.