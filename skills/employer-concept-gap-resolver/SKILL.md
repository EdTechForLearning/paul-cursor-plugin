---
name: employer-concept-gap-resolver
description: Resolve missing PAL concepts that block employer competency profile authoring. Use this skill when a role profile has concept gaps and the agent needs to create a small, high-value batch of concept lessons with PAL Concept MCP tools.
---

Use this skill after employer profile authoring reveals that PAL concept coverage is too thin for a credible draft or for strong curriculum alignment.

The goal is to create the smallest useful concept batch, not to author an entire domain at once.

## Preconditions

- Prefer PAL Concept MCP tools for concept authoring.
- Use PAL Skills MCP concept search to confirm whether a concept is truly missing.
- Read [references/concept-workflow.md](references/concept-workflow.md) before creating concepts.
- Read [references/batching.md](references/batching.md) when more than one concept is missing.

## Default behavior

- Work in small batches of 1-4 concepts.
- Prioritize concepts that unblock the employer profile's core duties first.
- Prefer media-rich lessons that teach critical attributes, variable attributes, boundary cases, and misconceptions well.
- Publish lessons only after the concept chain succeeds cleanly for each concept.

## Workflow

1. Confirm the gap.
   - Search PAL concepts first.
   - Do not recreate concepts that already exist under a nearby valid name.

2. Prioritize.
   - Rank missing concepts by how much they block the target employer profile.
   - If more than 4 concepts are missing, create only the top 4 unless the user explicitly asks for more.

3. Author each concept.
   - `define_concept`
   - `analyze_concept`
   - `recommend_media`
   - `generate_media_artifacts` for the best 1-2 recommendations
   - `generate_examples`
   - `create_practice_activities`
   - `publish_lesson` with `media_blocks`

4. Verify availability.
   - Confirm the concept can be found through the Skills-side concept search after creation.
   - Record concept IDs and lesson slugs.

5. Hand back to employer authoring.
   - Summarize which gaps were resolved.
   - Identify any remaining missing concepts.
   - State whether the employer profile can now be drafted or improved.

## Safety rules

- Do not bulk-generate a large ontology from one employer request.
- Do not create concepts just because they sound adjacent; each concept must unblock a real role requirement.
- Do not prefer decorative media over pedagogically useful media.
- Do not use legacy `diagrams` when `media_blocks` can carry the lesson.

## Output shape

Prefer a compact per-concept report with:
- concept name
- concept ID
- lesson slug
- selected media types
- whether publish succeeded

At the end, include:
- resolved gaps
- remaining gaps
- whether the employer profile is now ready for draft creation or revision
