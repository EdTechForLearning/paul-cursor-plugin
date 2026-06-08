---
name: instructor-curriculum-workflow
description: START HERE to build a course from a published employer profile. Orchestrates the full instructor curriculum sequence in the correct, gated order — Scope → Author → Resolve gaps → Publish — routing to the right sibling skill at each step. Use this skill when the instructor says "build a course/curriculum from this profile", asks where to begin, or is unsure which curriculum skill to run next.
---

Use this skill as the **entry point and traffic controller** for turning a published employer competency profile into a teachable course. It does not author content itself — it keeps the four-step sequence on the rails by running each step in order, confirming its exit criteria, and routing to the matching sibling skill.

Reach for this skill when the instructor:

- *"Build me a course / curriculum from the AI Product Engineer profile."*
- *"Where do I start with this profile?"*
- *"What's the next step now that I've scoped the plan?"*
- gives a one-line request that implies the whole pipeline, not a single step.

If the instructor is clearly already at one specific step (e.g. "publish my pilot curriculum"), you may route straight to that step's skill — but first confirm the upstream artifact it depends on exists.

## The sequence (always this order)

| Step | Skill | Produces | Depends on |
|------|-------|----------|------------|
| 1. Scope | `instructor-curriculum-scoper` | a saved `curriculum_plan` (plan_id) | a **published** employer profile |
| 2. Author | `instructor-curriculum-author` | a draft tutorial pathway + list of missing artifacts | a plan_id |
| 3. Resolve gaps | `instructor-content-gap-resolver` | the missing tutorials / concept lessons (small batches) | a drafted pathway with identified gaps |
| 4. Publish | `instructor-curriculum-publisher` | a published pilot (+ optional Canvas sync) | reviewed, gap-filled content |

Never skip ahead. If the instructor jumps in mid-stream, confirm the upstream artifact exists, then continue from the correct step.

## Precondition — a published employer profile

Every course is built toward a **published** employer competency profile. Before step 1:

- Ask for a `profile_id`, or a role title to look up.
- Use Skills MCP `get_profile_insights` to confirm the profile is published and see current curriculum coverage.
- If no published profile exists, stop and route the instructor to the employer authoring flow (`employer-profile-author` → `employer-profile-publisher`, or the `employer_profile_interview` MCP prompt). Do not invent a profile.

## Workflow

1. **Orient.** Briefly list the four steps, then ask where the instructor is:
   *"Are we starting fresh from a published profile (step 1 — scoping), or do you already have a saved curriculum plan and want to author tutorials (step 2)?"*

2. **Route to the matching step's skill** and let it run its own interview/workflow.

3. **Gate between steps.** When a step finishes, confirm its exit criteria before advancing, and tell the instructor what comes next:
   - After **Scope**: a plan_id and coverage_percent exist → "Plan saved (plan_id={id}, {coverage}% coverage). Next is authoring the pathway — continue?" → `instructor-curriculum-author`.
   - After **Author**: a draft pathway + explicit missing-artifact list exist → if gaps remain, go to `instructor-content-gap-resolver`; if the pathway is already credible and they want to go live, go to `instructor-curriculum-publisher`.
   - After **Resolve gaps**: a per-artifact report + resolved/remaining gaps exist → loop back for another small batch if high-value gaps remain, else go to `instructor-curriculum-publisher`.
   - After **Publish**: a summary of what went live + remaining gaps + whether Canvas sync is a separate follow-up.

4. **Stay conversational.** One step at a time. Never silently chain all four — confirm with the instructor between steps.

## Safety rules

- Respect every gate: a published profile before scoping, instructor confirmation before persisting a plan, small content batches (default 2, max 4) before bulk generation, and a readiness review before publish.
- Quote real numbers from tool outputs ("38% coverage of 24 required concepts"), not vague summaries.
- Never invent `concept_id`s, `plan_id`s, or slugs — only use IDs returned by tools.
- Never claim full role coverage unless the evidence supports it. A partial pilot is a success when that is what the instructor asked for.

## Output shape

At each hand-off, give a compact status the instructor can act on:
- current step and its result (plan_id / pathway size / resolved gaps / published scope)
- the single next step (the sibling skill to run)
- the biggest remaining gap or caveat

## Note for MCP-only clients

In MCP clients that surface server prompts instead of skills, the equivalent entry point is the `instructor_curriculum_workflow` prompt on concept-mcp-server, which embeds these same steps as tool sequences.
