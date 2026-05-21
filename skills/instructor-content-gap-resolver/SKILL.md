---
name: instructor-content-gap-resolver
description: Resolve missing tutorials and concept lessons that block an instructor curriculum plan. Use this skill when the curriculum draft is sound but PAL lacks the content artifacts needed to teach the pathway.
---

Use this skill after curriculum planning identifies the smallest set of missing learning artifacts needed to make a pathway credible.

The goal is to fill only the highest-value content gaps, not to author an entire course in one pass.

## Preconditions

- Prefer PAL Concept MCP tools for concept lessons and tutorial generation.
- Use PAL Skills MCP or existing coverage context to confirm which gaps matter most.
- Read [references/content-workflow.md](references/content-workflow.md) before generating artifacts.
- Read [references/batching.md](references/batching.md) when more than one artifact is missing.

## Default behavior

- Work in small batches of 1-4 artifacts.
- Prefer the smallest set of lessons/tutorials that materially improves employer-profile coverage.
- Create media-rich concept lessons when concept understanding is the real blocker.
- Create tutorials when the missing gap is integration, workflow, or applied performance.

## Workflow

1. Confirm the missing artifacts.
   - Separate missing concepts from missing tutorials.
   - Do not treat an artifact as reusable unless its business and technology
     context are both closely aligned to the target pathway.
   - If the concept is present but the context is wrong, treat it as partial or
     missing and generate the role-aligned artifact.

2. Prioritize.
   - Resolve blockers to core required concepts first.
   - Favor artifacts that unlock multiple coverage gaps.

3. Author the right artifact type.
   - For concept gaps: run the concept lesson chain
   - For workflow or integration gaps: use `generate_sprint_tutorial`
   - Use `media_blocks` for concept lessons when applicable

4. Verify.
   - Record concept IDs, lesson slugs, and tutorial slugs
   - Confirm the new artifacts are discoverable and usable for the curriculum plan

5. Hand back.
   - Summarize resolved and remaining gaps
   - State whether the curriculum draft is now ready for review or publish

## Safety rules

- Do not create more than 4 artifacts at once unless the user explicitly asks.
- Do not generate content just because it is adjacent; it must remove a real coverage blocker.
- Prefer pedagogically useful media over decorative output.
- If the tool chain breaks, stop the affected artifact and continue only when the rest are still worthwhile.

## Output shape

Prefer a compact per-artifact report with:
- artifact type
- title
- concept ID or tutorial slug
- media types if applicable
- publish/create result

At the end, include:
- resolved content gaps
- remaining gaps
- whether the curriculum workflow is now unblocked
