# Tutorial Planning Heuristics

## Structure

- Prefer a sequence that moves from foundations to integration to production use.
- Avoid one tutorial per tiny concept unless the concept is unusually deep or fragile.
- Favor teachable clusters over exhaustive lists.

## Checkpoint depth

- Use lighter checkpoint depth for recognition-level concepts.
- Use medium depth for explanation-level concepts.
- Use deeper checkpoints for application-level concepts tied to real work.

## Reuse rules

- Reuse existing concept lessons and tutorials only when they already align
  closely on both:
  - business context (industry, user, workflow, product surface)
  - technology context (frameworks, backend style, deployment model, data stack)
- If an artifact covers only part of a required concept, mark it as partial instead of claiming full coverage.
- If the concept is correct but the scenario or stack is wrong, prefer `partial`
  or `missing` over `reuse`.

## Good stopping points

Stop planning and escalate to content-gap resolution when:
- two or more core tutorials have no credible PAL content yet
- core required concepts are still missing from PAL
- the pathway would otherwise overstate readiness
