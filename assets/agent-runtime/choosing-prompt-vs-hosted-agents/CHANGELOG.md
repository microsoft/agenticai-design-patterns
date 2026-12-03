# Changelog

All notable changes to this asset are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the asset uses [Semantic Versioning](https://semver.org/).

## [0.2.0] - 2026-12-03

### Added

- Architecture section 7.1, "Prompt agents with the Copilot harness": when to choose the harness instead of a hosted agent, constraints to design for, a three-layer builder self-service model (agent definition, skills, Toolbox and connections), and Teams and Microsoft 365 practicalities observed in preview.
- ADR 0002: try a prompt agent with the Copilot harness before hosting multi-step work, while the named controls in ADR 0001 still decide hosting.
- Architecture section 18.4, a migration path from a prompt agent to the Copilot harness.
- Terminology entries for the Copilot harness and skills, a "who builds and changes the agent" force, two decision-matrix rows, a Copilot harness execution-environment row in the network section, and two anti-patterns.
- Failure-mode and troubleshooting rows for harness requests: `400` from the wrong endpoint or unsupported fields, `403` when the agent identity lacks Foundry User, `200 OK` with no answer when throttled, files lost across conversations, Teams replies that stop after a status line, and broken image links.
- README "When to use" items, a "Who can build and change it" matrix row, a key design decision, a security item on harness egress, and Copilot harness references.

### Changed

- The decision flowcharts now point the prompt-agent branch at the Copilot harness for skills, files, and subagents.
- The Toolbox, state, Activity protocol, working files, and long-term memory descriptions now cover prompt agents with the Copilot harness.
- The preview notices and production checklist now include the Copilot harness.

## [0.1.0] - 2026-10-20

### Added

- Initial preview release of the decision pattern for choosing between Foundry prompt agents, hosted agents, and mixed designs.
- `README.md` with the core thesis ("default to prompt, escalate to hosted for named control, mix per scenario"), an architecture diagram, a decision flowchart, a pattern selection matrix, and five Domain Packs.
- `docs/architecture.md` covering forces, the responsibility split, reference architecture, decision matrix, runtime sequence diagrams (prompt, hosted, and both mixed shapes), illustrative wire contracts, hosted protocol selection, state and session model, identity, network placement, observability, versioning, warmth, cost and operations, failure modes, anti-patterns, migration paths, and a production checklist.
- `docs/authentication-and-governance.md` covering the identities each runtime uses, RBAC, secrets, network and egress control, guardrails, audit, and isolation negative tests.
- `docs/evaluation-and-troubleshooting.md` covering evaluation scenarios, a per-runtime test matrix, migration parity evaluations, release gates, and a symptom-to-fix troubleshooting table.
- ADR 0001: default to prompt agents and escalate to hosted agents only for a named, required control.
- `samples/runtime_selector.py`, a stdlib-only, rubric-based runtime selector with adapter seams for profile sources and result sinks, plus an offline `--self-test` that covers six scenarios and four input and adapter checks.
- `samples/example-profiles.json` with three illustrative workload profiles and `samples/README.md` describing how to run and extend the selector.
