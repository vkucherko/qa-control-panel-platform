<p align="center">
  <img src="docs/brand/cp-logo.png" width="380" alt="QA Control Panel" />
</p>

<p align="center">Give it an Azure DevOps story, existing test cases, or knowledge base and get back a designed, implemented, reviewed, executed, and self-healed Playwright suite autonomously.</p>

<p align="center">
  <img src="docs/brand/qa-hero.svg" width="100%" alt="A control panel running an agentic QA pipeline across six phases (Readiness, Recon, Design, Implement, QA, Finalize) that fill in as metaball blobs while an agent log streams, ending in a grounded trust report." />
</p>

<p align="center">
  <img src="docs/brand/hero-slav.svg" width="100%" alt="Terminal: slav@quality-engineer runs an agentic QA pipeline, story to design to generate to run to heal to green. AI Quality Engineer, 9+ years." />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/kucherko/"><img src="docs/brand/badge-linkedin.svg" height="22" alt="LinkedIn: kucherko" /></a>
  <a href="mailto:vkucherko7@gmail.com"><img src="docs/brand/badge-email.svg" height="22" alt="Email: vkucherko7" /></a>
</p>

QA Control Panel is an agentic test-automation platform. It turns a requirement into a working Playwright suite by orchestrating a team of single-purpose LLM agents across a fixed six-phase pipeline. Its defining idea is grounding: before it writes a single test, it drives a real browser and confirms every selector against the live application, so the suite is built on a verified DOM instead of a guessed one.

<br />

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-%E2%89%A5%2018-2f6b34?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js >= 18" />
  <img src="https://img.shields.io/badge/output-Playwright%20%2B%20TypeScript-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright + TypeScript" />
  <img src="https://img.shields.io/badge/Azure%20DevOps-REST%20v7.0-0078D7?style=flat-square&logo=azuredevops&logoColor=white" alt="Azure DevOps REST v7.0" />
  <img src="https://img.shields.io/badge/MCP-optional%20host-3a4664?style=flat-square" alt="MCP optional host" />
  <img src="https://img.shields.io/badge/LLM-model--agnostic-248d95?style=flat-square" alt="model-agnostic LLM" />
  <img src="https://img.shields.io/badge/license-MIT-4b5a7a?style=flat-square" alt="MIT" />
  <img src="https://img.shields.io/badge/status-active%20development-2f5f9e?style=flat-square" alt="active development" />
</p>

<br />

<p align="center">
  <a href="#does"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/ui/navbtn-does.dark.svg" /><img src="docs/brand/ui/navbtn-does.svg" height="34" alt="What it does" /></picture></a>
  <a href="#arch"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/ui/navbtn-arch.dark.svg" /><img src="docs/brand/ui/navbtn-arch.svg" height="34" alt="Architecture" /></picture></a>
  <a href="#flow"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/ui/navbtn-flow.dark.svg" /><img src="docs/brand/ui/navbtn-flow.svg" height="34" alt="How it works" /></picture></a>
  <a href="#eng"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/ui/navbtn-eng.dark.svg" /><img src="docs/brand/ui/navbtn-eng.svg" height="34" alt="Engineering" /></picture></a>
  <a href="#stack"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/ui/navbtn-stack.dark.svg" /><img src="docs/brand/ui/navbtn-stack.svg" height="34" alt="Tech stack" /></picture></a>
  <a href="#road"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/ui/navbtn-road.dark.svg" /><img src="docs/brand/ui/navbtn-road.svg" height="34" alt="Roadmap" /></picture></a>
  <a href="#talk"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/ui/navbtn-talk.dark.svg" /><img src="docs/brand/ui/navbtn-talk.svg" height="34" alt="Contact" /></picture></a>
</p>

<br />

<p><picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/title/source.dark.svg" /><img src="docs/brand/title/source.svg" height="32" align="absmiddle" alt="A note on the source" /></picture></p>

