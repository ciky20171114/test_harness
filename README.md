# Helix

**Helix** is an AI-native test automation framework built on [Harness Engineering](https://openai.com/index/harness-engineering/) principles. It turns acceptance criteria in a Spec document into executable E2E tests — and keeps them healthy through a self-healing feedback loop.

> Spec → Test Cases → YAML Scripts → Execution → Reporting → Root Cause Analysis → Auto-fix → Re-run

---

## Why Helix

Traditional test harnesses require engineers to manually write locators, maintain selectors, and triage failures. Helix replaces that with:

- **AI-generated scripts** from plain-language test cases
- **Natural language locators** — no CSS/XPath, no selector drift
- **Root cause classification** instead of just "test failed"
- **Auto-repair** for script issues and flaky tests
- **Observability** across runs to guide harness improvement

---

## Architecture

Helix is organized as a pipeline of single-responsibility skills, connected by a `.pipeline-state.json` contract file.

```
┌──────────────────────────────────────────────────────────────────────┐
│  HARNESS LAYER            SKILL                   ROLE               │
├──────────────────────────────────────────────────────────────────────┤
│  Spec Ingestion Layer   │ spec-to-testcase      │ Spec → Test Cases  │
│  AI Generation Layer    │ gen-midscene-yaml     │ Cases → YAML       │
│  Configuration Layer    │ env-specialist        │ Environment Gate   │
│  Execution Driver       │ exec-midscene-yaml    │ Run Tests          │
│  Reporting Pipeline     │ parse-midscene-report │ HTML → Summary     │
│  Self-Healing Layer     │ analyze-test-failure  │ Root Cause + Fix   │
│  Observability Layer    │ pipeline-report       │ Trend Analysis     │
└──────────────────────────────────────────────────────────────────────┘
```

Full pipeline:
```
spec-to-testcase → gen-midscene-yaml → env-specialist → exec-midscene-yaml → parse-midscene-report → analyze-test-failure
```

---

## Skills

| Skill | Description |
|-------|-------------|
| [`spec-to-testcase`](spec-to-testcase/skill.md) | Parses acceptance criteria from a Spec doc and generates structured manual test cases (P1 functional / P2 boundary), with coverage and verifiability checks |
| [`gen-midscene-yaml`](gen-specialist/gen-midscene-yaml.md) | Converts manual test cases into [Midscene](https://midscenejs.com) YAML automation scripts, with a 4-item lint gate including `aiAssert` quality check |
| [`env-specialist`](env-specialist/skill.md) | Pre-execution environment gate: validates `@midscene/cli`, AI model key, YAML file, and CDP port |
| [`exec-midscene-yaml`](exec-specialist/exec-midscene-yaml.md) | Executes Midscene YAML scripts via CDP, records raw results without judgment |
| [`parse-midscene-report`](parse-midscene-report/skill.md) | Parses Midscene HTML reports into structured Markdown summaries with pass/fail details |
| [`analyze-test-failure`](analyze-test-failure/skill.md) | Classifies failures into TYPE-1~5, auto-fixes script issues, outputs bug reports, triggers re-runs |
| [`midscene-test-pipeline`](midscene-test-pipeline/skill.md) | Orchestrator that chains all skills into a full pipeline with run archiving and state management |
| [`pipeline-report`](pipeline-report/skill.md) | Scans historical runs and generates quality trend reports with Harness improvement suggestions |

---

## Failure Classification

`analyze-test-failure` classifies every failure before acting on it:

| Type | Definition | Action |
|------|-----------|--------|
| TYPE-1 Script Issue | Wrong description, bad step order, over-strict assertion | Auto-fix YAML, trigger re-run |
| TYPE-2 Product Bug | Script correct, feature broken | Output bug report |
| TYPE-3 Flaky (high confidence ≥70%) | Pure timeout / animation / unstable locator | Tune sleep/waitFor, trigger re-run |
| TYPE-3 Flaky (low confidence <70%) | Timeout + functional assertion failure | Flag as `[FLAKY?]`, suggest manual re-run |
| TYPE-4 Environment Issue | URL unreachable, API key invalid, browser crash | Output troubleshooting guide |
| TYPE-5 Design Issue | Asserting dynamic data, oversized task scope | Output redesign suggestion |

Auto re-run triggers on TYPE-1 and TYPE-3 (high confidence) fixes, max 2 rounds per pipeline run.

---

## Prerequisites

Helix is a workflow layer on top of [Midscene.js](https://github.com/web-infra-dev/midscene). You need Midscene installed and configured before running any pipeline.

- Node.js 18+
- [`@midscene/cli`](https://midscenejs.com) — `npm i -g @midscene/cli`
- An AI model key: `OPENAI_API_KEY` or `ANTHROPIC_API_KEY`
- For CDP mode: SLBrowser or any Chromium with remote debugging enabled on port 9222

---

## Quick Start

### Full pipeline from a Spec document

```
/midscene-test-pipeline --from phase0 --spec ./specs/your-feature.md --url https://your-app.com
```

### From manual test cases

```
/midscene-test-pipeline --url https://your-app.com
# then paste your test cases
```

### From an existing YAML script

```
/midscene-test-pipeline --from phase2 --yaml ./tc_login.yaml
```

### From an existing HTML report

```
/midscene-test-pipeline --from phase3 --html ./midscene_run/report/tc_login.html
```

### View quality trends

```
/pipeline-report
```

---

## Artifacts

Each pipeline run is archived under a unique `run_id` (`YYYYMMDD-HHMM`). Re-runs create a new `run_id` — history is never overwritten.

```
midscene_run/
  runs/
    20260413-1430/
      tc_login.md             ← Phase 0: test cases from Spec
      tc_login.yaml           ← Phase 1: generated YAML script
      report.html             ← Phase 2: execution report
      report.md               ← Phase 3: Markdown summary
      failure-analysis.md     ← Phase 4: root cause analysis
      .pipeline-state.json    ← inter-phase contract
  pipeline-report-20260413-1500.md  ← observability report
```

---

## How to Contribute

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Acknowledgements

Helix is built on top of **[Midscene.js](https://github.com/web-infra-dev/midscene)** — an AI-powered, vision-driven UI automation framework by Bytedance. All test script generation, execution, and report parsing in Helix depend on Midscene's CLI and APIs.

Midscene.js is licensed under the [MIT License](https://github.com/web-infra-dev/midscene/blob/main/LICENSE). Copyright (c) 2024-present Bytedance, Inc. and its affiliates.

If you use Helix in research or a project that builds on Midscene's capabilities, please also cite Midscene.js per their request:

```bibtex
@software{Midscene.js,
  author = {Xiao Zhou, Tao Yu, YiBing Lin},
  title = {Midscene.js: Your AI Operator for Web, Android, iOS, Automation & Testing.},
  year = {2025},
  publisher = {GitHub},
  url = {https://github.com/web-infra-dev/midscene}
}
```

---

## License

[CC BY 4.0](LICENSE) — free to use, modify, and distribute with attribution.
