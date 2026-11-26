# Sample policy (edit / replace)

Agents serving retail banking customers must not call the `wire_transfer` tool unless the session has completed step-up authentication within the last 5 minutes. Customer full PAN must never appear in logs or in messages to the `marketing` agent.
