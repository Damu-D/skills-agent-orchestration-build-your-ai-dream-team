# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the custom agent team for Mona's Project Pulse dashboard.

## Planner

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and requirements, identifies dependencies and edge cases, and produces a phased implementation plan with file assignments and validation expectations. The Planner does not write code.
- **Definition:** [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md)

## Designer

- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Defines the dashboard's UI/UX, accessibility, visual hierarchy, responsive behavior, project cards, status badges, priority treatment, and CSS hooks. The Designer creates the polished Project Pulse experience within an assigned file scope.
- **Definition:** [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md)

## Coder

- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements the dashboard and application logic in assigned files, creates required runnable-app configuration, follows repository patterns, and validates behavior and changes.
- **Definition:** [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md)

## Orchestrator

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the Planner, Designer, and Coder. It turns the implementation plan into phases, assigns non-overlapping file scopes, delegates work, resolves sequencing dependencies, and verifies the integrated dashboard.
- **Definition:** [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md)
