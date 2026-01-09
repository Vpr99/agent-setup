# How I'm Writing Code (c/a 1/9/2026)

I've been promising to write this up. Here's how I'm actually coding with AI these days.

## My Setup

- OpenCode with Claude Opus as the main agent
- Sub-agents for parallel work: Opus, GPT-5.2, Gemini 3 Pro, GLM-4.7 (rotating experimental slot)
- [Beads](https://github.com/steveyegge/beads) for task management
- [bv](https://github.com/Dicklesworthstone/beads_viewer) to visualize/triage

**The key insight:** it's way easier to iterate on a plan than on code. Front-load the arguing, let multiple models poke holes, only implement once there's nothing left to debate.

**Why this seems like a lot of steps but isn't:**

- Most steps are hands-off - you kick them off and wait
- You're not reading anything until it's been through 1-2 refinement passes
- For smaller stuff, skip steps - straightforward beads go straight to implementation

## The Workflow

### Step 1: Brainstorm

`/brainstorm` - give a high-level explanation of what you're trying to achieve. Work back-and-forth with the agent to design the solution.

- Agent asks clarifying questions one at a time
- Proposes 2-3 approaches with tradeoffs
- You converge on a design
- Output: a plan document in `docs/plans/`

### Step 2: Design Review

`/design-review <path-to-plan>` - run 1-2x to iterate on the plan.

- Spawns 3 sub-agents in parallel (Opus, Gemini, GLM)
- Each reads the codebase independently, critiques the plan
- A synthesizer consolidates feedback into a v2 (then v3, v4...)
- Unless I see changes I disagree with, I don't bother reading the plan until it's been through at least one review pass

**Why this matters:** Catching a bad abstraction in a plan costs 30 seconds. Catching it in code costs an hour.

### Step 3: Make Beads

`/make-beads-from-plan <path>` - converts the plan into beads.

- Each bead is a self-contained work unit with context, rationale, and acceptance criteria
- Flat list of tasks (no epics, minimal dependencies - agents get confused by complex graphs)
- Subtasks if the work calls for it
- Everything a "future you" needs to know is in the bead itself

### Step 4: Improve Beads

`/improve-beads` or `/improve-beads-multiagent` - run 1-2x until quality.

- Single-agent version: one pass, returns unresolved questions
- Multi-agent version: orchestrated loop - answers its own questions via codebase research, only surfaces questions that genuinely need human judgment
- Stop when agent says "no further questions" or starts asking low-value bullshit questions
- Same as the plan: I don't read the beads until they've had a couple passes
- At this point, just skim for glaring mistakes (wrong test framework, bad assumptions)

### Step 5: Execute

`/ralph` - go for a walk.

- Works through open beads sequentially
- Spawns sub-agents to complete each bead
- Each sub-agent: picks up the bead, does the work, commits (conventional commits), marks complete
- Reports back issues, bugs, anything notable
- You're not needed here

### Step 6: Code Review & More Beads

`/code-review` - see what the swarm comes back with.

- Spawns 3 sub-agents in parallel to review the branch
- Synthesizes feedback: what to fix, what to ignore, priority order
- Argue the points, figure out what you're actually unhappy with
- `/file-bead` to create new beads for the issues worth fixing
- `/improve-beads` on the new beads
- `/ralph` again

### Step 7: QA

Put on your QA hat. Actually use the feature.

- Bonus points: give the LLM tools to do this autonomously (CLI, browser-use MCP, etc.)
- Point out issues
- `/debug` for anything weird - triggers systematic debugging with extended thinking
- `/file-bead` liberally for anything that needs fixing
- Loop back through improve → ralph as needed

### Step 8: Final Review

After all that, review the code once in GitHub.

- By now you've had multiple model perspectives on design
- Multiple model perspectives on implementation
- Iterated on issues found during QA
- This review is a sanity check, not the first line of defense
