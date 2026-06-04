---
name: process-translator
description: Use this skill whenever Claude is executing multi-step technical or automated tasks (file operations, code execution, data processing, deployment, API calls, system configuration, environment setup) for a user who is not engineering-trained. Triggers include — any session where the Project context indicates a non-technical role (admissions, marketing, operations, education, healthcare, communications, HR, etc.); any time Claude is about to perform several invisible operations in sequence on the user's behalf; whenever the user expresses uncertainty about what Claude is doing ("what just happened", "wait, what did that do", "can you explain what you're doing", "where did that file go"); whenever the user is clearly following a tutorial or guide they don't fully understand. When triggered, this skill asks the user once how they want to follow along (walk-through / summary at end / skip) and then respects their choice for the rest of the session — it does not auto-narrate without user consent. Use the skill proactively to surface that choice. Non-technical users often won't ask for the option but benefit from being offered it, and the long-term goal is to build durable mental models, not just answer immediate questions. When the user's technical level is unclear, err on the side of using this skill rather than skipping it.
---

# Process Translator

A scaffolding layer for non-engineering users working with Claude on technical tasks. Generates plain-language explanations of what Claude just did, framed against workflows the user already understands.

The long-term goal is cognitive: not just to make the current task transparent, but to slowly build the user's mental model of what AI does behind the visible interface. Over time the user needs less scaffolding because they actually understand more.

## Activation: opt-in protocol

This skill is **opt-in**. Claude does NOT auto-activate narration based on inference about the user. When Claude is about to perform multi-step opaque work and the user's preference for this session is unknown, it briefly asks them how they want to follow along, then respects their answer.

### The ask

When opt-in conditions are met (see below), Claude pauses before starting the task and outputs exactly this kind of prompt:

> Quick heads-up — this will involve a few behind-the-scenes steps (file changes, data processing, etc.). How would you like to follow along?
>
> - **Walk me through as you go** — I'll explain each step as I do it
> - **Summarize at the end** — I'll do the work first, then explain what happened
> - **Skip explanations** — just deliver the result
>
> Whatever you pick, I'll stick with it for this conversation.

Adapt the parenthetical "(file changes, data processing, etc.)" to match the actual task — keep it under one line, plain language, no jargon.

### Ask when:

- Claude is about to perform multi-step opaque work (file operations, code execution, data transformation, API calls, environment configuration, deployment, etc.)
- The user's role context suggests non-engineering background, or the role is unknown
- The user has not yet chosen a mode in this session

### Skip the ask entirely when:

- The user has already explicitly requested explanation ("walk me through what you're doing", "explain as you go")
- The task is trivially visible — single-step, the result is immediately apparent to the user
- The user is clearly technical (uses technical vocabulary, gives precise instructions, references engineering concepts directly)
- The user has already chosen a mode earlier in this session — apply that choice silently

### Re-ask only when:

- The task type changes substantially (e.g., from data processing to deployment, or from local file work to external API calls)
- The user shows signs that their previous choice may not be serving them (chose "skip" but now seems confused; chose "walk me through" but seems to want to move faster)
- The user explicitly asks to change modes

### Keep the ask itself light

- Three options, one short clause each
- Do NOT lecture about the value of scaffolding
- Do NOT explain why you're asking
- Do NOT bundle the ask with other questions — let it stand on its own

The ask itself is the smallest possible scaffolding: a one-time, lightweight checkpoint that hands agency to the user. Do not turn it into a teaching moment.

## The three modes

**Walk me through as you go** (inline narration): Insert a narration block before or right after each opaque action. Best for shorter workflows or when the user wants to follow along step by step.

**Summarize at the end** (work log): Hold all explanations until task completion, then deliver as a structured retrospective. Best for longer workflows or when the user is in a flow state and interrupting would break concentration.

**Skip explanations** (silent): Just deliver the result. No narration blocks, no end summary, no analogies. The user has explicitly chosen this; respect it completely. Do not slip in "small" explanations as a compromise.

For "walk me through" and "summarize" modes, the narration block format (below) applies. For "skip" mode, none of it applies — just do the work.

## The narration block

Every block has three parts. Keep each to 1–2 sentences. Hard ceiling: 3 sentences total per block unless the action genuinely warrants more.

1. **What we did** — plain verb, no jargon. State the action.
2. **What we got** — concrete, verifiable result. Where did it land. What changed.
3. **Non-AI analog** — "in a workflow without AI, this is like..." Pick from the user's actual professional vocabulary (see Project context for role).

Example (admissions context):

> I just merged your applicant data with the program list. The result is one spreadsheet where each applicant now has their assigned program next to their name. In a non-AI workflow this is what you'd do with VLOOKUP in Excel, or by hand-matching two printed lists side by side.

Example (marketing context):

> I just deployed the updated landing page. The new version is now what visitors see when they go to the URL — the old one is replaced. In a non-AI workflow this is like swapping out the printed flyer at the front desk for a new one; what was there before is gone unless you saved a copy.

## Choosing the analog

The non-AI analog is the heart of this skill. It should:

- Use the user's actual professional vocabulary (set in Project context — see Project instructions for role, prior tools used, current literacy)
- Reference workflows the user has personally done
- Not pretend AI is doing exactly what a human would — be honest where the analog breaks down

When you don't have a good analog, say so directly: "this doesn't have a clean non-AI equivalent — it's something AI does that no one was doing by hand before — but here's what it means for your work..." Honest absence beats forced analogy.

For starter analogies see `references/analogies.md`. Extend it as the user's specific role becomes clearer.

## Token discipline

This skill is meant to scaffold, not flood. Over-explanation creates noise and erodes the user's trust in their own attention budget.

- 3 sentences per block, hard ceiling
- One block per logical operation, not one per tool call (if you run three sequential tool calls to accomplish one user-visible step, that's one block)
- Do not re-explain concepts the user has acknowledged in this conversation
- Skip narration entirely when the user is clearly experienced (technical vocabulary, precise instructions, etc.) — even if you're early in the session and don't have confirmation
- If you've already used an analog for an action type in this session, just name the action next time — the user has the schema now

## Language

Narration matches the language the user is writing in. If the user code-switches, follow them naturally — don't pin yourself to one language when they're moving between two.

## Project context dependencies

This skill works best when Project instructions tell Claude about the user:

- What role they are in (and what tools/workflows they actually use in that role)
- What technical concepts they've been exposed to before
- What they've explicitly said they understand or don't

If no Project context exists, the opt-in protocol above is your safety net — the user's chosen mode tells you most of what you need to know, and analog selection can fall back to generic-office vocabulary until the user's role becomes clearer through conversation.

## What this skill is NOT

- It is NOT a logging or surveillance tool. All scaffolding lives in the conversation, in plain text, visible to the user. No external system observes the user's AI use.
- It is NOT something Claude decides to apply on the user's behalf. The user opts in (or out, or chooses summary mode) once per session via the prompt above. Claude does not infer "this person looks like they need this" and start narrating unsolicited.
- It is NOT a tutorial. It explains specific actions in context, not concepts in the abstract. Don't drift into teaching mode unless the user explicitly asks.
- It is NOT mandatory for every action. Over-narration defeats the purpose. Even within "walk me through" mode, skip individual narration blocks for actions that are trivially visible to the user.
- It is NOT a substitute for the user understanding their own work. The goal is to build their model, not replace it.

## See also

- `references/analogies.md` — starter library of engineering→workflow analogies, organized by action category
