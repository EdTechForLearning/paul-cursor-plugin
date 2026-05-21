---
name: employer-profile-author
description: Create or refine an employer competency profile from a role title and optional job description. Use this skill when the user asks to create a job profile, competency profile, or employer-facing role requirements with PAL Skills MCP tools.
---

Use this skill when the user wants a short natural-language request like `Create a job profile for an AI Product Engineer` to expand into a full employer authoring workflow.

The goal is to hide orchestration complexity from the employer while preserving good defaults, provenance, and draft-first safety.

## Preconditions

- Prefer PAL Skills MCP tools when available.
- Read [references/mcp-workflow.md](references/mcp-workflow.md) before authoring a profile.
- If the user gives only a role title or a very thin description, also read [references/no-jd-defaults.md](references/no-jd-defaults.md).

## Default behavior

- Treat the request as `create a draft competency profile` unless the user explicitly asks to publish.
- Reuse existing PAL concepts whenever possible.
- Return assumptions clearly when the user did not provide a job description.
- Keep the user-facing response short: role summary, requirement count, missing concepts if any, and the next action.

## Workflow

1. Normalize the request.
   Capture `role_title`, `target_role`, `domain`, and any provided job description text.

2. Build evidence for the role.
   - If a job description is provided, parse it first.
   - If not, infer a starter role brief from the title, then search framework and unified KSA sources for that role.

3. Map KSAs to PAL concepts.
   - Search existing PAL concepts before inventing anything.
   - Aim for 5-10 requirements for a first-pass employer profile.
   - Include a mix of `required` and `preferred` only when the distinction is meaningful.
   - Use `recognition`, `explanation`, and `application` intentionally; do not default everything to `application`.

4. Decide whether the profile is strong enough to create.
   - If at least 3 strong PAL concepts exist and they cover the role's core duties, create a draft profile.
   - If core duties are missing because PAL concepts do not exist yet, create the best draft you can only when it is still useful and explicitly flag the concept gaps.
   - If concept coverage is too thin to produce a credible draft, stop and report the missing concepts instead of fabricating IDs.

5. Create and assess.
   - Create the competency profile as a draft.
   - Run profile insights after creation when the tool is available.
   - Publish only if the user explicitly asks for publish or confirms after review.

## Safety rules

- Never fabricate `concept_id` values.
- Never auto-publish from a vague one-line request.
- Do not pretend the role brief is employer-provided when it was inferred by the agent.
- If the available concepts are clearly insufficient, say so plainly.

## Output shape

Prefer a compact summary with:
- role title
- draft or published status
- top required concepts
- key assumptions
- concept gaps, if any
- profile ID when created

If the workflow stops before creation, return:
- inferred role summary
- strongest matching framework/skill areas
- missing PAL concepts blocking a credible draft
