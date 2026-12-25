# OpenAgentSkills Portfolio Design

## Intent

Present the `developer-productivity-skills` repository as both a significant
open-source project and evidence of AI/agent engineering capability.

## Goals

- Feature OpenAgentSkills prominently in the Projects section.
- Link the project directly to its GitHub repository.
- Add relevant AI skill capabilities to the Skills section.
- Preserve the existing data-driven rendering and honest, proficiency-free skill presentation.

## Non-goals

- Do not redesign the Projects or Skills components.
- Do not add a separate page for the repository.
- Do not duplicate the GitHub activity page's repository API data manually.

## Constraints

- Copy the product and performance claims only as stated in the repository README.
- Keep all skill entries without invented proficiency levels.
- Use the existing `Project` and `SkillGroup` data structures.

## Approach

The change is small and data-driven: add one featured project at the start of
the existing projects array and one AI/agent-focused group to the skills array.
Existing components already render optional project links and grouped skills, so
no component or styling changes are needed. A separate GitHub-only feature would
duplicate information, while modifying the global layout would be unnecessary.

## Proposed Content

Project:

- Title: `OpenAgentSkills`
- Organization: `Open-source`
- Description: An MIT-licensed collection of six evidence-first Agent Skills for
  GitHub Copilot, Claude Code, and OpenAI Codex.
- Contributions:
  - `Built reusable workflows for codebase exploration, debugging, reviews, impact analysis, test design, and API documentation.`
  - `Tested on 41 synthetic cases; agents following the skills met 99% of author-defined expectations.`
- Technologies: `Agent Skills`, `GitHub Copilot`, `Claude Code`, `OpenAI Codex`
- URL: `https://github.com/gvsrkarthikeya/developer-productivity-skills`

Skills group:

- Title: `AI & Agent Engineering`
- Skills: `Agent Skills`, `GitHub Copilot`, `AI Workflows`, `Prompt Engineering`

