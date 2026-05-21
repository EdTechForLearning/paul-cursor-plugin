---
name: employer-profile-publisher
description: Review, assess, and publish an employer competency profile after draft creation. Use this skill when the user asks to publish a role profile, approve a draft, or check whether an employer profile is ready to go live.
---

Use this skill after a competency profile already exists and the user wants a safe, review-oriented publish workflow instead of a raw publish command.

The goal is to make publication feel lightweight for the employer while still checking the important things first.

## Preconditions

- Prefer PAL Skills MCP tools when available.
- Read [references/publish-workflow.md](references/publish-workflow.md) before publishing.
- If the draft has obvious concept gaps or weak coverage, also read [references/readiness-checks.md](references/readiness-checks.md).

## Default behavior

- Treat publish as a review step, not just a status flip.
- Confirm the profile exists and summarize what will be published.
- Run profile insights before publishing when available.
- Publish only if the user explicitly asks to publish or clearly approves the draft.
- Keep the user-facing response concise: readiness, top risks, publish result, and next action.

## Workflow

1. Confirm the target profile.
   - Use the provided `profile_id` when available.
   - If the user names a role instead of a profile ID, locate the current matching draft or most recent profile and say which one you chose.

2. Assess readiness.
   - Review the role summary, top required concepts, and profile status.
   - Run profile insights when available.
   - Note low curriculum coverage, missing concepts, or thin requirement sets without treating them as automatic blockers.

3. Decide whether to publish now.
   - If the user explicitly asked to publish, publish unless the profile is clearly misleading or malformed.
   - If the user asked whether it is ready, summarize readiness first and do not publish until they confirm.

4. Publish and verify.
   - Use `publish_competency_profile`
   - Re-run or restate the most relevant insight summary after publishing when helpful.
   - Report the final status, profile ID, and any meaningful post-publish caveats.

## Safety rules

- Never publish a profile that does not exist.
- Never claim the profile is high-quality if insights show major gaps; publish can still happen, but the caveats must be explicit.
- Do not invent coverage or learner readiness numbers.
- Do not treat low coverage as a hard block unless the user asked for a strict readiness gate.

## Output shape

Prefer a compact summary with:
- role title
- profile ID
- draft or published status
- top required concepts
- coverage/readiness snapshot when available
- publish result
- next recommendation

If you decide not to publish yet, return:
- why it is not ready enough
- the highest-priority fixes
- whether concept-gap resolution is the right next step