This repository is a public showcase: architecture, design decisions, and engineering write-ups. The application source is private, and this write-up is sanitized so it carries no organization, client, or environment specifics.

An honest framing of the maturity: the platform produces a strong first draft that a human verifies. It automates the slow, brittle work of authoring and running a grounded suite, and it ships an opt-in review checkpoint that pauses before it writes or pushes anything. It is not a hands-off oracle, and it does not pretend to be. There is a fully scripted demo that replays a complete run with no credentials or setup. Just ask.

<a id="does"></a>

<p><picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/title/does.dark.svg" /><img src="docs/brand/title/does.svg" height="32" align="absmiddle" alt="What it does" /></picture></p>

Start from a requirement, usually an Azure DevOps user story, optionally with uploaded knowledge documents or test data. The platform then:

- Reads the acceptance criteria and designs a coverage matrix (happy path, negative, edge, permission, end-to-end, API), each case traced back to the criterion it covers.
- Logs into the running application and explores the real UI, so scenarios are grounded in what the app actually presents rather than an assumption.
- Writes the Playwright suite while driving a live browser, verifying every selector against the running page before committing it to a test.
- Runs the suite, classifies each failure, and either repairs the generated code, re-derives a drifted locator, raises a genuine product bug, or stops and reports an environment outage.
- Produces the deliverables a senior QA reviewer expects: a requirements-traceability matrix, a coverage and gap analysis, a trust report, and a ready-to-run CI workflow, then can push the test cases back into the Azure DevOps test plan.

It runs as a local Node.js server with a browser dashboard that streams every agent's progress in real time over a WebSocket.

<a id="arch"></a>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/title/arch.dark.svg" /><img src="docs/brand/title/arch.svg" height="32" align="absmiddle" alt="Architecture" /></picture></summary>

QA Control Panel is a workflow-first system: a deterministic six-phase pipeline with two tightly scoped agentic loops where live grounding is needed, authoring and healing. A central orchestrator coordinates single-purpose agents. Model calls go through one abstraction that can target either your editor's language models or a hosted models API, with guardrails around every call.

```mermaid
flowchart TB
    Story([Azure DevOps user story or uploaded requirement]):::input

    subgraph Panel["Control Panel · Node.js server + browser dashboard"]
        Orch(("qa-orchestrator")):::orch
        subgraph Phases["Six-phase pipeline"]
            direction TB
            P0["Phase 0 · Readiness and Skills"]:::phase
            P1["Phase 1 · Reconnaissance"]:::phase
            P2["Phase 2 · Design"]:::phase
            P3["Phase 3 · Implementation"]:::phase
            P4["Phase 4 · Quality Assurance"]:::phase
            P5["Phase 5 · Finalize"]:::phase
            P0 --> P1 --> P2 --> P3 --> P4 --> P5
        end
    end

    subgraph Ground["Grounding"]
        Live["Live browser walk<br/>real Chromium, allow-listed tools"]:::ground
        Code["Codebase reader"]:::ground
        RAG["Knowledge retrieval<br/>BM25, optional hybrid"]:::ground
    end

    subgraph LLM["Model access"]
        Bridge["VS Code Language Model API<br/>Copilot: Claude, GPT, Gemini"]:::llm
        GH["GitHub Models REST API"]:::llm
        Guard["Guardrails<br/>schema, injection defang, eval gate"]:::llm
    end

    subgraph Out["Outputs"]
        Suite["Playwright + TypeScript suite<br/>page objects, fixtures, storageState"]:::out
        Reports["Traceability, coverage + gap,<br/>trust report, CI workflow"]:::out
        ADO["Push test cases back<br/>to the Azure DevOps test plan"]:::out
    end

    App[(Running application under test)]:::app

    Story --> Orch
    Orch --> Phases
    P1 -.-> Live
    P1 -.-> Code
    P1 -.-> RAG
    P3 -.-> Live
    P4 -.-> Live
    Live -.-> App
    Phases <--> Bridge
    Phases <--> GH
    Bridge --- Guard
    P3 --> Suite
    P4 --> Suite
    P5 --> Reports
    P5 --> ADO

    classDef input fill:#eef2f7,stroke:#7089a8,color:#22303f
    classDef orch fill:#e7e0f5,stroke:#8a6ea8,color:#2f2440
    classDef phase fill:#e5f0e8,stroke:#6e9b7a,color:#26402f
    classDef ground fill:#f5efe0,stroke:#b0a06e,color:#40391f
    classDef llm fill:#e3ecf5,stroke:#6e88b0,color:#26374a
    classDef out fill:#f5e6ea,stroke:#b06e88,color:#40262f
    classDef app fill:#ececec,stroke:#999999,color:#333333
```

