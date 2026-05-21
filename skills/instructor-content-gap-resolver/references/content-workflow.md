# Instructor Content Gap Resolution Workflow

Use this when the curriculum plan is credible but the platform lacks the artifacts needed to support it.

## Concept lesson path

For missing concepts:

1. `define_concept`
2. `analyze_concept`
3. `recommend_media`
4. `generate_media_artifacts`
5. `generate_examples`
6. `create_practice_activities`
7. `publish_lesson`

## Tutorial path

For missing applied workflow/tutorial artifacts:

1. identify the tutorial title and role context
2. `generate_sprint_tutorial`
3. verify the generated tutorial is discoverable and aligned to the pathway

This includes business-process scoping tutorials when the blocker is not code
syntax but translating stakeholder needs into software-ready work. Examples:

- turning a business workflow into forms, dashboards, approvals, and states
- clarifying success criteria with non-technical stakeholders
- deciding what belongs in frontend, backend, database, and manual process
- converting the scoped workflow into implementation-ready tasks

## Selection rule

- Use a concept lesson when the blocker is understanding a concept well enough.
- Use a tutorial when the blocker is applying several concepts together in a workflow or product task.
- Use a tutorial when the blocker is stakeholder-to-solution translation or
  business-process scoping, even if little code is produced in the first pass.

## Verification standard

An artifact is resolved only when:
- it was created successfully
- it is discoverable by the appropriate PAL search or listing path
- it clearly improves the curriculum plan's coverage story
- it is role-aligned enough that future planners can mark it as `reuse`
  without hand-waving over business or technology mismatches
