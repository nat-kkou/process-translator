# Process Translator

> A scaffolding layer for non-engineering users working with AI on technical tasks. Builds process transparency without surveillance, and uses each invisible action as a moment for mental-model formation.

Internal name: **Landing Pad** — for the feeling we're designing toward. When AI executes work on a user's behalf and they don't see what happened, the user is suspended mid-air. The job of this skill is to give them ground under their feet, every time, without ever forcing them to look down.

---

## Example output

Imagine Sarah, an admissions officer at a small university. She has two spreadsheets — `applicants.csv` (student information) and `programs.csv` (program assignments). She wants Claude to merge them, filter for applicants who paid the deposit, sort by program, and save the result.

**Sarah's request:**

> Hi Claude — combine these two spreadsheets (applicants.csv and programs.csv) by student ID. Keep only the ones who paid the deposit, sort by program, save as a new file called admitted_by_program.csv, and tell me how many we have in each program.

### Without process-translator

Claude might reply:

> Done. I've merged the files on student_id, filtered for deposit_paid=True, sorted by program, and saved to admitted_by_program.csv. Program counts: Computer Science 23, Education 17, Business 31 (total: 71 admitted).

Sarah has her result, but no idea what just happened. Are her original files intact? Where did the new file go? What does "merged on student_id" actually mean? If something went wrong, how would she even know?

### With process-translator

Claude first asks how Sarah wants to follow along:

> Quick heads-up — this will involve a few behind-the-scenes steps (file changes, data processing, etc.). How would you like to follow along?
>
> - **Walk me through as you go** — I'll explain each step as I do it
> - **Summarize at the end** — I'll do the work first, then explain what happened
> - **Skip explanations** — just deliver the result
>
> Whatever you pick, I'll stick with it for this conversation.

Sarah picks **Walk me through as you go.** Claude then executes the task with inline narration:

---

**Step 1: Looked at both files.**

I just read `applicants.csv` and `programs.csv` (without changing them). `applicants.csv` has 142 rows of student info; `programs.csv` has 142 rows of program assignments. Both files share a `student_id` column — that's what I'll use to match them up.

> *In a non-AI workflow, this is like spreading two stacks of forms out side by side to confirm they can be cross-referenced.*

**Step 2: Merged the two files by student ID.**

I joined the two tables horizontally — every student's row now contains both their personal info and their program assignment. The result is a 142-row table held in memory; nothing saved yet.

> *This is what VLOOKUP does in Excel, or what you'd do by hand-matching two printed lists row by row.*

**Step 3: Filtered out applicants who hadn't paid the deposit.**

I removed every row where `deposit_paid` is False. 71 students remain.

> *Like pulling the unpaid forms out of the stack and setting them aside.*

**Step 4: Sorted by program.**

The 71 remaining rows are now in alphabetical order by program, so students in the same program sit together.

> *Like rearranging the stack into alphabetical groups.*

**Step 5: Saved the result as a new file.**

I saved the processed table as `admitted_by_program.csv` in the same folder you ran the command from. **Your two original files are untouched** — they're still exactly as they were.

> *Like opening a fresh document for the clean version while keeping the original two filed away.*

**Step 6: Counted students per program.**

- Computer Science: 23
- Education: 17
- Business: 31
- **Total: 71**

Done. If anything looks off, tell me which step and we'll check that one specifically.

---

### What Sarah now has

1. The result she asked for.
2. A readable record of *what just happened*, in her language.
3. An analog for each step, tying each AI action to a workflow she already knows.
4. Explicit confirmation that her original files weren't touched — the quiet anxiety most non-technical users carry into any AI interaction.
5. A clear way to debug. ("Tell me which step.")

No external system is watching Sarah's work. No telemetry, no logging, no surveillance. Everything that builds her mental model happens inside the conversation, in plain text, on her terms. This is what *process transparency without surveillance* looks like in practice.

---

## The problem

Non-engineering staff are increasingly using AI tools — often by following tutorials they found online without fully understanding what each step does. They type an instruction, the AI executes, files get modified, data gets processed, the result appears. The user can see the result but not the work. There is no visible mouse moving on a screen, no documents being passed between hands, no familiar choreography to anchor what just happened in the user's existing mental model of work.

Over time this produces a particular discomfort: the user becomes increasingly dependent on a system they cannot see, and the gap between what they can produce and what they understand widens. They feel competent in outcome and illiterate in process.

The conventional response is to push the user toward understanding the underlying technology (learn what an API is, learn what deployment means). This is the wrong move for most non-engineering roles — their job is not to become engineers. The right move is to build a *bridge* between the invisible action and the workflow they already know, repeatedly, until the AI's behavior becomes legible inside their existing professional vocabulary.

This skill is that bridge.

---

## Design principles

### 1. Scaffolding, not surveillance

The skill operates entirely inside the conversation. There is no external observer, no logging system, no wrapper application watching the user's AI use. All explanations are generated by Claude in the same session as the work, in plain text the user can see.

This is a hard constraint, not a limitation we'd lift if we could. Any system that watches a non-technical user's AI behavior to "help" them is documenting their vulnerability at the exact moment they are most exposed. The design intent is trust; surveillance produces the opposite.

### 2. Agency over inference

The skill does not auto-activate based on Claude's guess about what the user needs. When Claude is about to perform multi-step opaque work, it briefly asks the user how they want to follow along — *walk me through as you go*, *summarize at the end*, or *skip explanations* — and respects that choice for the rest of the session.

