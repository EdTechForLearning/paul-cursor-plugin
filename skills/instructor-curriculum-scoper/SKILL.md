---
name: instructor-curriculum-scoper
description: Scope a broad employer competency profile into a single, time-bounded course (e.g., 16-week semester with 7 sprints of 2 weeks). Use this skill BEFORE instructor-curriculum-author whenever the target profile is a "kitchen sink" job description or the instructor has explicit constraints (semester length, sprint cadence, technology focus, learner level). Output: a saved curriculum_plan whose plan_id is the canonical input to downstream tutorial authoring and Canvas course creation.
---

Use this skill when the instructor wants to teach a course aligned to an employer profile but the profile is too broad for a single course. Typical signals:

- *"Build me a course from the Full Stack Developer profile."*
- *"How do I fit this profile into a 16-week semester?"*
- *"This profile has 40+ concepts — what subset should the first course cover?"*
- *"I want a frontend-only slice of this profile."*
- *"7 sprints of 2 weeks, learner level beginner, mostly React + TypeScript."*

If the instructor already has a `curriculum_plan_id` and just wants to draft tutorials, route to `instructor-curriculum-author` instead.

## Goal

Produce one persisted **curriculum_plan** row by walking the instructor through a 6-phase scoping interview. The plan captures:

- Which slice of the profile this course covers (concept subset + computed coverage_percent)
- The course's sprint structure (total_weeks, sprint_count, sprint_duration_weeks, buffer_weeks, hours_per_week)
- Pedagogical defaults that downstream tutorials inherit (learner_level, artifact_expectations_default, technology_stack)
- A sprint map with themes, concept assignments, and client stories

Never produce a course that pretends to cover an entire kitchen-sink profile. Propose splits.

## Workflow

Invoke the **instructor_curriculum_scoping** MCP prompt from concept-mcp-server. It runs a 6-phase conversation:

1. **Profile selection & reality check** — call `get_profile_insights` (Skills MCP) and `analyze_profile_for_scoping` (Concept MCP) to surface concept count, technology clusters, and total estimated teaching hours.
2. **Course constraints** — total_weeks, sprint_duration_weeks, buffer_weeks, hours_per_week, learner_level, artifact_expectations_default.
3. **Technology & track selection** — pick 1-3 clusters that travel together; capture optional `technology_context`.
4. **Concept subset refinement** — call `propose_course_split`; iterate as the instructor pins/drops concepts. Surface coverage_warning conversationally.
5. **Sprint map draft** — propose `sprint_map` entries (sprint_number, theme, concept_ids, client_story, optional artifact_type). Confirm with the instructor.
6. **Persist & hand off** — call `create_curriculum_plan`. Return the plan_id and route to `instructor-curriculum-author` for tutorial drafting.

## Coverage guardrails

- The tool computes coverage_percent against the parent profile's **required** concepts.
- **Soft warning** at `<15%` (too thin) or `>50%` (overscoped). Surface conversationally — the instructor can override.
- Warnings are stored in `curriculum_plans.coverage_warning` for downstream reporting.

## Safety rules

- Never invent concept_ids. Only use IDs returned by `analyze_profile_for_scoping` or `propose_course_split`.
- Never call `create_curriculum_plan` until the instructor has explicitly confirmed the sprint map.
- Quote actual numbers from tool outputs ("38% coverage of 24 required concepts"), not vague summaries.
- If the instructor pushes for one course covering most of a kitchen-sink profile, restate the soft warning and offer to split — but never block them.

## Output shape

Conclude with a compact summary the instructor can act on:
- plan_id and course_identifier
- coverage_percent and any warning
- the next step (typically `instructor-curriculum-author` with the new plan_id)

## Example handoffs

- *"Plan saved (plan_id=abc123, course_identifier=FSDEV-FRONTEND-2027SP, 38% coverage). Run `instructor-curriculum-author` with plan_id=abc123 to draft sprint 1's tutorial."*
- *"Coverage is at 8% — that's below the 15% soft floor. Want to add the AI Agents cluster, or pin a few more concepts before we save?"*
