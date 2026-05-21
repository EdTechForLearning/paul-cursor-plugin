# Employer Profile Authoring Workflow

Use PAL Skills MCP tools in this order when available:

1. `list_ksa_sources`
   Use once per session if source readiness is uncertain.

2. Discovery
   - If the user supplied a job description: `parse_job_description`
   - Then enrich with `search_framework_skills` and `search_ksa_unified`
   - If there is no job description, skip parsing and start with framework and unified skill search using the role title.

3. Concept mapping
   - Use `search_concepts` to find PAL concepts for the role's strongest KSAs.
   - Favor concepts already taught or already planned in PAL over speculative new concepts.

4. Draft profile creation
   - Use `create_competency_profile`
   - Default to a draft profile
   - Requirement shape:
     - `concept_id`
     - `concept_name`
     - `target_level`
     - optional `priority`
     - optional `rationale`

5. Post-create evaluation
   - Use `get_profile_insights`
   - Summarize curriculum alignment, learner readiness, and concept gaps

6. Publication
   - Use `publish_competency_profile` only when the user explicitly asks to publish or confirms a draft review

## Requirement heuristics

- Start with 5-10 concept requirements for a first-pass profile.
- Use `required` for concepts that are central to doing the job.
- Use `preferred` for useful but non-core concepts.
- Use `recognition` when the role needs identification only.
- Use `explanation` when the role needs conceptual fluency.
- Use `application` when the role must perform the concept in real work.

## Good failure behavior

- If concept search is sparse, create a partial draft only if it still represents the role honestly.
- If fewer than 3 credible concepts can be mapped, stop and report concept gaps instead of creating a low-trust profile.
- If the profile is created from inferred assumptions instead of employer-provided text, say so explicitly in the summary.
