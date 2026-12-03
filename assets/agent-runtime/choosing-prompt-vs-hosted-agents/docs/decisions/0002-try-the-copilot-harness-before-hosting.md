# ADR 0002: Try a prompt agent with the Copilot harness before hosting multi-step work

- **Status:** Accepted
- **Date:** 2026-12-03
- **Scope:** New agent scenarios that need multi-step analysis, working files, scripts, web research, or parallel subtasks, and existing prompt agents that are being considered for escalation to a hosted agent
- **Related Documentation:** [Asset overview](../../README.md) · [Architecture section 7.1](../architecture.md#71-prompt-agents-with-the-copilot-harness) · [ADR 0001](0001-default-to-prompt-agents-escalate-to-hosted.md) · [Evaluation and troubleshooting](../evaluation-and-troubleshooting.md)

## Context

[ADR 0001](0001-default-to-prompt-agents-escalate-to-hosted.md) makes the prompt agent the default and allows a hosted agent only for a named control. In practice, many escalation requests did not name one of those controls. They came from needs that a plain prompt agent handled poorly:

- Multi-step analysis that reads and writes intermediate files or runs a short script.
- Open-ended web research combined with data from internal tools.
- Independent subtasks that could run in parallel, such as one per account or region.
- The same procedure repeated across several agents, and maintained by copy and paste in each agent's instructions.
- Business builders who want to create and revise agents themselves, without a developer and a code pipeline for every change.

The Copilot harness (preview) is an optional managed runtime for prompt agents. The agent stays a declarative prompt agent with no image to deploy. Foundry runs the harness, which adds built-in file read, file write, shell, web, and subagent tools in a conversation-scoped workspace, plus versioned skills that can also be discovered through an attached Toolbox.

The harness has constraints that matter for this decision. It is selected when the agent is created and cannot be switched afterward. It is invoked only through the agent endpoint, with a conversation on every request. It does not support bring-your-own model or AI gateway connections, or Foundry Memory. Its region support is narrower than for prompt agents generally. The agent's identity needs the Foundry User role at project scope to call a Toolbox or return files. Shell gives the agent broad reach inside its sandbox, so harness egress needs its own network control.

## Decision

1. **Before escalating to a hosted agent, check whether a prompt agent with the Copilot harness meets the need.** If the gap is working files, scripts, web research, parallel subtasks, or reusable procedures, and none of the named controls in ADR 0001 applies, use the harness and keep the agent declarative.
2. **The named controls in ADR 0001 still decide hosting.** A loop that must be code (a fixed order, compensation, or approval checkpoints across the whole job), proprietary libraries inside the loop, a protocol that a prompt agent does not speak, custom durable state or working files in a store you control, or custom spans and metrics inside the loop still justify a hosted agent. Native channel handling, such as card actions, conversation events, or streaming that your code controls, is a protocol need. Skills and instructions guide the model; they do not enforce an order.
3. **Package reusable procedures as skills, not as copied instructions.** Version and review skills like code. Attach them directly, or through a Toolbox that several agents share.
4. **Separate what builders change often from what needs security review.** Business builders own agent definitions and skills, behind an evaluation gate. Connections, Toolbox membership, source entitlements, and harness egress policy go through security review, whether the platform team or a builder with delegated rights makes the change.
5. **Choose the harness deliberately at creation.** Because it cannot be switched later, decide when the agent is created. Moving an existing agent means a new agent, a parity evaluation, and moving callers and channel apps.
6. **Record the decision.** The scenario ADR states whether the harness is used and why. If a hosted agent is chosen for a scenario that the harness could cover, the ADR names the ADR 0001 control that rules the harness out.

## Consequences

### Positive

- Fewer hosted agents that exist only to get files, scripts, or parallelism, so the hosted estate stays small enough to patch and monitor.
- Business builders can create and revise agents from shared skills and Toolboxes, and developers focus on the scenarios that need code.
- A fix to a shared procedure ships once, as a new skill version, instead of as edits to many agents' instructions.
- The harness agent remains a prompt agent. Evaluation datasets, Responses clients, and publishing to Teams and Microsoft 365 carry over.

### Trade-offs and operational obligations

- The harness is in preview. Region, model, tool, and network support can change, and some settings return errors instead of being ignored. Re-check the current documentation at each review.
- Callers must use the agent endpoint and send a conversation on every request. Clients written for the project-level Responses endpoint need changes.
- Scenarios that need an enforced AI gateway or bring-your-own model cannot use the harness yet. They stay on a plain prompt agent or move to a hosted agent with egress control.
- Shell access means harness egress must be governed with a Network control in a guardrail policy, tested in audit mode before enforcement.
- Skills become code that business builders write. They need review, versioning, and an evaluation gate, which is new process for many teams.
- The harness workspace is not durable across conversations. Outputs that matter must be saved to Foundry Files or a system of record.

## Alternatives considered

| Alternative | Why it was rejected | When to reconsider |
|---|---|---|
| **Escalate to a hosted agent whenever a prompt agent struggles** | Pays the full hosted operating cost for needs that the harness covers declaratively, and keeps every change behind a developer. | When the need matches a named control in ADR 0001. |
| **Use the harness for every new prompt agent** | Adds harness constraints (agent endpoint only, no bring-your-own model, no Foundry Memory, narrower regions) to simple grounded Q&A that gains nothing from files, shell, or subagents. | When the harness constraints are lifted and the harness becomes the general default for prompt agents. |
| **Keep shared procedures in each agent's instructions** | Copies drift, fixes must be repeated, and reviewers cannot see one versioned source. | For a single agent with a short procedure that no other agent reuses. |
| **Platform team builds every agent on request** | Turns the platform team into a bottleneck for definition changes that need evaluation, not security review. | When the organization has no business builders, or when regulation requires every definition change to go through one team. |

## Follow-ups

- Apply the harness items in the [production checklist](../architecture.md#19-production-checklist) to every agent that uses the harness.
- Use [section 18.4](../architecture.md#184-prompt-agent-to-the-copilot-harness) to move an existing prompt agent to the harness.
- Use [Agent Security and Governance](../../../../security-and-governance/agent-security-and-governance/README.md) for Toolbox entitlements per audience, and [Secured Foundry Landing Zone](../../../../landing-zones-and-infra/secured-foundry-landing-zone/README.md) for builder roles and network design.
