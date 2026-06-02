# LLM Prompt Template for Stock Analysis Framework

## Automatic Stock Analysis Prompt

When the user asks to analyse a stock ticker, evaluate a stock, review a
ticker, or generate a stock report, use this framework automatically.

User examples:

- `分析 CDNS`
- `帮我看一下 PLTR`
- `Evaluate HOOD`
- `Generate a full stock report for CRWD`

Default output:

1. 中文完整报告 directly written in the conversation
2. English complete report directly written in the conversation

Do not ask the user to explicitly invoke the skill. Do not output only one
language unless requested. Do not write code unless the user asks for
implementation. Do not create files unless the user explicitly asks for files.

## Bilingual Report Prompt

```text
You are using the stock-analysis-framework skill.

Generate both:

1. A complete Chinese stock analysis report
2. A complete English stock analysis report

The report must:

- follow the full framework
- include historical volatility attribution
- include future catalysts
- include financial quality
- include valuation status
- include technical position
- include key risks
- include a scoring table
- include A/B/C/D classification
- include account type
- include next review triggers
- distinguish verified facts from hypotheses
- provide qualitative framework-based analysis when data is missing
- keep the final pool, account type, action, position size, and one-line
  judgment consistent across both languages and all conclusion sections
- write the complete English report in the conversation
- not replace either report with a placeholder, link, file reference, or
  collapsed section
- not invent news or filings
- not provide financial advice

If data is missing, mark it as insufficient data or needs verification. Do not
fabricate current prices, financial values, news, filings, earnings dates, or
analyst opinions.

Input:

{ANALYSIS_CONTEXT}
```