The pillars:

- Grounded before generated. Recon captures the live DOM and accessibility tree, detects the framework, and reads the existing page objects, so design and authoring work from reality, not from a guess.
- Verified selectors. The implementer drives a real browser through an allow-listed tool surface and confirms each locator on the running page before writing the test.
- Failure triage, not blanket retries. Every run-time failure is classified so that only generated-code defects are auto-repaired, drifted locators are re-derived from the live UI, real product bugs are surfaced, and infrastructure outages stop the run honestly.
- Deliverables a reviewer trusts. Traceability, coverage and gap analysis, and a trust report make the suite auditable rather than a black box.
- Model-agnostic and cost-aware. One LLM layer targets your editor's Copilot models or a hosted models API, with task-aware routing, a response cache, and per-run token, latency, and cost metering.

</details>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/ui/rule.dark.svg" /><img src="docs/brand/ui/rule.svg" width="95%" alt="" /></picture></p>

<a id="flow"></a>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/title/flow.dark.svg" /><img src="docs/brand/title/flow.svg" height="32" align="absmiddle" alt="How it works" /></picture></summary>

The pipeline runs six phases in order.

1. Readiness and Skills. A preflight gate resolves the target framework, installs Playwright and browsers, checks that the application is reachable, and confirms the requirement is loaded. It fails fast instead of burning a long run on a misconfigured environment.
2. Reconnaissance. Read-only agents log into the live app and capture the real UI inventory, discover the API surface, and read the existing test framework's patterns.
3. Design. A scenario designer turns acceptance criteria into a coverage matrix and an acceptance-criteria-to-scenario map; a reviewer agent critiques and tightens it. An optional human review checkpoint can pause here before any code is written.
4. Implementation. The live-walk implementer drives a real browser, verifying every selector against the running app as it authors the suite, and captures a reusable authenticated session so tests start already logged in.
5. Quality Assurance. The suite runs under a stability profile, failures are classified and self-healed where safe, and the final suite keeps only the tests that pass.
6. Finalize. The platform emits the suite documentation, the traceability matrix, the coverage and gap analysis, the trust report, and a runnable CI workflow, and can push test cases back to Azure DevOps.

<details open>
<summary>The self-heal decision, in detail</summary>

When a test fails at run time, the platform classifies the failure before doing anything, using distinct signal sets. It only rewrites generated code for clear code defects; it never heals away a genuine product bug or an outage.

```mermaid
flowchart TD
    F[Test fails at run time]:::app --> Q{Classify the failure}:::ground
    Q -->|"generated-code defect"| H1[Repair the generated code]:::phase
    Q -->|"locator timeout, ambiguous"| H2[Re-inspect the live UI<br/>and re-derive the selector]:::phase
    Q -->|"proven app defect"| B[Raise a bug<br/>never healed away]:::out
    Q -->|"environment outage"| E[Stop and report<br/>after a health check]:::app
    H1 --> Rr[Re-run]:::input
    H2 --> Rr
    Rr --> Q

    classDef input fill:#eef2f7,stroke:#7089a8,color:#22303f
    classDef phase fill:#e5f0e8,stroke:#6e9b7a,color:#26402f
    classDef ground fill:#f5efe0,stroke:#b0a06e,color:#40391f
    classDef out fill:#f5e6ea,stroke:#b06e88,color:#40262f
    classDef app fill:#ececec,stroke:#999999,color:#333333
```

