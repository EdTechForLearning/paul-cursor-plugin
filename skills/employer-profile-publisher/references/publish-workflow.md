# Employer Profile Publish Workflow

Use PAL Skills MCP tools in this order when available:

1. Identify the target profile
   - Prefer an explicit `profile_id`
   - If missing, infer from role title and choose the most relevant recent profile

2. Inspect readiness
   - Use `get_profile_insights`
   - Summarize:
     - curriculum alignment
     - learner readiness
     - top concept gaps

3. Publish when appropriate
   - Use `publish_competency_profile`
   - Treat this as the canonical publish action

## Publish defaults

- If the user says `publish this`, publish after a brief readiness summary.
- If the user says `is this ready to publish?`, do not publish yet.
- If there is no profile ID and multiple plausible profiles match, ask one short clarifying question instead of guessing.

## Good publish summary

Include:
- profile ID
- resulting status
- 3-5 top required concepts
- one sentence on coverage/readiness
- one sentence on the biggest remaining gap
