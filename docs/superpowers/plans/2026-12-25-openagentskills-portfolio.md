# OpenAgentSkills Portfolio Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Feature OpenAgentSkills as an original portfolio project and add AI/agent engineering capabilities to the Skills section.

**Architecture:** Extend the existing portfolio data only. The current Projects and Skills components already render project links, contribution lists, technology tags, grouped skills, and optional-data-safe layouts.

**Tech Stack:** Angular 22, TypeScript, Jasmine/Vitest through the existing Angular test setup.

**Spec:** `docs/superpowers/specs/2026-12-25-openagentskills-portfolio-design.md`

## Global Constraints

- Copy the product and performance claims only as stated in the repository README.
- Keep all skill entries without invented proficiency levels.
- Use the existing `Project` and `SkillGroup` data structures.
- Do not redesign or otherwise modify the Projects and Skills components.

## Review Focus

- The project must remain first in the Projects section so it is genuinely featured.
- The GitHub link must be valid, external, and non-forced into unsafe URL handling.
- The evidence claim must remain qualified as synthetic-case expectations, not a general product benchmark.
- Existing project and skill ordering should not be changed beyond the new leading insertions.
- The additions must not invent skill proficiency levels.

---

### Task 1: Protect the New Portfolio Content

**Files:**
- Modify: `src/app/core/services/portfolio-data.service.spec.ts`
- Test: `src/app/core/services/portfolio-data.service.spec.ts`

**Interfaces:**
- Consumes: `PortfolioDataService.content`
- Produces: regression expectations for the OpenAgentSkills project and AI skill group

- [ ] **Step 1: Add a failing project-content test**

Add a test named `features OpenAgentSkills as a linked open-source project` that finds
the first project in `service.content.projects`, expects its title to be
`OpenAgentSkills`, expects its URL to be the repository URL, expects its
technologies to contain `Agent Skills`, and expects its contributions to include
the qualified `41 synthetic cases` claim.

- [ ] **Step 2: Add a failing skills-content test**

Add a test named `includes AI and agent engineering skills without proficiency levels`
that finds the `AI & Agent Engineering` skill group, expects its names to be
`Agent Skills`, `GitHub Copilot`, `AI Workflows`, and `Prompt Engineering`, and
expects every entry to have `proficiency` undefined.

- [ ] **Step 3: Run the focused service tests to verify they fail**

Run: `npm test -- --run src/app/core/services/portfolio-data.service.spec.ts`
Expected: FAIL because the project and skill group do not yet exist.

### Task 2: Add the OpenAgentSkills Content

**Files:**
- Modify: `src/app/core/data/portfolio.data.ts`
- Test: `src/app/core/services/portfolio-data.service.spec.ts`

**Interfaces:**
- Consumes: existing `PortfolioContent`, `Project`, and `SkillGroup` shapes
- Produces: one leading OpenAgentSkills project and one AI/agent skill group

- [ ] **Step 1: Add the AI skill group before the Tools group**

Add the `AI & Agent Engineering` group and exactly four skills fixed by the spec.

- [ ] **Step 2: Add OpenAgentSkills as the first project**

Add the project with the approved description, contributions, technologies, and
GitHub URL from the spec.

- [ ] **Step 3: Run the focused service tests to verify they pass**

Run: `npm test -- --run src/app/core/services/portfolio-data.service.spec.ts`
Expected: PASS with all service data assertions passing.

- [ ] **Step 4: Run the full test suite**

Run: `npm test -- --run`
Expected: PASS with no regressions.

- [ ] **Step 5: Build the production application**

Run: `npm run build`
Expected: PASS with a successful Angular production build.
