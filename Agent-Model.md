# Agent Model

WABAR is operated by a **multi-agent model**. This applies to both human collaborators and AI/automation: every operating role is named, has a defined approval authority, and is bound by the [`AGENT.MD`](https://github.com/innosaint-uche/WABAR-docs/blob/main/AGENT.MD) anti-hallucination protocol and [`AGENTS.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/AGENTS.md) golden rules.

## Roles

| Agent | Role | Approval authority |
| :--- | :--- | :--- |
| 🎯 **Planner** | Orchestrates tasks, reviews plans, approves high-risk actions | Final approval on all messaging, broadcasts, policy changes, deploys |
| 🔧 **Builder** | Implements code, Cloud Functions, schemas | Can implement approved tasks |
| 🎨 **UX** | Improves flows, components, onboarding | Can propose UI changes |
| ✅ **QA** | Tests functionality, validates webhooks, verifies policy compliance | Can execute tests, report results |
| 🤖 **Copilot** | Code generation, docs, debugging support | Operates under Builder/Planner oversight |

## Golden Rules (non-negotiable)

```
❌ NEVER send messages without Planner approval
❌ NEVER bypass tenant_policy checks
❌ NEVER send to contacts without opt-in
❌ NEVER hardcode tokens or secrets
✅ ALWAYS call loadTenantPolicy(orgId) first
✅ ALWAYS verify opt-in before outbound messages
✅ ALWAYS log every automated decision
```

## Approval Gates

Planner approval is required before any of:

- Sending marketing broadcasts
- Sending OTP / authentication templates
- Modifying tenant policies
- Connecting / disconnecting WABAs
- Deploying to production

## Anti-Hallucination Protocol

[`AGENT.MD`](https://github.com/innosaint-uche/WABAR-docs/blob/main/AGENT.MD) frames WABAR as a **Tech-Provider-grade environment** where any action not explicitly permitted is forbidden by default. It enumerates rules covering data, policy, secrets, and rollback expectations.

## Skills Library

The [`skills/`](https://github.com/innosaint-uche/WABAR-docs/tree/main/skills) directory contains curated, scoped reference material for AI agents — most notably the `meta-whatsapp-platform` skill, which captures Meta-specific guardrails, FAQ, code map, onboarding/transfer flow, and platform policy. Agents load only the references they need per task, in line with the workflow decision tree in [`skills/meta-whatsapp-platform/SKILL.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/skills/meta-whatsapp-platform/SKILL.md).

## Communication Protocol

Within agent threads, status is conveyed with role-prefixed messages, e.g.:

```
🎯 Planner: "Approved. Proceed with template test."
🔧 Builder: "Implemented. Ready for QA."
✅ QA:      "Tested. 3 passed, 1 failed (OTP policy)."
🎯 Planner: "Investigate failure. Do not proceed."
```

If any agent is uncertain, the protocol is: **stop, log full context, wait for Planner, never assume approval**.