</details>

### The agent team

A single orchestrator coordinates 18 single-purpose agents across the phases. Fifteen are core and three are optional.

| Phase | Agents |
| --- | --- |
| Coordinator | `qa-orchestrator` |
| Readiness | `qa-readiness-reviewer` |
| Reconnaissance | `codebase-researcher`, `ui-explorer`, `api-explorer` |
| Design | `scenario-designer`, `test-data-auth-agent`, `security-permission-agent` (optional) |
| Implementation | `playwright-implementer`, `api-test-implementer`, `accessibility-agent` (optional), `visual-regression-agent` (optional) |
| Quality Assurance | `test-reviewer`, `automation-analyst`, `test-executor`, `failure-debugger` |
| Finalize | `documentation-agent`, `ci-reporting-agent` |

Each agent's behavior is defined in a versioned prompt, and the pipeline draws on 14 reusable QA skills and 8 prompt playbooks.

</details>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/ui/rule.dark.svg" /><img src="docs/brand/ui/rule.svg" width="95%" alt="" /></picture></p>

<a id="eng"></a>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/title/eng.dark.svg" /><img src="docs/brand/title/eng.svg" height="32" align="absmiddle" alt="Engineering highlights" /></picture></summary>

The parts a senior engineer notices past the screenshots:

- Live selector verification. Tests are authored against a confirmed DOM. The implementer drives a real Chromium through an allow-listed tool surface (snapshot, click, type, navigate, probe locator) with a destructive-action guard that refuses to click apparent delete or deactivate controls during exploration, so it can safely walk an admin app that holds real data.
- Three-way failure triage. Four separate signal sets separate generated-code defects (auto-repaired) from ambiguous locator timeouts (re-derived from the live UI) from proven application defects (raised as bugs) from environment outages (confirmed with a health check, then reported).
- Log-in-once sessions. The platform captures a reusable authenticated session, verifies a fresh context is genuinely logged in, and falls back to per-test login honestly when an app keeps its token in session storage. Serial execution is the default because shared QA servers drop connections under parallel load.
- Resilient model transport. The LLM layer distinguishes retryable failures (empty completion, server error, timeout) from permanent ones (auth, content filter, rate limit), backs off between attempts, and treats a slow tool-calling turn as retryable so one slow step cannot abort an entire live authoring session.
- Prompt-injection defense. Untrusted inputs (story text, uploaded documents, scraped DOM, and tool output) are fenced as data, scanned for known override and exfiltration markers, and neutralized inline, following the OWASP LLM01 guidance.
- Deterministic test-strength grading. A static proxy for a mutation score asks, per test, whether it asserts user-visible state after each state-changing action, and flags assertion-free or tautological tests that would pass even if the feature broke.
- An eval harness, not vibes. Prompt and model changes are measured with a deterministic L1 scorer plus an L2 LLM-as-judge that deliberately uses a different model to avoid self-enhancement bias, gated in CI against a frozen baseline and a guard-regression suite that must stay green.

</details>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/ui/rule.dark.svg" /><img src="docs/brand/ui/rule.svg" width="95%" alt="" /></picture></p>

<a id="stack"></a>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/title/stack.dark.svg" /><img src="docs/brand/title/stack.svg" height="32" align="absmiddle" alt="Tech stack" /></picture></summary>

<p align="center">
  <img src="https://skillicons.dev/icons?i=nodejs,javascript,typescript&perline=15" height="46" align="absmiddle" alt="Node.js, JavaScript, TypeScript" />
  &nbsp;<img src="docs/brand/playwright.svg" height="46" align="absmiddle" alt="Playwright" />&nbsp;
  <img src="https://skillicons.dev/icons?i=azure,githubactions&perline=15" height="46" align="absmiddle" alt="Azure, GitHub Actions" />
