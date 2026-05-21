---
name: instructor-curriculum-author
description: Create or refine an instructor-facing curriculum plan from a published employer profile. Use this skill when the user asks to build curriculum, tutorial plans, or concept lesson coverage for a role profile.
---

Use this skill when the instructor wants a short natural-language request like `Build curriculum for the AI Product Engineer profile` to expand into a curriculum-planning workflow.

The goal is to turn a published employer profile into a credible draft learning pathway without making the instructor spell out the MCP sequence.

## Preconditions

- Prefer PAL Skills MCP tools for profile understanding and gap analysis.
- Prefer PAL Concept MCP tools for concept and tutorial authoring steps.
- Read [references/workflow.md](references/workflow.md) before creating a plan.
- Read [references/planning-heuristics.md](references/planning-heuristics.md) when sequencing tutorials or checkpoints.

## Default behavior

- Treat the request as `create a draft curriculum plan` unless the user explicitly asks to publish or sync externally.
- Start from a published employer profile whenever possible.
- Reuse existing PAL concepts, lessons, and tutorials only when business context and technology context are both closely aligned.
- Keep the user-facing response short: pathway summary, coverage status, missing artifacts, and next action.

## Workflow

1. Confirm the target profile.
   - Prefer an explicit `profile_id`.
   - If the user gives only a role title, locate the most relevant published profile and say which one you chose.

2. Understand the role requirements.
   - Use profile insights and coverage context when available.
   - Identify required concepts, preferred concepts, and the highest-priority concept gaps.

3. Build the curriculum draft.
   - Propose a 6-10 tutorial sequence for a full pathway, or a smaller sequence if the user asked for a pilot.
   - Map each tutorial to the target profile concepts it should cover.
   - Identify which parts can reuse existing lessons/tutorials and which parts require new authoring.
   - Treat artifacts with mismatched business domain, product surface, or tech stack as `partial` or `missing`, not `reuse`.

4. Decide whether the plan is strong enough to hand off.
   - If the pathway can be expressed credibly from existing concepts and a small number of missing artifacts, return a draft plan.
   - If concept or tutorial coverage is too sparse, stop and report the missing artifacts instead of pretending the curriculum is ready.

5. Hand off cleanly.
   - If missing artifacts are the blocker, recommend `instructor-content-gap-resolver`.
   - If the plan is ready and the user asks to go live, recommend `instructor-curriculum-publisher`.

## Safety rules

- Never claim curriculum coverage that you did not verify.
- Never pretend an employer profile is complete if major required concepts are missing.
- Do not generate a giant curriculum by default from a one-line request.
- Keep the first pass coherent and teachable; more coverage is not always better.

## Output shape

Prefer a compact summary with:
- target role
- profile ID
- draft pathway size
- top covered concepts
- missing concepts or tutorials
- next recommendation
