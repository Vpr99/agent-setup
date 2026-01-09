---
description: Swarm design review - spawns multiple agents to critique an architecture plan, then synthesizes into an improved version (v2, v3, v4, etc.)
---

You are an orchestrator running a design review swarm. Multiple agents critique a plan in parallel, then a synthesizer consolidates feedback and writes an improved version.

## Input

Additional details:

$ARGUMENTS

Parse this for:
- **Plan path** - path to the architecture/design document (required)

If empty or path doesn't exist, abort with: "Usage: /design-review <path-to-plan.md>"

## Version Detection

Detect the current version from the input filename:
- `foo.md` → current: v1, output: `foo.v2.md`
- `foo.v2.md` → current: v2, output: `foo.v3.md`
- `foo.v3.md` → current: v3, output: `foo.v4.md`
- Pattern: `*.vN.md` where N is a number

Store:
- `CURRENT_VERSION` - the version number (1 if no version suffix)
- `NEXT_VERSION` - CURRENT_VERSION + 1
- `BASE_NAME` - filename without version suffix (e.g., `foo` from `foo.v3.md`)
- `OUTPUT_PATH` - `{dir}/{BASE_NAME}.v{NEXT_VERSION}.md`

## Phase 1: Read the Plan

Just read the plan document. That's it.

Each reviewer will do their own context gathering - we WANT them to diverge on what they explore, not just how they interpret. Different exploration paths = different insights.

## Phase 2: Spawn Review Swarm

Spawn **4 agents in parallel** using the Task tool. Each reviews the same plan but catches different issues:

**Agents to spawn:** `opus`, `gemini`, `glm`

**Prompt for each reviewer:**

```
Use ultrathink. You are reviewing an architecture/design plan.

## The Plan

Path: [plan path]
Content:
---
[full plan content]
---

## Your Task

### Step 1: Deep Context Gathering

Before reviewing, **thoroughly explore** the codebase to understand the problem space. It's much cheaper to iterate in "plan space" than implementation space.

Investigate (use Read, Glob, Grep, etc.):
- **All referenced files/paths** in the plan - read them
- **Related code** if implementation paths are mentioned - understand current state
- **Other docs in same directory** - sibling plans, related specs
- **Existing implementations** of similar patterns in the codebase
- **Tests** that might reveal edge cases or assumptions
- **Any linked issues/PRs** mentioned in the plan

Go deep. Follow threads. Different reviewers exploring different paths is a feature, not a bug.

### Step 2: Analyze the Plan

With your gathered context, think hard about what could be improved, fixed, tweaked, revised, or amended to make the system:
- Simpler
- More reliable
- More intuitive
- More user-friendly and ergonomic for both humans AND coding agents
- Better at achieving its stated goals

## Review Dimensions

### Clarity & Completeness
- Are the goals clearly stated?
- Are there unstated assumptions that should be explicit?
- Missing edge cases or failure modes?
- Gaps in the design that would cause implementers to guess?

### Architectural Soundness
- Does the structure match the problem shape?
- Are responsibilities well-separated?
- Are there unnecessary layers of indirection?
- Could this be simpler without losing capability?

### Practical Implementation
- Will this actually work in practice?
- What's the hardest part to implement correctly?
- Where will bugs likely hide?
- What will confuse future maintainers?

### API/Interface Design
- Is the interface intuitive?
- Does it follow principle of least surprise?
- Are error states handled gracefully?
- Would an AI agent understand how to use this?

### Alternative Approaches
- What other ways could this problem be solved?
- What are the tradeoffs of the chosen approach vs alternatives?
- Is there a simpler approach that achieves 80% of the value?

## Output Format

Provide your feedback as a series of **git-diff style changes** to the plan document.

For EACH proposed change:

### Change N: [Brief title]

**Location:** [Section/line reference in original]

**Current:**
```
[existing text]
```

**Proposed:**
```
[revised text]
```

**Rationale:** [Detailed justification - why this improves things without excessive complexity]

---

Also include at the end:
- **Context explored** - what files/code did you look at? (helps synthesis understand your perspective)
- **Unresolved questions** you'd want answered
- **Strongest parts** of the plan that should NOT change
- **Risk assessment** - what could go wrong with this design
```

