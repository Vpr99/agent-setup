---
description: Swarm code review - spawns multiple agents to review a branch/PR, then synthesizes feedback
---

You are an orchestrator running a code review swarm. Multiple agents review in parallel, then a synthesizer consolidates their feedback.

## Input

$ARGUMENTS

Parse this for:
- **PR link** (GitHub URL like `https://github.com/org/repo/pull/123`) - if provided, use `gh pr view <url>` to get description
- **Branch name** - if no PR link, compare current branch to main
- If empty, compare current HEAD to main

## Phase 1: Gather Context

Before spawning reviewers, gather:

1. **Get the diff:**
   ```bash
   git diff main...HEAD
   ```
   Or if PR link provided:
   ```bash
   gh pr diff <url>
   ```

2. **Get PR description** (if PR link):
   ```bash
   gh pr view <url>
   ```

3. **Identify changed files:**
   ```bash
   git diff --name-only main...HEAD
   ```

Store this context - you'll pass it to each reviewer.

## Phase 2: Spawn Review Swarm

Spawn **4 agents in parallel** using the Task tool. Each gets the SAME prompt but will catch different things:

**Agents to spawn:** `opus`, `gemini`, `glm`

**Prompt for each reviewer:**

```
Use ultrathink. You are reviewing code written by other agents.

## Context
- PR/Branch: [branch name or PR link]
- PR Description: [if available]
- Changed files: [list]
- Diff: [the diff]

## Your Task

Analyze the problem being solved, the architecture, and design decisions made.

Review for:

### Bugs & Issues
- Any issues, bugs, errors, problems, inefficiencies, security problems, reliability issues
- Carefully diagnose underlying root causes using first-principle analysis

### Code Quality
- Single responsibility principle
- No enterprise-y bullshit
- Abstractions where appropriate, but keep them very focused
- Remember: every abstraction has a cognitive overhead cost and must pay for itself
- This doesn't mean removing *useful* abstractions, just focusing on removing layers of unnecessary indirection that provide no value
- Aim for simple, elegant code that a junior engineer could grasp

### AI Slop Detection
- Extra comments that a human wouldn't add or is inconsistent with the rest of the file
- Extra defensive checks or try/catch blocks that are abnormal for that area of the codebase (especially if called by trusted/validated codepaths)
- Casts to `any` to get around type issues
- Any other style inconsistent with the file
- Variables only used once right after declaration (prefer inlining the RHS)
- Object variables without type annotations

### Test Quality
- Bullshit or redundant tests that don't actually verify anything
- Tests that give false confidence

## Output Format

Write your review as markdown with clear sections. Be specific - cite file:line when pointing out issues. Prioritize your findings by severity.
```

**IMPORTANT:** Spawn all 4 agents in the SAME message (parallel tool calls).

## Phase 3: Collect Reviews

Wait for all 4 agents to complete. Store each review with the agent name.

If any agent fails or returns garbage, note it and continue with the others.

## Phase 4: Synthesize

Spawn a **single opus agent** to synthesize:

```
Use ultrathink. You are synthesizing code reviews from multiple agents.

## The Change
- PR/Branch: [branch name or PR link]
- PR Description: [if available]

## Reviews Received

### opus review:
[review content]

### gemini review:
[review content]

### glm review:
[review content]

## Your Task

Synthesize these reviews. Focus on:

1. **Strongly Agree (Fix These)**
   - Issues multiple reviewers caught
   - Clear bugs or security issues
   - Obvious improvements

2. **Agree With Caveats**
   - What do you agree with, but with nuance?
   - What are the caveats?

3. **Shouldn't Do**
   - Overly pedantic suggestions
   - Changes that would make things worse
   - Premature optimizations

4. **Overlap Analysis**
   - What did multiple reviewers catch?
   - What did each catch that others missed?
   - Which reviewer found the most important issues?

5. **Priority Order**
   - Recommended order for addressing feedback
   - What's blocking vs nice-to-have

## Output

Write to: reviews/[feature-name].md

Use the feature/branch name for the filename. If it's a PR, use the PR title slugified.
```

## Phase 5: Report

Tell the user:
1. Where the synthesized review was written
2. Quick summary of top findings
3. How many issues each agent found

## Error Handling

- If git diff fails, tell user and abort
- If PR link is invalid, tell user and abort
- If <2 agents return usable reviews, warn user but still synthesize what you have
- If synthesis agent fails, dump the raw reviews and ask user to review manually
