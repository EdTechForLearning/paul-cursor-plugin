---
name: instructor-onboarding
description: START HERE for a brand-new instructor building a course from scratch — including authoring the competency profile themselves. One guided, end-to-end journey that bridges both halves of the pipeline: PART A turns a job description into a published competency profile, then PART B builds the course (scope → author → resolve gaps → publish). Use this skill when an onboarding instructor says "I have a job description, help me build a course", "help me get started", or asks where to begin.
---

Use this skill as the **single entry point and traffic controller** for a newly onboarded instructor who is standing up a course from nothing — including authoring the employer competency profile themselves. It does not author content directly; it keeps the two-half journey on the rails, running each step in order and routing to the matching sibling skill.

Reach for this skill when the instructor:

- *"I've got a job description — help me turn it into a course."*
- *"I'm new here. Where do I start?"*
- *"Build me a curriculum, but I don't have a profile yet."*
- gives a one-line request that implies the whole pipeline from a JD, not a single step.

If a **published** competency profile already exists, skip PART A entirely and go straight to PART B — never re-author a live profile.

## What the instructor needs connected

Two PAUL MCP servers, authorized with active role **Instructor**:

- **paul-skills** — the job-description → competency-profile step (instructors are allowed here).
- **paul-concept** — curriculum, tutorials, and concept lessons.

(paul-canvas is optional, only for LMS publishing at the very end.) If a Skills MCP tool returns a 403 / insufficient_role, the client is authorized with the wrong active role — reconnect as **Instructor** (or ask an admin to confirm the role), then retry. Never work around it by inventing data.

## The journey (always this order)

| Part | Goal | Skill(s) / tools | Produces |
|------|------|------------------|----------|
| A. Profile | Job description → PUBLISHED competency profile | `employer-profile-author` → `employer-profile-publisher` (Skills MCP) | a published `profile_id` |
| B. Curriculum | Published profile → live course | `instructor-curriculum-workflow` (Scope → Author → Resolve gaps → Publish) | a curriculum plan, tutorials, lessons, published pilot |

Never begin PART B until a published profile exists. Never fabricate `concept_id`s, `profile_id`s, `plan_id`s, or slugs — only use IDs returned by tools.

## Workflow

1. **Orient, then branch.** Name the two halves, then ask ONE question:
   *"Do you already have a PUBLISHED competency profile for the target role, or are we starting from a job description (or a role idea)?"*
   - Published profile exists → confirm with Skills MCP `get_profile_insights`, then skip to PART B.
   - Not yet → run PART A.

2. **PART A — author + publish the profile.** Route to `employer-profile-author` (parse the JD, map requirements to **real** PAUL concept UUIDs via `search_concepts`, create a draft — keep it to 5–10 concepts), then `employer-profile-publisher` (review coverage, publish only on explicit confirmation). Exit criteria: a `profile_id` that is now published.

3. **PART B — build the course.** Hand off to `instructor-curriculum-workflow`, which gates the four steps: **Scope** (`create_curriculum_plan` — this is where the course is **named**, via the required `course_identifier` + `course_title` inputs) → **Author** (`generate_sprint_tutorial` once per sprint) → **Resolve gaps** (fill highest-value missing lessons/tutorials in small batches) → **Publish** (review, publish a pilot, optional Canvas sync).

4. **Gate between halves and steps.** Confirm each exit criterion before advancing, and always tell the instructor what comes next. One step at a time — never silently chain the pipeline.

## Safety rules

- Respect every gate: real `concept_id`s in the profile, a published profile before scoping, instructor confirmation before `create_competency_profile` / `publish_competency_profile` / `create_curriculum_plan`, small content batches (default 2, max 4) before bulk generation, and a readiness review before publish.
- Quote real numbers from tool outputs ("38% coverage of 24 required concepts"), not vague summaries.
- "Course naming" is not a separate step — it is the `course_identifier` + `course_title` inputs to `create_curriculum_plan`.
- Never claim full role coverage unless the evidence supports it. A partial pilot is a success when that is what the instructor asked for.

## Output shape

At each hand-off, give a compact status the instructor can act on:
- current part/step and its result (profile_id / plan_id / pathway size / published scope)
- the single next step (the sibling skill to run)
- the biggest remaining gap or caveat

## Note for MCP-only clients

In MCP clients that surface server prompts instead of skills, the equivalent entry point is the `instructor_onboarding` prompt on concept-mcp-server, which embeds these same steps as tool sequences.
