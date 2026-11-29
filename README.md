### Debanjan Das · Site Reliability Engineering

I build open-source tools that let AI agents do on-call work safely, and the control plane that holds those agents to
an error budget the way we hold services to one. Every tool runs offline in minutes, with no cloud account and no API
key.

**[How the repositories fit together →](https://debanjan0212.github.io)** · [debanjansre.online](https://debanjansre.online)

| | What it does |
|---|---|
| **[themis-agent-sre](https://github.com/debanjan0212/themis-agent-sre)** | SRE for agent fleets: error budgets that demote agents, chaos for agents, cross-agent root cause |
| **[aegis-war-room](https://github.com/debanjan0212/aegis-war-room)** | Agents investigate an alert out loud; a rules-based defender checks the fix; a human says go or no-go |
| **[argus-sre-agent](https://github.com/debanjan0212/argus-sre-agent)** | Alert → root cause → fix as a GitOps pull request, over read-only MCP tools |
| **[agent-harness-sdk](https://github.com/debanjan0212/agent-harness-sdk)** | Base SDK for production agents: guardrails, human approval and OpenTelemetry built in |
| **[intentops](https://github.com/debanjan0212/intentops)** | Describe a service once: capacity, SLO alerts, canaries, cost and manifests for any cloud |

```text
agent-harness-sdk ──spans──▶ Themis ──incidents──▶ Aegis War Room · Argus
        ▲                      │
        └────── gate ──────────┘          IntentOps renders Themis's deployment
                                          and the SLO alerts Argus answers
```

Every repository is held to the same [standards](https://debanjan0212.github.io/standards/): pull requests only,
actions pinned by commit, secret, dependency and code scanning in every active repository, and a
[scorecard](https://debanjan0212.github.io/scorecard/) regenerated daily.
