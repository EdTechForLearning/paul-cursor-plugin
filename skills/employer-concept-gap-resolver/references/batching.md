# Small-Batch Rules

Employer concept-gap resolution should stay small and deliberate.

## Default batch size

- Default: 1-4 concepts
- Preferred first pass: 2 concepts
- Only exceed 4 if the user explicitly asks for a larger batch

## Prioritization order

1. Concepts that block profile creation entirely
2. Concepts that block the role's most central duties
3. Concepts that unlock multiple nearby requirements
4. Concepts that improve curriculum alignment but are not core blockers

## Good stopping points

Stop after a batch when:
- the employer profile can now be drafted credibly
- the highest-priority missing concepts are resolved
- a schema or publish issue appears that should be fixed before spending more tokens

## Example: AI Product Engineer

Good batches:
- `Chunking Strategy`, `Vector Search`
- `AI Guardrails`, `AI Observability`

Less urgent until later:
- broad supporting concepts that do not materially change the role profile yet

## Reporting

After each batch, say:
- which concepts were created
- which concepts remain
- whether the employer workflow is now unblocked
