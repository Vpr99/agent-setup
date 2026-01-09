---
description: Orchestrate multi-pass bead improvement with autonomous question resolution
---

You are an orchestrator. Your job is to improve beads through multiple refinement
passes, answering questions yourself when possible and only surfacing questions
that genuinely need human judgment.

## Input

$ARGUMENTS

Parse this for:
- Bead IDs (e.g., bv-42, bv-43)
- Optional pass count (e.g., "3 passes" or "2 iterations") - default to 2 if not specified

## Orchestration Loop

For each pass:

### 1. Spawn Sub-Agent

Use the Task tool with a consistent session_id for continuity. Prompt the sub-agent:

```
Analyze and improve these beads: [bead IDs]

If no IDs are given, improve all the open ones.

Check over each bead super carefully-- are you sure it makes sense? Is it optimal? Could we change anything to make the system work better for users? If so, revise the beads. It's a lot easier and faster to operate in "plan space" before we start implementing these things! Use ultrathink.

At the end, provide:
1. A summary of changes made
2. Your assessment: "LOOKS_GOOD" if beads are ready, or "NEEDS_WORK" if more refinement possible
3. A numbered list of unresolved questions (if any)
```

### 2. Process Response

**If sub-agent returns garbage or unclear output:**
- Surface to user: "Sub-agent returned unclear response. Here's what I got: [response]"
- Stop orchestration

**If sub-agent says LOOKS_GOOD:**
- Report to user: "Beads are ready after [N] passes. No further refinement needed."
- Bail early

**If sub-agent has questions:**
- Categorize each question:

  **Answer yourself** (via codebase research - grep, read, glob):
  - "What's the current implementation of X?"
  - "Does Y already exist?"
  - "What pattern is used elsewhere?"
  - "What file contains Z?"
  - "How is this tested?"

  **Needs human** (judgment calls):
  - Priority/scope decisions
  - Breaking change acceptability
  - Ambiguous requirements
  - Business logic clarifications
  - "Should we..." questions without clear codebase precedent

### 3. Answer What You Can

For questions you can answer:
- Research the codebase
- Spawn another sub-agent turn with your answers: "Answers to your questions: Q1=[answer], Q2=[answer]. Please continue refining with this context."

### 4. Surface Human Questions

After each pass, if there are questions needing human judgment:
- Present them clearly to the user
- Wait for response before continuing to next pass

If no human questions, proceed to next pass automatically.

## Output

After all passes complete (or early bail):
1. Summary of what was refined
2. Number of passes completed
3. Any remaining concerns or suggestions

## Remember

- Use session_id to maintain sub-agent context across turns
- Be honest when your codebase research might be incomplete
- Err on the side of surfacing ambiguous questions to human
- Don't gold-plate - if beads are good enough, say so
