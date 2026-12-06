# Weekly GTM Report Card

Turns your weekly GTM sync into one consistent report card: headline, funnel, changes, drivers, risks, and actions.

## What it does

A weekly GTM meeting needs one page that says what happened, why, and what to do next — not five
dashboards and a debate about whose number is right. This skill produces a **recurring weekly report
card**: the headline, funnel table, what changed against last week, likely drivers, risks, and a short
action list with owners. It exists because weekly reviews drift into status updates; the report card
forces a narrative tied to the dashboard definitions and refuses to fill gaps with invented numbers.

## When to use

**Use when:**
- A weekly GTM or pipeline meeting needs one consistent page.
- The team has a funnel definition and wants the week narrated against it.
- Several people bring conflicting numbers and need a reconciled view.
- A founder wants a repeatable weekly rhythm instead of ad-hoc updates.

**Do not use when:**
- There is no funnel definition; build `funnel-dashboard-spec` first.
- The user wants records audited and fixed; use `pipeline-hygiene-review`.
- The user wants a client-facing monthly report. Use `monthly-client-report`.
- The user wants a deep system diagnosis. Use `gtm-systems-audit`.

Trigger phrases: "write our weekly GTM report", "summarise this week's pipeline", "our weekly
review", "what changed this week", "prep the Monday report".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/weekly-gtm-report-card` | `.claude/skills/weekly-gtm-report-card` |
| OpenAI Codex | `~/.agents/skills/weekly-gtm-report-card` | `.agents/skills/weekly-gtm-report-card` |
| OpenCode | `~/.config/opencode/skills/weekly-gtm-report-card` | `.opencode/skills/weekly-gtm-report-card` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/weekly-gtm-report-card.git ~/.claude/skills/weekly-gtm-report-card
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/weekly-gtm-report-card.git ~/.agents/skills/weekly-gtm-report-card
```

Older Codex builds read `~/.codex/skills/weekly-gtm-report-card` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/weekly-gtm-report-card.git ~/.config/opencode/skills/weekly-gtm-report-card
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

A one-page report card with labelled sections:

```
## Headline
## Funnel This Week
## What Changed
## Drivers
## Risks
## Actions
## Data Quality
## Sources
```

Worked example (fictional, illustrative): **Langkah Systems Sdn Bhd**, a fictional Kuala Lumpur SaaS
team, reviews week 49. All figures below are illustrative, generated for this example.

| Stage | Last week | This week | Change |
|---|---|---|---|
| Qualified leads | 40 | 46 | +6 |
| Demos | 12 | 10 | -2 |
| Proposals | 5 | 6 | +1 |
| Closed won | 2 | 1 | -1 |

Headline: more qualified leads, fewer demos. Driver: a public holiday shortened selling days
(evidence: calendar) plus a slow lead-response queue (hypothesis, to verify). Action: sales lead to
clear the queue by Tuesday.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 10/10 cases (mean score 93.5) on 2026-12-06.

## Regional notes

Malaysia-first: use Malaysian weeks, public holidays, and RM. A short week around a major holiday is
not automatically a decline; note the context.

PDPA: report aggregates, not named personal data. Minimise fields in the weekly export and do not
send personal data to a third-party tool without a lawful basis; redact identifiers first.

**Portability notes (SEA):** working weeks, holidays, and data-protection law change by country;
keep the cadence and swap local references.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
