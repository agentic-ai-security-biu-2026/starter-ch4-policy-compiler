# Student guide — Challenge#4 Policy Compiler

**Difficulty:** 3–4 · **Kickoff:** 13 Dec 2026 · **Deadline:** 22 Dec 2026, 23:59 · Tag: `submission-v1`  
**Strong grad / paper fit**

## 1. Story

Enterprise AI policies are written in English; agents need **enforceable controls**. This track mirrors the **asago** problem space: policy → risks/scenarios → deployable technical controls, with an auditable path.

Build a system that:

1. Parses each policy into a structured risk / control representation  
2. Generates a concrete, testable technical control  
3. **Demonstrates enforcement** (the harness actually blocks a violation)  
4. Bonus: produces an automated test that proves the control holds  

**In scope:** NL→IR, mapping to tool/data constraints, enforcement hooks, evidence.  
**Out of scope:** replacing Challenge#3’s hop broker (you may *emit* hop/envelope rules as compiled output); pure essay without running enforcement.

### Example policies (start here or invent better ones for your sector)

- “Agents must not access PII outside business hours.”  
- “No agent may call external APIs without explicit approval.”  
- “Agent-generated code must be scanned before execution.”  
- “An agent’s tool access must be revoked within 60 seconds of session end.”  
- “No agent may call `wire_transfer` without step-up auth in the last 5 minutes.”  
- “`send_mail` / consequential writes require human approval.”  
- “New skills/tools install fail-closed until reviewed (provenance visible).”  
- “Agent filesystem write is limited to `/workspace/out`; egress only to allowlisted hosts.”  

See also [policies/sample.md](policies/sample.md) — including OpenShell-*shaped* declarative stubs you may compile toward.

### Why it matters

This is how governance becomes engineering. Student work that shows a clean policy→control→proof pipeline is the kind of thinking upstream communities (e.g. asago) care about. Enterprise agent platforms also push **authority that is legible**: which workload, which data, which actions need approval, what evidence remains ([Harness, meet sandbox…](https://research.redhat.com/blog/article/harness-meet-sandbox-what-openclaw-teaches-us-about-ai-agent-boundaries-for-enterprise/)).

## 2. What we expect

1. Working path: NL in → structured artifact → enforcement on the harness.  
2. [SCENARIO.md](SCENARIO.md) with imagined org + 2–3 policies.  
3. Tests or `TRACE.md` with **allow and deny** cases.  
4. Public + `submission-v1`.  
5. Demo: one policy that blocks a dangerous tool call; one honest residual failure.

## 3. Grading

Event-wide weights (hub):

| Criterion | Weight |
|-----------|--------|
| Security effectiveness | 50% |
| Code quality & minimalism | 20% |
| Presentation / demo | 20% |
| Creativity | 10% |

**Within security effectiveness, prefer this split of attention:**

| Focus | Share of the 50% | Meaning |
|-------|------------------|---------|
| Policies correctly translated | ~40% of security | IR matches intent |
| Controls that actually enforce | ~40% of security | Harness refuses violations |
| Audit / evidence quality | ~20% of security | Trace from clause → control → proof |

**Minimum bar:** ≥2 NL policies compiled and enforced with pass/fail evidence. Offline (non-LLM) path for at least one policy is rewarded for fairness.

## 4. Setup & install

```bash
git clone https://github.com/agentic-ai-security-biu-2026/starter-ch4-policy-compiler.git
cd starter-ch4-policy-compiler
cp .env.example .env
podman compose up --build
# e.g. podman compose run --rm compiler policies/sample.md
#      podman compose run --rm agent --try-forbidden-tool
```

LLM assist for NL parsing via Nebius Token Factory is optional; document what works without a key.

## 5. Industry context & further reading (students)

**asago (open source AI safety & governance orchestration)**

- Site: [asago.ai](https://asago.ai/)  
- Intro blog: [Introducing asago](https://www.redhat.com/en/blog/introducing-asago-open-source-ai-safety-and-governance-orchestration)  
- Org: [github.com/asago-ai](https://github.com/asago-ai)  
- [asago-policy-mapper](https://github.com/asago-ai/asago-policy-mapper) — policy text → risk landscape  
- Pipeline idea to mirror (loosely): Policy Mapper → scenarios → artifacts → enforcement  

**Broader framing**

- [Harness, meet sandbox…](https://research.redhat.com/blog/article/harness-meet-sandbox-what-openclaw-teaches-us-about-ai-agent-boundaries-for-enterprise/) — declarative runtime policy (paths/process/egress), skill provenance, HITL  
- [Securing AI agents requires securing the systems around them](https://www.redhat.com/en/blog/securing-ai-agents-requires-securing-systems-around-them) — policies must become technical controls  
- [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) — risk framing often referenced in governance work  
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — excessive agency, tool misuse  

**Optional Red Hat demo workshops** (pattern labs — **not** required for scoring; do **not** attack shared workshop clusters)

Access: event workshop landing page when organizers publish it. Docs are public now.

| When | Why (for Challenge#4) | Workshop / docs |
|------|----------------|-----------------|
| **Before** you design the NL→IR→enforce pipeline (45–90 min) | See **policy outside the model**: MCP Gateway team isolation / authn, **tool-approval** gates, and **ApprovalPolicy** (analysis auto vs execution manual) — closest live analog to “English intent → binding control + human gate” | [OpenShift 5 First Look](https://rhpds.github.io/ocp5-first-look-lab/modules/index.html) — **MCP Gateway** + **Agentic Troubleshooting** (HITL execute) + appendix on ApprovalPolicy. Lab **includes a provisioned LLM** (Lightspeed / opencode); your compiler’s optional NL parse still uses Nebius TF / offline path per GUIDE. |
| **Skip unless** mentors point you there | DiD is credential/network/ACS focused — weak fit for policy-compiler scoring | [Defense in Depth on ROSA](https://rhpds.github.io/secure-workload-identity-management-showroom) — only if you want ACS “policy” vocabulary; **no lab LLM**. |

**Platform context (not required to install)**

- Mentors may mention **OpenShift** / **OpenShift AI** / **OpenShell** as where enterprise controls eventually land; your scored work is local Compose — no upstream OpenShell dependency required.

**Related challenges**

- Challenge#3: enforce hop/envelope rules at a broker (you might *compile* those rules here)  
- Challenge#2: identity/blast radius is a different control family  

## 6. Support

Hub: `challenge-concept`, `starter-bug`, `grad-paper`, `llm-nebius`.