</p>

| Layer | Tools |
| --- | --- |
| Platform server | Node.js 18+, ES modules, Express 4, WebSocket via ws, Multer uploads |
| Dashboard | A single-page browser panel that streams agent progress in real time |
| Model access | VS Code Language Model API through a companion extension (your Copilot models across Claude, GPT, and Gemini families), or the GitHub Models REST API; task-aware routing, response cache, cost metering |
| Agent pipeline | 18 agent definitions, 14 QA skills, 8 prompt playbooks; an orchestrator plus scoped tool-calling loops |
| Browser automation | Playwright driving the target project's own Chromium, with an allow-listed tool surface for the live walk |
| Generated output | Playwright and TypeScript suites, page objects, fixtures, log-in-once storageState auth |
| ALM integration | Azure DevOps REST API v7.0: fetch work items, parse acceptance criteria, create test cases, attach to a test plan; Azure CLI auth or PAT |
| Evaluation | Deterministic L1 scorer, L2 LLM-as-judge on a different model, guard-regression baseline; optional DSPy prompt optimization |
| Reporting | Traceability matrix, coverage and gap analysis, trust report, GitHub Actions or Azure Pipelines workflow, optional Postman collection |

<details>
<summary>Quality and guardrails, in detail</summary>

- Eval harness. An L1 scorer checks minimum case count, presence of each coverage kind, that every case has steps and an explicit expected result, unique titles, tagging, and must-mention topics. An L2 judge grades coverage, clarity, determinism, and relevance using a different model than the generator. CI gates against a saved baseline and a guard-regression fixture set.
- DSPy optimization. The scenario-designer prompt can be optimized with MIPROv2 over a small, app-agnostic golden set, using a metric that mirrors the production L1 scorer. A human ports any improvement behind a flag, only if the eval gate shows no regression.
- Deterministic validators. Spec linting, syntax and bracket checks, and the test-strength grade run without a model, so structural problems are caught cheaply.
- Injection defense. Untrusted content is fenced, detected, and defanged before it reaches a model, including output from any optional MCP server.

</details>

</details>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/ui/rule.dark.svg" /><img src="docs/brand/ui/rule.svg" width="95%" alt="" /></picture></p>

<a id="road"></a>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/title/road.dark.svg" /><img src="docs/brand/title/road.svg" height="32" align="absmiddle" alt="Roadmap" /></picture></summary>

Planned and clearly not yet shipped:

- Turn more advisory checks into enforced gates, so signals like the test-strength grade block a weak suite rather than only advising.
- Wire the optional Chrome DevTools MCP server into recon and the trust report by default, to capture console errors, failed requests, and Core Web Vitals the panel cannot see today.
- Add live API probing to complement the current contract parsing.
- Broaden the reconnaissance crawl to cover more UI states.
- Tighten the definition of a green run to account for skipped, flaky, and low-strength tests.
- Grow the evaluation golden set beyond the current small baseline.

</details>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/ui/rule.dark.svg" /><img src="docs/brand/ui/rule.svg" width="95%" alt="" /></picture></p>

<a id="talk"></a>

<p><picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/title/talk.dark.svg" /><img src="docs/brand/title/talk.svg" height="32" align="absmiddle" alt="Let's talk" /></picture></p>

<p align="center">
  <img src="docs/brand/sig.svg" width="150" alt="SK monogram" />
</p>

<p align="center">Currently exploring how agentic AI changes what a single quality engineer can own.</p>

<p align="center">QA Control Panel is a solo-built project in active development. The source is private, and I am glad to show it off. A live walkthrough or the scripted demo, just ask.</p>

<p align="center">
  <a href="https://www.linkedin.com/in/kucherko/"><img src="https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:vkucherko7@gmail.com"><img src="https://img.shields.io/badge/Email_me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>
