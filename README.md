# Stock Analysis Framework Skill

This repository provides a reusable Codex / Agent Skill for generating
GPT-style bilingual stock analysis reports. When invoked by any
natural-language stock ticker analysis request, the skill is designed to
produce both a complete Chinese report and a complete English report using a
structured investment research framework.

This is a pure Skill repository. It does not include an app, demo, web UI, API
integration, database, Notion integration, or automated trading logic. It is
designed to teach Codex / Agents how to generate structured bilingual stock
analysis reports.

This Skill does not require an API key. It does not run an app. It does not
generate file downloads by default. When triggered in a Codex/GPT conversation,
it directly outputs the complete bilingual report in the conversation.

## What This Skill Does

- Generates complete Chinese and English stock analysis reports.
- Analyses a stock ticker using a fixed framework.
- Adds historical volatility attribution.
- Maps future catalysts to historical drivers.
- Reviews financial quality, valuation risk, and technical position.
- Applies A/B/C/D pool classification.
- Classifies long-term, swing, small watch position, or avoid account fit.
- Applies risk-control scoring.
- Reviews stock-report quality.
- Supports LLM prompt design for stock analysis.

## Default Output

When this skill is triggered by a stock ticker analysis request, the default
output should include:

1. 中文完整报告
2. English complete report

The user should not need to separately ask for English. The user should not
need to explicitly say `Use stock-analysis-framework`.

## Automatic Usage

After this skill is installed, users do not need to explicitly say
`Use stock-analysis-framework`. Any natural-language request that asks to
analyse, analyze, evaluate, review, classify, or generate a report for a stock
ticker should trigger this skill automatically.

Examples:

```text
分析 CDNS
帮我看一下 PLTR
Evaluate HOOD
Generate a full stock report for CRWD
Is OKLO suitable for long-term or swing trading?
```

Expected output:

1. A complete Chinese stock analysis report written in the conversation.
2. A complete English stock analysis report written in the conversation.

The English report must not be replaced with a placeholder, link, file
reference, or abbreviated draft.

## What This Skill Does Not Do

- Does not fetch live market data by itself.
- Does not call APIs.
- Does not require an API key.
- Does not run an app.
- Does not generate file downloads by default.
- Does not execute trades.
- Does not provide financial advice.
- Does not guarantee returns.
- Does not include Gradio or Streamlit.
- Does not include a runnable Python app.
- Does not include Notion or database integration.

## Installation

Copy this installable folder into your Codex skills directory or
project-specific skills directory:

```text
stock-analysis-framework/
├── SKILL.md
├── templates/
├── references/
└── examples/
```

The exact destination depends on your environment. Keep `SKILL.md` at the root
of the installed skill folder so its metadata can be discovered.

## Usage

```text
分析 CDNS
帮我看一下 PLTR
Evaluate HOOD
Generate a bilingual stock report for CRWD
Use the stock-analysis-framework skill to review this stock report and improve it.
```

## Required Input

The skill works best when the user provides at least:

- Ticker.
- Current price or data context, if available.
- Basic financial data, if available.
- Historical price moves, if available.
- News, filings, or earnings information, if available.

If only a ticker is provided, the skill should still generate a structured
bilingual analysis while clearly marking missing data and verification needs.

## Limitations

- If no live data is available, the report must mark data gaps.
- If no news or filings are available, historical volatility causes must be
  written as hypotheses.
- The skill must not invent specific news, filings, company announcements,
  orders, earnings dates, or analyst opinions.
- Output is for research and decision support only, not financial advice.
- Human review is required before any investment decision.

## Repository Structure

```text
stock-analysis-framework-skill/
├── README.md
├── LICENSE
├── .gitignore
├── AGENTS.md
└── stock-analysis-framework/
    ├── SKILL.md
    ├── templates/
    ├── references/
    └── examples/
```

- `SKILL.md`: Core skill instructions.
- `templates/`: Reusable Chinese, English, bilingual, context, and prompt templates.
- `references/`: Volatility, scoring, risk-control, and report-quality rules.
- `examples/`: Illustrative sample reports.

## License

MIT License. See [LICENSE](LICENSE).