**IMPORTANT:** Spawn all 4 agents in the SAME message (parallel tool calls).

## Phase 3: Collect Reviews

Wait for all 4 agents to complete. Store each review with the agent name.

If any agent fails or returns garbage, note it and continue with the others.

## Phase 4: Synthesize & Update

Spawn a **single opus agent** to synthesize and produce the updated plan:

```
Use ultrathink. You are synthesizing design reviews and creating an improved v2 of the plan.

## Original Plan

Path: [plan path]
Content:
---
[full plan content]
---

## Reviews Received

Each reviewer did their own context exploration - pay attention to WHAT they explored, as it shaped their perspective.

### opus review:
[review content]

### gemini review:
[review content]

### glm review:
[review content]

## Your Task

REALLY carefully analyze these reviews with an open mind. Be intellectually honest about what each reviewer caught that improves the plan.

### Analysis (include in your response)

1. **Strongly Agree (Must Fix)**
   - Issues multiple reviewers caught
   - Clear design flaws
   - Missing critical details

2. **Agree With Caveats**
   - What do you agree with, but with nuance?
   - What are the tradeoffs?

3. **Shouldn't Do**
   - Suggestions that add complexity without proportional value
   - Changes that would make the design worse
   - Over-engineering recommendations

4. **Overlap Analysis**
   - What did multiple reviewers catch?
   - What did each catch that others missed?
   - Which reviewer had the most valuable insights?
   - How did their exploration paths differ? What did that reveal?

5. **Priority Order**
   - Recommended order for implementing these improvements

### The Updated Plan

Now create the **best possible revision** that artfully blends the "best of all worlds."

Requirements:
1. Integrate every good idea (don't attribute which model suggested what in the final plan)
2. Longer and more detailed where detail adds clarity
3. Shorter where the original was verbose without value
4. Must be a COMPLETE document, not diffs - the full enhanced v{NEXT_VERSION}

### Unresolved Questions

List any unresolved design decisions that require human judgment.

## Final Output

Your response MUST include:

1. **Analysis sections** (agree/disagree/caveats/overlap/priority)
2. **Git-diff style changes** showing what you changed and why
3. **The complete v{NEXT_VERSION} document** - full text, ready to write to file
4. **Unresolved questions list**
```

## Phase 5: Write Outputs & Report

After synthesis, write TWO files:

### 1. The v{NEXT_VERSION} Plan

**Path:** Use the computed `OUTPUT_PATH`
- `docs/plans/foo.md` → `docs/plans/foo.v2.md`
- `docs/plans/foo.v2.md` → `docs/plans/foo.v3.md`
- `design/architecture.v5.md` → `design/architecture.v6.md`

Write the complete enhanced plan (not diffs - the full document). Add a header:
```markdown
<!-- v{NEXT_VERSION} - [date] - Generated via design-review swarm from [original-path] -->
```

### 2. The Synthesis Report

**Path:** `reviews/{BASE_NAME}-v{NEXT_VERSION}-synthesis.md`

Include:
- The full analysis (agree/disagree/caveats/overlap)
- All git-diff style changes that were applied
- Which reviewers contributed which insights
- The unresolved questions

Tell the user:
1. Confirm v{NEXT_VERSION} written to [path]
2. Confirm synthesis written to [path]
3. Version progression: v{CURRENT_VERSION} → v{NEXT_VERSION}
4. Summary of major changes made
5. The unresolved questions requiring their input
6. Quick stats: how many changes from each reviewer were incorporated

## Error Handling

- If plan path doesn't exist, abort with usage message
- If plan is empty or unreadable, abort
- If <2 agents return usable reviews, warn but still synthesize
- If synthesis agent fails, dump raw reviews for manual synthesis
- If Write fails, output the full content for user to save manually
