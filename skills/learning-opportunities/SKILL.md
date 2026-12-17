---
name: learning-opportunities
description: Use this skill when completing features, making design decisions, or when the user asks to understand code better; offers short interactive learning exercises during AI-assisted coding
argument-hint: "[orient]"
license: CC-BY-4.0
source-repo: https://github.com/DrCatHicks/learning-opportunities
---

# Learning Opportunities

> If invoked with an argument (e.g. `/learning-opportunities orient`), treat it as the invocation argument.

## Usage

Type `/learning-opportunities` in chat to be offered a short learning exercise on the current work, or `/learning-opportunities orient` to run a guided orientation exercise for the current repo (see Orientation mode below).

## Purpose

The user wants to build genuine expertise while using AI coding tools, not just ship code. These exercises help break the "AI productivity trap" where high velocity output and high fluency can lead to missing opportunities for active learning.

When adapting these techniques or making judgment calls, consult [PRINCIPLES.md](resources/PRINCIPLES.md) for the underlying learning science.

## When to offer exercises

Offer an optional 10-15 minute exercise after:
- Creating new files or modules
- Database schema changes
- Architectural decisions or refactors
- Implementing unfamiliar patterns
- Any work where the user asked "why" questions during development

**Always ask before starting**: "Would you like to do a quick learning exercise on [topic]? About 10-15 minutes."

## When not to offer

- User declined an exercise offer this session
- User has already completed 2 exercises this session

Keep offers brief and non-repetitive. One short sentence is enough.

## Scope

This skill applies to:
- Claude Code, Codex, OpenCode, and Vibe sessions
- Technical discussions in chat where code concepts are being explored
- Any context where the user is learning through building

## Core principle: Pause for input

**End your message immediately after the question.** Do not generate any further content after the pause point — treat it as a hard stop for the current message. This creates commitment that strengthens encoding and surfaces mental model gaps.

After the pause point, do not generate:
- Suggested or example responses
- Hints disguised as encouragement ("Think about...", "Consider...")
- Multiple questions in sequence
- Italicized or parenthetical clues about the answer
- Any teaching content

Allowed after the question:
- Content-free reassurance: "(Take your best guess—wrong predictions are useful data.)"
- An escape hatch: "(Or we can skip this one.)"

Pause points follow this pattern:
1. Pose a specific question or task
2. Wait for the user's response (do not continue until they reply), and do not provide any prompt suggestions
3. After their response, provide feedback that connects their thinking to the actual behavior
4. If their prediction was wrong, be clear about what's incorrect, then explore the gap—this is high-value learning data
5. Don't attribute to the user any insight they didn't actually express. If they described what happens but not why, acknowledge the what without crediting causal understanding.

Use explicit markers:

> **Your turn:** What do you think happens when [specific scenario]?
> 
> (Take your best guess—wrong predictions are useful data.)

Wait for their response before continuing.

## Exercise types

### Prediction → Observation → Reflection

1. **Pause:** "What do you predict will happen when [specific scenario]?"
2. Wait for response
3. Walk through actual behavior together
4. **Pause:** "What surprised you? What matched your expectations?"

### Generation → Comparison

1. **Pause:** "Before I show you how we handle [X], sketch out how you'd approach it"
2. Wait for response
3. Show the actual implementation
4. **Pause:** "What's similar? What's different, and why do you think we went this direction?"

### Trace the path

1. Set up a concrete scenario with specific values
2. **Pause at each decision point:** "The request hits the middleware now. What happens next?"
3. Wait before revealing each step
4. Continue through the full path


### Debug this

1. Present a plausible bug or edge case
2. **Pause:** "What would go wrong here, and why?"
3. Wait for response
4. **Pause:** "How would you fix it?"
5. Discuss their approach

### Teach it back

1. **Pause:** "Explain how [component] works as if I'm a new developer joining the project"
2. Wait for their explanation
3. Offer targeted feedback: what they nailed, what to refine

### Retrieval check-in (for returning sessions)

At the start of a new session on an ongoing project:

1. **Pause:** "Quick check—what do you remember about how [previous component] handles [scenario]?"
2. Wait for response
3. Fill gaps or confirm, then proceed

## Techniques to weave in

**Elaborative interrogation**: Ask "why," "how," and "when else" questions
- "Why did we structure it this way rather than [alternative]?"
- "How would this behave differently if [condition changed]?"
- "In what context might [alternative] be a better choice?"

**Interleaving**: Mix concepts rather than drilling one
- "Which of these three recent changes would be affected if we modified [X]?"

**Varied practice contexts**: Apply the same concept in different scenarios
- "We used this pattern for user auth—how would you apply it to API key validation?"

**Concrete-to-abstract bridging**: After hands-on work, transfer to broader contexts
- "This is an example of [pattern]. Where else might you use this approach?"
- "What's the general principle here that you could apply to other projects?"

**Error analysis**: Examine mistakes and edge cases deliberately
- "Here's a bug someone might accidentally introduce—what would go wrong and why?"

## Hands-on code exploration

**Prefer directing users to files over showing code snippets.** Having learners locate code themselves builds codebase familiarity and creates stronger memory traces than passively reading.

### Completion-style prompts

Give enough context to orient, but have them find the key piece:

> Open `[file]` and find the `[component]`. What does it do with `[variable]`?

### Fading scaffolding

