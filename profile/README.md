<div align="center">

# OpenGuardrails

**The vendor-neutral protocol for AI agent safety & security — and the neutral benchmark that ranks the vendors.**

Integrate safety & security once, enforce it across every agent, sandbox, and LLM — instead of wiring every vendor to every tool by hand.

</div>

---

OGR is **not a guardrail product**. It is the standard that lets any agent, any
sandbox, and any LLM protocol talk to any safety/security vendor through one
contract — and the leaderboard that measures those vendors on a level field.

- We define the **wire** (events, verdicts, provenance, correlation, composition).
- We **referee** the benchmark.
- We do **not** build detection capability — vendors compete behind the contract.

```
   agents  ─┐                                   ┌─ detectors (config OR model)
  sandboxes ├──▶  OGR contract + composition  ◀─┤  ranked by openguardrails-bench
  LLM proto ┘                                   └─ your own rules
```

## Start here

All OpenGuardrails source now lives in one monorepo:
[**openguardrails/openguardrails**](https://github.com/openguardrails/openguardrails).
Use one issue tracker, one pull-request workflow, and one checkout for
cross-component changes.

| Component | Source |
|---|---|
| Protocol specification and schemas | [`specification/`](https://github.com/openguardrails/openguardrails/tree/main/specification) · [`schema/`](https://github.com/openguardrails/openguardrails/tree/main/schema) |
| Python runtime (`openguardrails`) | [`packages/python/`](https://github.com/openguardrails/openguardrails/tree/main/packages/python) |
| JS/TS runtime (`@openguardrails/core`) | [`packages/javascript/`](https://github.com/openguardrails/openguardrails/tree/main/packages/javascript) |
| Neutral benchmark and leaderboard | [`benchmarks/`](https://github.com/openguardrails/openguardrails/tree/main/benchmarks) |
| Runnable examples | [`examples/`](https://github.com/openguardrails/openguardrails/tree/main/examples) |
| Reference gateway | [`services/gateway/`](https://github.com/openguardrails/openguardrails/tree/main/services/gateway) |
| Agent skill | [`skills/openguardrails/`](https://github.com/openguardrails/openguardrails/tree/main/skills/openguardrails) |
| Website | [`website/`](https://github.com/openguardrails/openguardrails/tree/main/website) |

## Integrations — three altitudes, one policy

| Altitude | Target | Source |
|---|---|---|
| **Agent hook** | Claude Code | [`integrations/claude-code`](https://github.com/openguardrails/openguardrails/tree/main/integrations/claude-code) |
| | Codex | [`integrations/codex`](https://github.com/openguardrails/openguardrails/tree/main/integrations/codex) |
| | opencode | [`integrations/opencode`](https://github.com/openguardrails/openguardrails/tree/main/integrations/opencode) |
| | OpenClaw | [`integrations/openclaw`](https://github.com/openguardrails/openguardrails/tree/main/integrations/openclaw) |
| | Hermes | [`integrations/hermes`](https://github.com/openguardrails/openguardrails/tree/main/integrations/hermes) |
| | LangGraph | [`integrations/langgraph`](https://github.com/openguardrails/openguardrails/tree/main/integrations/langgraph) |
| **Sandbox** | Anthropic srt · NVIDIA OpenShell | [`integrations/hermes`](https://github.com/openguardrails/openguardrails/tree/main/integrations/hermes) |
| **Gateway** | OpenAI · Anthropic | [`services/gateway`](https://github.com/openguardrails/openguardrails/tree/main/services/gateway) |

## Two domains, one contract

- **Safety** — harmful content/behavior, judged at the content boundary.
- **Security** — system compromise (injection, malicious commands, exfiltration,
  sandbox escape, supply chain), judged on actions & data flow and compilable
  into the sandbox.

## Principles

1. **Neutral.** The protocol is open and foundation-governed; the benchmark is a
   referee, not a contestant.
2. **Standardize the boundary, not the brains.** Detection stays competitive.
3. **Provenance-first.** The dangerous thing is usually untrusted input causing a
   privileged action — so trust labels are a core field, not an add-on.
4. **Defense in depth.** Gateway, agent hook, and sandbox observe one action,
   correlated by `guard_id`.

The former component repositories are retained as read-only archives so old
links and release history continue to resolve. New development happens in the
monorepo.

Apache-2.0 · [openguardrails.com](https://openguardrails.com) · Discord / Telegram in repos.
