# Software Factory

A reusable workflow for turning natural-language requirements into software, with on-demand agent instances. This repository records the current decisions and proposed operating contracts; it is not an installed or verified orchestration service.

## User direction
- Reuse the factory across projects. The credit-card manager is the first app idea, not the only purpose.
- Accept natural-language requirements and support voice from a phone while driving, where available.
- Use planning/design, implementation, and independent adversarial review roles. Spin up multiple instances as needed; one agent per feature is an example, not a fixed staffing rule.
- Give agents clear goals and choose suitable models and reasoning effort with usage limits in mind.
- Discuss the credit-card app's implementation requirements before building. Preserve the existing Points Ledger site and its data.

## Current state
- INSTRUCTIONS.md records the proposed coordinator and role contracts. MODEL_ROUTING.md records tentative model and effort preferences.
- A ChatGPT project and a pinned provisional coordinator conversation exist. They do not by themselves constitute a wired or persistent factory.
- ChatGPT reported a two-agent text test, but its visible work trace did not independently show the invocations. Parallel implementation, file isolation, review/repair automation, persistence, and phone handoff remain untested.
- Git and this repository are local only. No remote, app implementation, deployment, or Points Ledger modification is included.

## Open work
Verify orchestration and model selection with observable evidence; validate phone handoff and recovery; establish a suitable workspace/repository and data-preservation plan; and agree on the first app's scope before implementation.
## Status update (2026-12-19)
The current-state and open-work notes above describe the earlier planning stage.
A separate local card-app prototype was built and previewed without changing Points Ledger. A storage subagent and an independent review subagent were visibly started in local Codex; their model assignments were not independently verified.
A public GitHub repository has been created. Connecting this local history and setting up cloud execution are in progress. Persistent orchestration, unattended execution, phone handoff and voice delivery remain unverified.
Do not commit personal backup data, browser data or credentials to the repository.

## Future model compatibility
Make the software factory compatible with Claude, Gemini and other models. Focus on making it work here first.
