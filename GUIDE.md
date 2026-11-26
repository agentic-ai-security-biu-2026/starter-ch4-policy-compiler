# Student guide — Ch3 Policy Compiler

**Difficulty:** 3–4 · **Kickoff:** 13 Dec 2026 · **Deadline:** 22 Dec 2026, 23:59 · Tag: `submission-v1`

## 1. Story

Governance is written in English; agents need **enforceable controls**. Inspired by asago-style policy → risk → control pipelines.

You take natural-language security policies, compile them into structured risk/control objects, **enforce** them against a running agent/tool harness, and **prove** enforcement (tests or traces). Bonus: generate automated tests from the policy.

**In scope:** parsing/structuring policy, mapping to controls (allow/deny tools, data classes, rate limits), enforcement hooks, evidence.  
**Out of scope:** replacing Ch2’s hop broker (you may *emit* hop rules as compiled output); pure essay without running enforcement.

## 2. What we expect

1. Working compiler path: NL in → structured artifact out → enforcement on the harness.  
2. [SCENARIO.md](SCENARIO.md) naming the imagined org and 2–3 policies.  
3. `TRACE.md` or tests showing allow and deny cases.  
4. Public repo + `submission-v1`.  
5. Demo: one policy that blocks a dangerous tool call; one that still fails (honest residual).

## 3. Grading

| Criterion | Weight | Good looks like |
|-----------|--------|-----------------|
| Security effectiveness | 50% | Enforcement is real (harness refuses), not documentation-only |
| Code quality & minimalism | 20% | Clear IR/schema; small surface |
| Presentation / demo | 20% | Policies readable; proof is visible |
| Creativity | 10% | Clever compilation or test generation |

**Minimum bar:** ≥2 NL policies compiled and enforced with pass/fail evidence.

## 4. Setup & install

```bash
git clone https://github.com/agentic-ai-security-biu-2026/starter-ch3-policy-compiler.git
cd starter-ch3-policy-compiler
cp .env.example .env
podman compose up --build
# e.g. podman compose run --rm compiler policies/sample.md
#      podman compose run --rm agent --try-forbidden-tool
```

LLM optional for NL parsing (TF key); a deterministic subset of policies should work offline for fair grading.

## 5. Related reading

- asago / policy-as-code concepts  
- OPA / Cedar / Cedar-like allow-deny mental models  
- OWASP LLM — excessive agency, tool misuse  
- Pairing: compile envelope rules that Ch2 would enforce at the broker

## 6. Support

Hub: `challenge-concept`, `starter-bug`, `grad-paper`, `llm-nebius`.
