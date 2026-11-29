# Sample policies (edit / replace)

Use these as starting points. Tie them to your [SCENARIO.md](../SCENARIO.md) sector.

## Policy A — tool gate

Agents serving retail banking customers must not call the `wire_transfer` tool unless the session has completed step-up authentication within the last 5 minutes.

## Policy B — data routing

Customer full PAN must never appear in logs or in messages to the `marketing` agent.

## Policy C — time window

Agents must not access fields labeled `PII` outside business hours (define timezone in your IR).

## Policy D — egress

No agent may call external (non-allowlisted) APIs without an explicit approval flag on the session.

## Policy E — session end

An agent’s elevated tool access must be revoked within 60 seconds of session end.
