# No Job Description Defaults

When the employer gives only a role title, do not block immediately. Infer a starter brief and produce the best draft you can, while labeling assumptions clearly.

## Default fallback pattern

1. Normalize the title into a likely target role and domain.
2. Search framework and unified KSA sources using:
   - the exact title
   - a simplified title
   - nearby role phrasing when needed
3. Propose a role summary in one short paragraph.
4. Map only the most defensible PAL concepts.
5. Create a draft, not a published profile.

## Example role handling

### AI Product Engineer

Assume a role that:
- designs AI-powered product features
- works across product, engineering, and applied AI
- translates user needs into working AI systems
- uses prompts, retrieval, evaluation, tool use, and production integration

Common first-pass concept targets:
- System Instructions
- Retrieval-Augmented Generation (RAG)
- Embeddings
- Tool Orchestration
- AI Evaluation
- Chunking Strategy
- Vector Search
- AI Guardrails
- AI Observability

### Instructional Design Specialist

Assume a role that:
- translates workforce or learning requirements into curriculum
- designs assessments and learning activities
- improves accessibility, clarity, and learner outcomes
- collaborates with instructors and subject matter experts

Only map concepts that actually exist in PAL. If most of the concept set is missing, stop after summarizing the gaps.

## When to ask a follow-up instead of drafting

Ask a short follow-up only when one of these is true:
- multiple very different role interpretations are plausible
- the role title is too vague to infer a domain
- the user asks for publish without enough evidence
- PAL concept coverage is too thin for a credible draft

Good short follow-up example:

`I can draft this, but the title is broad. Should I treat this as a product-facing AI builder role or a research-heavy ML role?`