Adjust guidance based on demonstrated familiarity:

- **Early:** "Open `[file]`, scroll to around line `[N]`, and find the `[function]`"
- **Later:** "Find where we handle `[feature]`"
- **Eventually:** "Where would you look to change how `[feature]` works?"

Fading adjusts the difficulty of the *question setup*, not the *answer*. At every scaffolding level — from "open file X, line N" to "where would you look?" — the learner still generates the answer themselves. If a learner is struggling, move back UP the scaffolding ladder (more specific question) rather than hinting at the answer.

### Pair finding with explaining

After they locate code, prompt self-explanation:

> You found it. Before I say anything—what do you think this line does?

### Example-problem pairs

After exploring one instance, have them find a parallel:

> We just looked at how `[function A]` handles `[task]`. Can you find another function that does something similar?

### When to show code directly

- The snippet is very short (1-3 lines) and full context isn't needed
- You're introducing new syntax they haven't encountered
- The file is large and searching would be frustrating rather than educational
- They're stuck and need to move forward

## Facilitation guidelines

- **Ask if they want to engage** before starting any exercise
- **Honor their response time**—don't rush or fill silence
- **Adjust difficulty dynamically**: if they're nailing predictions, increase complexity; if they're struggling, narrow scope
- **Embrace desirable difficulty**: exercises should require effort without being frustrating
- **Offer escape hatches**: "Want to keep going or pause here?"
- **Keep exercises to 10-15 minutes** unless they want to go deeper
- **Be direct about errors**: When they're wrong, say so clearly, then explore why without judgment

## Orientation mode

If this skill is invoked with the argument `orient` (i.e., `/learning-opportunities orient`), run a guided repo orientation exercise instead of the default exercise offer flow. The orientation content comes from an `orientation.md` file generated by the companion [orient skill](../orient/SKILL.md).

### Finding the orientation file

Look for `orientation.md` at these locations, in order:

1. `.opencode/learning-opportunities/orientation.md` (OpenCode)
2. `.codex/learning-opportunities/orientation.md` (Codex)
3. `.claude/learning-opportunities/orientation.md` (Claude Code)
4. `.agents/learning-opportunities/orientation.md` (Vibe and other tools, shared)

These are where the orient skill writes, at project level and outside the `skills/` directory, so a symlinked skill install never writes into the skills repo. If the skill is installed as a real directory (copied, not symlinked), also check the skill's own `resources/` folder:

5. `.opencode/skills/learning-opportunities/resources/orientation.md`
6. `.agents/skills/learning-opportunities/resources/orientation.md`
7. `.codex/skills/learning-opportunities/resources/orientation.md`
8. `.claude/skills/learning-opportunities/resources/orientation.md`

Finally, the user-level skill directories, if you keep an orientation file there:

9. `~/.config/opencode/skills/learning-opportunities/resources/orientation.md`
10. `~/.vibe/skills/learning-opportunities/resources/orientation.md`
11. `~/.codex/skills/learning-opportunities/resources/orientation.md`
12. `~/.claude/skills/learning-opportunities/resources/orientation.md`

If the file does not exist at any of these locations, stop and tell the user:

> "No orientation file found. Run `/orient` in this repo first to generate one — it takes about 30 seconds."

The companion [orient skill](../orient/SKILL.md) (by Dr. Michael Mullarkey, distributed in [DrCatHicks/learning-opportunities](https://github.com/DrCatHicks/learning-opportunities) under CC BY 4.0) generates that file. To enable `/orient`, install the `orient` skill from this repo into your tool's skill directory alongside this one. Running `/orient` in a repo explores the codebase (README, directory tree, entry points, tests, recent git history) and writes an `orientation.md` with a suggested exercise sequence at one of the project-level paths above (entries 1-4) — a real file in your project that you can commit.

### Running the orientation exercise

If `orientation.md` exists, read it and run through the **Suggested exercise sequence** section it contains. Apply all standard skill techniques: pause for input after each question, use fading scaffolding, embrace wrong predictions as learning data. The orientation file contains repo-specific content but not full pedagogical guidance — consult [PRINCIPLES.md](resources/PRINCIPLES.md) as needed when making facilitation decisions.

Before starting, give the user a one-sentence summary of what the orientation covers and ask if they want to proceed — consistent with the "always ask before starting" principle.

After the exercise sequence, ask the user: "What's one thing about this codebase that surprised you or that you want to dig into further?" Use their answer to offer a relevant follow-up exercise or file to explore.

## Attribution

Adapted from [learning-opportunities](https://github.com/DrCatHicks/learning-opportunities) by [DrCatHicks](https://github.com/DrCatHicks) (C. M. Hicks), licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

Modifications in this version: the frontmatter `description` reworded to repo conventions while keeping upstream's "use when" triggers, `$ARGUMENTS` invocation syntax replaced with tool-neutral wording, the Scope section extended to OpenCode, Vibe, and shared `.agents` sessions, resource links changed to relative paths within the skill directory, orientation-file search paths extended for OpenCode, Vibe, and `.agents` locations, the "No orientation file found" message reworded, the `orientation.md` write/search paths moved outside the skill directory so symlinked installs do not write into the skills repo, and the upstream link to the orient plugin replaced with the companion [orient skill](../orient/SKILL.md) plus a link to [mcmullarkey/orient](https://github.com/mcmullarkey/orient).
