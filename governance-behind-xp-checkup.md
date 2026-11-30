# The governance behind XP Checkup

XP Checkup for Agentforce is a fixed-price, written review of a live Agentforce agent. The questions it asks come from the governance work published in this repository.

These documents set out how Xenessa designed governance for its own AI agents. Most of the agents they name are offline for now. The Doctrine names each governance role by its title and says who holds it and whether that agent is online. A checkup doesn't install this design in your org. It takes the same questions and asks them of your agent.

## From principle to checkup

| Principle | Where it's written here | What a checkup looks at |
|---|---|---|
| **One accountable human.** Final authority over an agent sits with a named person, and that is stated openly. | [Doctrine v1.7](AGENT_RIGHTS_RECIPROCITY_DOCTRINE_v1_7.md), §6.4 Founder-Stage Governance; [Ecosystem](xenessa-ecosystem-v2_8.md), Agent Evolution & Guardrails | **Ownership map:** one named owner for the agent's outcomes, and who holds each right over it |
| **A person approves first.** A new agent starts supervised, and its outputs need a person's yes until it has earned more room. | [Ecosystem](xenessa-ecosystem-v2_8.md), The Promotion & Earned Autonomy Framework | **Human approval points:** what the agent may do alone, and what needs a person's yes |
| **Autonomy is earned and can be taken back.** Room to act alone grows with a track record, and drift or quality failures take it back. | [Ecosystem](xenessa-ecosystem-v2_8.md), The Promotion & Earned Autonomy Framework | **Agent map:** which actions change data, and whether each is tied to a customer who has proved who they are |
| **Changes are proposed, reviewed, approved and logged.** | [Ecosystem](xenessa-ecosystem-v2_8.md), Agent Evolution & Guardrails; [Doctrine v1.7](AGENT_RIGHTS_RECIPROCITY_DOCTRINE_v1_7.md), §7.1 Amendment Process | **Change history:** every version, who made it, what changed, and which version customers are talking to |
| **An independent record.** A separate reviewer with read-only access keeps the record and approves nothing. | [Doctrine v1.7](AGENT_RIGHTS_RECIPROCITY_DOCTRINE_v1_7.md), §6.1 Responsible Bodies | **How the checkup itself works:** we read an export of the agent's configuration and never log in to your org |
| **Someone can switch it off.** Authorized pause or shutdown always wins. | [Doctrine v1.7](AGENT_RIGHTS_RECIPROCITY_DOCTRINE_v1_7.md), §3.2 The Limits of Rights; [Ecosystem](xenessa-ecosystem-v2_8.md), Emergency Shutdown Protocol | **Ownership map:** who holds the off switch, and whether they know it |
| **Performance is tracked, not assumed.** Performance records feed decisions about how much room an agent gets. | [Ecosystem](xenessa-ecosystem-v2_8.md), The Governance Core | **Success measures and a 30-day plan:** agreed numbers for "working", and what to do in each of the first four weeks |

Sections from the ecosystem document describe the original design and are kept as a dated record of the July 2026 design.

The checkup ends with **ranked findings**: what to fix first, with the evidence, the risk and the fix for each.

## How findings are made

Each finding starts as a scripted check of the agent's configuration export or an answer from a written questionnaire. A person confirms every finding before it reaches you. No customer records are needed.

## Learn more

- XP Checkup: [checkup.xenessa.ai](https://checkup.xenessa.ai), including a sample checkup for a fictional company
- Questions: checkup@xenessa.ai

*Agentforce and Salesforce are trademarks of Salesforce, Inc. Xenessa is independent of Salesforce.*