This extends the surveillance principle one step further. We don't watch the user to predict what they need, and we don't infer it from heuristics either. We ask, once, in plain language. The cost is a small upfront prompt. The benefit is that no one has scaffolding foisted on them, and no one has it silently withheld either. The user is the authority on what they need.

The ask itself is the smallest possible scaffolding — a one-time, lightweight checkpoint that surfaces a choice the user might not have known they had.

### 3. Analog bridges, not technical literacy

Every explanation has the same three-part shape:

1. **What we did** (plain verb, no jargon)
2. **What we got** (concrete, verifiable result)
3. **Non-AI analog** (in a workflow without AI, this is like...)

The third part is the actual scaffolding. The user does not need to learn what a "function" or an "API call" is. They need to learn that *what just happened* is recognizable — that AI is doing a shape of work they have done before, possibly by hand, possibly by another tool. The analog connects new action to existing schema.

When no good analog exists, the skill is required to say so directly. A forced analog teaches the user a wrong shape, which is worse than no scaffolding at all.

### 4. Mental-model formation as the long-term goal

The skill is not optimizing for immediate task transparency. It is optimizing for the user, over weeks and months of use, to gradually need less scaffolding — because they have actually built a model of what AI does. Each well-placed analog is a deposit into their mental model. Each redundant explanation is noise that erodes attention budget.

This is why the skill has explicit token discipline (3-sentence ceiling), why it tracks acknowledged understanding within a conversation, and why Project context is the recommended way to extend memory across sessions. The skill is meant to gracefully reduce itself as the user grows.

### 5. Modal flexibility (three modes, user-chosen)

Three modes are available, and the user picks: real-time inline narration (good for short workflows where each step matters), end-of-task summary (good for longer workflows where interruption would break focus), or silent execution (when the user wants only the result). No mode is the default — the choice is offered fresh whenever a new session begins or the task type changes substantially.

---

## Architecture

This skill is one layer of a four-layer concept. Implementing all four would require a separate application (and would violate Design Principle 1). Implementing layer 3 cleanly as a Skill is a meaningful product on its own.

| Layer | What it does | Where it lives |
| --- | --- | --- |
| 1. Detection | Identifies when AI is doing something invisible | Claude's own agentic awareness (emergent, not feature) |
| 2. Consent | Asks the user how they want to follow along, instead of inferring | Skill body (opt-in protocol) |
| **3. Content** | **Generates the explanation: analog selection, language, structure** | **This Skill** |
| 4. Tracking | Remembers user's literacy growth over time | Project instructions (manually maintained) |

The full vision would centralize layers 1, 2, and 4 in a dedicated system. We are deliberately not building that system. Skills + Projects gets us a working MVP that lets us test the actual open questions:

- When is an explanation scaffolding and when is it noise?
- Which analogies actually transfer, and which only seem to?
- How much exposure produces durable mental-model change?

These are LXD research questions, not engineering questions. The MVP is the instrument we use to answer them.

---

## Installation and use

The skill expects two surrounding conditions:

1. **A Project** with instructions that describe the user — role, prior tools, current technical literacy. The richer this context, the better the analogies.
2. **A Skill-aware Claude environment** (Claude.ai with Skills enabled, or Claude Code, or an API integration that loads the SKILL.md).

Drop the `process-translator` folder into your skills location, package as a `.skill` file if distributing to others, and write Project instructions that name the user.

Minimal viable Project instructions:

```
This user is [name], working in [role] at [organization]. Their day-to-day
tools include [list]. They have previously worked with [list of technical
concepts they have seen]. When using the process-translator skill, anchor
analogies in [their actual workflows, e.g. "VLOOKUP in Excel, mail merge
in Word, sorting CRM records by hand"].
```

---

## Known limitations

- **Triggering reliability is imperfect.** Claude under-triggers Skills on simple tasks, even with pushy descriptions. The skill description is written to compensate, but in practice some opaque actions will still execute without narration. Acceptable tradeoff for MVP.
- **No cross-session learning.** A user who runs the same skill across three separate conversations will get the same analog three times. Project instructions can carry context but require manual updating.
- **No measurement.** This MVP cannot tell whether the user's mental model is actually improving. Evaluating that requires either explicit user check-ins, or a longitudinal study, or both. Future work.
- **Analog quality depends on Project context.** Without role information, the skill falls back to generic-office analogs, which are usable but blunt.

---

## Future work

- Role-specific analogy libraries (`references/analogies-admissions.md`, `references/analogies-marketing.md`, etc.)
- A companion artifact: a short "what we did this week" summary the user can opt into reviewing at week's end — same content, different reading occasion, different mental-model effect
- A teardown of which analogs landed and which didn't, based on user feedback patterns

---

## License and contact

Licensed under MIT. See LICENSE.

Built by Yingyi Nathalie Lyu as part of an exploration of how Learning Experience Design principles can make AI tools more legible to non-engineering users. The skill itself is small. The real artifact is the question it asks: *what would it look like to design AI tools whose primary user-success metric is the user's growing autonomy from them?*

— [LinkedIn](https://linkedin.com/in/yingyi-lyu-0833692a0) · [Portfolio](https://eomikk915a40e.myportfolio.com) · [Email](yingyi.lyu@mail.mcgill.ca)
