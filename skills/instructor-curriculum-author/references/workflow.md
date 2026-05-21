# Instructor Curriculum Authoring Workflow

Use this when the starting point is a published employer profile and the goal is to draft an instructor-ready learning pathway.

## Recommended order

1. Identify the target profile
   - Prefer a known `profile_id`
   - If missing, infer from the role title and choose the most relevant published profile

2. Load alignment context
   - Use `get_profile_insights` when available
   - Use curriculum coverage and closed-loop context from the PAL UI or existing read models when available

3. Build the pathway
   - Start with required concepts
   - Group related concepts into teachable tutorial units
   - Sequence from foundational to applied work
   - Keep the first draft to roughly 6-10 tutorials for a full pathway

4. Mark content status
   - already covered
   - partially covered
   - missing and needs authoring
   - only mark `already covered` when both the business domain and technology
     stack are closely aligned to the target pathway

5. Hand off
   - If content is missing, use `instructor-content-gap-resolver`
   - If the plan is ready to go live, use `instructor-curriculum-publisher`

## Good first-pass deliverable

For each tutorial:
- title
- core concepts
- expected checkpoint depth
- whether it can reuse existing PAL artifacts
- what still needs to be authored

Reuse standard:
- `reuse` only when the artifact teaches the concept in a very similar business
  situation and technical ecosystem
- `partial reuse` when the concept is right but the business example, product
  surface, or stack is meaningfully different
- `missing` when reusing the artifact would mislead the learner about the role
