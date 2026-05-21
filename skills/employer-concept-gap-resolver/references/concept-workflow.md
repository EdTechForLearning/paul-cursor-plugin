# Employer Concept Gap Resolution Workflow

Use this when employer-side concept mapping fails because key PAL concepts are missing.

## Primary tool chain

For each missing concept:

1. `define_concept`
2. `analyze_concept`
3. `recommend_media`
4. `generate_media_artifacts`
5. `generate_examples`
6. `create_practice_activities`
7. `publish_lesson`

Then verify with Skills-side concept discovery:

8. `search_concepts` from PAL Skills MCP

## Selection heuristics

- Prefer concepts that directly support the role's highest-value duties.
- Favor concepts that can anchor both competency profiles and curriculum planning.
- Avoid over-fragmenting one role duty into many tiny concepts unless the current concept vocabulary already works that way.

## Media heuristics

- Use structured media when the concept depends on explicit comparison or discrimination.
- Use diagrams or flows when the concept depends on process or architecture.
- Use generated images only when they add real conceptual clarity or memorable synthesis.
- Prefer the best 1-2 media blocks over a crowded lesson.

## Verification standard

A concept is not fully resolved until:
- it has a stable `concept_id`
- its lesson is published successfully
- Skills-side `search_concepts` can find it by a reasonable query

If the concept exists in PAL Concept MCP but is not yet discoverable through Skills-side search, report that explicitly before continuing.
