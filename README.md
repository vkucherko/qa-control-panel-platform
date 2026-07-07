# QA Control Panel — Agentic AI Test-Automation Platform

> Give it a user story. Get back a **designed, implemented, executed, and self-healed** Playwright + TypeScript suite — with zero manual scripting.

<!-- Replace these with real shields once published -->
![Node.js](https://img.shields.io/badge/Node.js-server-339933)
![Playwright](https://img.shields.io/badge/Playwright-TypeScript-2EAD33)
![LLM](https://img.shields.io/badge/LLM-Claude%20Opus%20(tool--calling)-D97757)
![MCP](https://img.shields.io/badge/MCP-Chrome%20DevTools-555)
![Self-healing](https://img.shields.io/badge/tests-self--healing-success)

> 🔒 **Source code is private** and this write-up is **sanitized** — it intentionally omits any organization-, client-, or environment-specific details. This repository is a public technical showcase. Happy to give a live demo on request.

---

## 🎯 The problem

End-to-end test automation is slow and brittle to *create*: an engineer reads a requirement, hand-writes selectors (often guessed against a static DOM), runs the suite, watches it fail on a locator that drifted, and repeats. Most "AI test generators" make this worse — they hallucinate selectors against a page they never actually loaded.

**QA Control Panel** closes that loop. It's an orchestrated, multi-agent system that takes a requirement all the way to a *verified, running* suite — and, crucially, **drives a real browser to confirm every selector against the live app before it writes a single test.**

---

## 🔄 How it works — a 6-phase autonomous workflow

```mermaid
flowchart LR
    R[1 · Readiness<br/>preflight gate] --> N[2 · Reconnaissance<br/>explore live app]
    N --> D[3 · Design<br/>scenarios + review]
    D --> I[4 · Implementation<br/>live-walk authoring]
    I --> X[5 · Execution<br/>run + self-heal]
    X --> P[6 · Reporting<br/>traceability + CI]
```

1. **Readiness** — a preflight gate resolves the framework, installs Playwright/browsers, checks target reachability, and confirms the requirement is loaded. It **fails fast** instead of burning multi-minute runs on a misconfigured environment.
2. **Reconnaissance** — agents explore the running application to understand the UI under test.
3. **Design** — a scenario designer drafts test cases from the story's acceptance criteria; a reviewer agent critiques and tightens them.
4. **Implementation** — a **"live-walk" implementer** drives a real browser (Playwright + Chrome DevTools MCP) to **verify selectors against the running app before writing tests**, eliminating blind/guessed locators.
5. **Execution** — the suite runs inside a **self-healing loop** (see below).
6. **Reporting** — the system emits traceability and trust artifacts and a ready-to-run CI workflow.

---

## 🧠 Multi-agent architecture

A central **orchestrator** coordinates specialized agents, each with one job, powered by **Claude Opus** via a VS Code LLM bridge with **tool-calling**:

```mermaid
flowchart TD
    O((Orchestrator))
    O --> SD[Scenario Designer]
    O --> TR[Test Reviewer]
    O --> AA[Automation Analyst]
    O --> LI[Live Implementer<br/>real-browser walk]
    O --> UE[UI Explorer]
    O --> FD[Failure Debugger]
    O --> CR[CI Reporter]
    LI -. Playwright + Chrome DevTools MCP .-> APP[(Running App)]
    UE -. inspects .-> APP
    FD -. re-inspects on failure .-> APP
```

| Agent | Responsibility |
|---|---|
| **Scenario Designer** | Turns acceptance criteria into test scenarios |
| **Test Reviewer** | Reviews and hardens the proposed coverage |
| **Automation Analyst** | Plans the automation approach |
| **Live Implementer** | Verifies selectors against the live app, then writes tests |
| **UI Explorer** | Maps the application UI |
| **Failure Debugger** | Diagnoses failures and distinguishes defects from drift |
| **CI Reporter** | Produces artifacts and the CI workflow |

---

## ♻️ Self-healing execution loop

When a test fails, the system doesn't just mark it red. An agent:

1. **Re-inspects the live UI** to see what actually changed.
2. **Distinguishes a genuine product defect from locator drift** — so real bugs are surfaced and cosmetic DOM changes are repaired.
3. **Revises the spec and re-runs.**
4. Uses **environment-down detection** to avoid reporting false "test failures" when the target is simply unavailable.

---

## 🧩 Engineering highlights

- **Live selector verification** — tests are written against a *confirmed* DOM, not a guessed one, cutting first-run failures.
- **Resilient LLM transport** — exponential-backoff retries and retryable timeout handling so a single slow tool-calling turn no longer aborts an entire verified session (recovering runs that previously fell back to lower-quality output).
- **Log-in-once auth** — `storageState` capture handles **SSO / OAuth redirect chains** and **hash-routed Angular SPA** navigation, making generated suites faster and far less flaky.
- **Target-aware environment registry** — maps environment / tenant / portal to a base URL and credential *variable names* (secrets kept out of source), enabling one-config switching across environments.
- **Trust & traceability, automated** — generates a **requirements-traceability matrix (RTM)**, coverage/gap analysis, a trust report, and a ready-to-run **GitHub Actions** workflow, mapping every generated test back to its originating story.
- **End-to-end ALM integration** — fetches work items, parses acceptance criteria, and links generated coverage back to the test plan/test case in **Azure DevOps**.

---

## 🧰 Tech & skills

`Node.js` · `JavaScript / TypeScript` · `Playwright` · `Azure DevOps (REST + MCP)` · `LLM tool-calling (Claude Opus)` · `Chrome DevTools MCP` · `multi-agent orchestration` · `CI/CD (GitHub Actions / Azure Pipelines)` · `SSO / OAuth auth automation` · `SPA test automation` · `self-healing tests` · `prompt engineering`

---

## 📩 Want a demo?

The source is private, but I'm glad to do a live walkthrough of the pipeline turning a story into a verified, self-healing suite.
📫 **vkucherko7@gmail.com** · [LinkedIn](https://linkedin.com/in/kucherko)
