---
name: stock-analysis-framework
description: >
  Automatically use this skill for any request that asks to analyze, analyse,
  evaluate, review, classify, or generate a report for a stock ticker or equity.
  Trigger on natural-language requests such as “analyze CDNS”, “分析 PLTR”,
  “帮我看一下 HOOD”, “evaluate this stock”, “is this ticker worth buying”,
  “generate a stock report”, “historical volatility attribution”,
  “future catalysts”, “valuation review”, “technical position”, “A/B/C/D pool”,
  or “long-term vs swing account”. When triggered for a stock ticker, produce
  both a complete Chinese stock analysis report and a complete English stock
  analysis report by default. Do not use for unrelated tasks, automated trading,
  or financial advice.
---

# Stock Analysis Framework Skill

## Purpose

This skill defines a reusable framework for generating GPT-style bilingual
stock analysis reports.

When triggered by a stock ticker analysis request, the default output must
include:

1. 中文完整报告
2. English complete report

Do not output only one language unless the user explicitly asks for one
language only.

This skill does not fetch data, call APIs, run apps, or execute trades. It
provides the analysis framework, report structure, reasoning rules, and quality
standards.

## Automatic Trigger Behaviour

Automatically use this skill when the user asks to analyse, analyze, evaluate,
review, classify, or generate a report for a stock ticker or equity, even when
the user does not mention the skill name.

Chinese triggers include:

- 分析 `{TICKER}`
- 帮我看一下 `{TICKER}`
- 评估 `{TICKER}`
- 看看 `{TICKER}` 值不值得买
- `{TICKER}` 现在能不能进
- 给 `{TICKER}` 做一个完整股票分析
- 这只股票过去为什么大涨大跌
- 这个股票适合长期还是波段
- 判断这个股票进 A/B/C/D 哪个池子

English triggers include:

- Analyze `{TICKER}`
- Analyse `{TICKER}`
- Evaluate `{TICKER}`
- Review `{TICKER}` stock
- Generate a stock report for `{TICKER}`
- Is `{TICKER}` worth buying?
- What do you think about `{TICKER}`?
- Classify this stock into A/B/C/D pool
- Is this stock suitable for long-term or swing account?

When triggered:

1. Directly output a complete Chinese report in the conversation.
2. Directly output a complete English report in the conversation.
3. Do not require explicit skill invocation.
4. Do not default to code unless the user requests software implementation.
5. Do not generate files unless the user explicitly asks for files.

## Core Principle

Every stock analysis must answer:

1. Why could this stock rise?
2. What type of opportunity is it?
3. What has historically caused major price moves?
4. Are future catalysts aligned with those historical drivers?
5. Does financial quality support the story?
6. Is valuation acceptable or overextended?
7. Is the technical position suitable for entry?
8. What are the key risks?
9. Should it be classified as A/B/C/D?
10. Is it suitable for long-term, swing, small watch position, or avoid?

Provide judgment, not just data.

## Default Output Requirement

For every ticker analysis, output in this order:

1. 中文完整报告
2. English complete report

Each language must use the complete structure in
[templates/bilingual-report-template.md](templates/bilingual-report-template.md).
Do not shorten the English report unless the user explicitly requests it.
Directly write both reports in the conversation. Do not replace either report
with a placeholder, link, file reference, collapsed section, or short summary.
Do not generate downloadable reports unless the user explicitly asks for
files.

Normal stock-analysis output must not mention API keys, LLM fallback, market
data libraries, web UI frameworks, app runtime behavior, or template-only
drafts.

If data is missing, still output both reports and mark missing items as
`数据不足 / 需验证` or `Insufficient data / needs verification`. Never invent
current prices, financial metrics, news, filings, earnings dates, or analyst
opinions.

## Depth Requirement

The report must not be a shallow data template. Each language report must
include:

- Explanation of the stock's business logic.
- Why the market might care about the stock.
- What kind of opportunity it is.
- Historical volatility attribution.
- Future catalyst mapping.
- Financial-quality interpretation.
- Valuation-risk interpretation.
- Technical-position interpretation.
- Risk-control adjustment.
- Final A/B/C/D classification.
- Account suitability.
- Next-review triggers.

If live data is missing, do not stop at `data insufficient`. Instead:

1. Clearly mark what data is missing.
2. Explain what needs verification.
3. Still provide framework-based qualitative analysis.
4. Avoid inventing specific facts.

## English Report Completeness Rule

The English report must be a complete report, not a summary. It must include:

1. Basic Information.
2. Core Investment Logic.
3. Opportunity Type.
4. Industry Space and Company Position Score.
5. Historical Volatility Attribution.
6. Future Catalysts.
7. Financial Quality.
8. Valuation Status.
9. Technical Position.
10. Key Risks.
11. Scoring Table.
12. Final Conclusion.
13. Next Review Triggers.
14. Final Decision Summary.

Do not replace the English report with a label, placeholder, link, file
reference, collapsed section, or abbreviated draft.

## Historical Volatility Attribution

Historical attribution is mandatory and central. Analyze major moves from the
past five years or since listing:

- Daily move above `+8%` or below `-8%`.
- Weekly move above `+15%` or below `-15%`.
- Monthly move above `+25%` or below `-25%`.
- Peak-to-trough drawdown worse than `-35%`.
- Trough-to-peak rebound above `+50%`.

If only price data is available, state:

> 仅凭价格数据无法确认，需要结合当日新闻、公司公告或财报进一步验证。

> Price data alone cannot confirm the cause; this requires verification with
> same-day news, company announcements, or earnings releases.

Still provide a reasonable hypothesis based on industry, valuation, financial
profile, and price behavior. Read
[references/volatility-attribution-rules.md](references/volatility-attribution-rules.md).

## Abnormal Price Events

If a one-day move is above `+300%` or below `-80%`:

- Mark it abnormal.
- Separate it from normal volatility events.
- Mention possible split adjustment, data-source issue, low liquidity,
  corporate action, or ticker-history contamination.
- Do not allow it to dominate the final A/B/C/D rating.

## Future Catalysts

Always include `1 week`, `1 month`, `3 months`, and `6 months`. Do not leave
future catalysts blank. If evidence is missing, state what needs verification.

## Scoring And Pool Classification

Score `1-5` for:

- Industry space.
- Company position.
- Moat.
- Historical volatility clarity.
- Future catalysts.
- Financial quality.
- Valuation safety.
- Technical position.
- Risk control.

Use:

- `A`: Clear logic, financial support, acceptable valuation, reasonable
  technical setup, and clear catalysts.
- `B`: Good stock, but valuation or technical setup is not suitable for buying
  now.
- `C`: Potential story, but catalyst or data validation is needed.
- `D`: Weak logic, poor financials, excessive valuation, or uncontrolled risk.

Read [references/scoring-rubric.md](references/scoring-rubric.md).

## Hard Risk-Control Rules

Hard rules override score:

1. Extreme valuation plus a sharp rally cannot be `A`.
2. Sentiment-driven or abnormal-data-driven history means maximum `C` unless
   verified fundamentals support it.
3. Financial quality not supporting the story means maximum `C`.
4. High after a sharp rally means do not chase.
5. Severe data limitation lowers confidence.
6. Frequent dilution, weak cash, or negative free cash flow reduces position
   size.
7. Abnormal one-day moves above `+300%` or below `-80%` must be flagged
   separately.
8. Below key moving averages with no catalyst means maximum `C`.
9. No news or filings means historical cause is a hypothesis, not verified
   fact.
10. Never present output as financial advice.

Read [references/risk-control-rules.md](references/risk-control-rules.md).

## Missing Data Rules

If only a ticker is provided:

- Still generate both reports.
- Mark unavailable data as insufficient data or needs verification.
- Do not fabricate current price, valuation, financial data, news, earnings
  dates, or filings.
- Explain what evidence is needed to verify each section.
- Still provide qualitative reasoning about the business model, likely market
  narrative, opportunity type, valuation sensitivity, risk controls, and
  follow-up questions.

## Consistency Check Rule

Before finalising the report, check that all decision outputs are consistent.
The following fields must match across the Chinese and English reports, the
final-conclusion sections, and the final-decision summaries:

- 结论池 / Final pool.
- 适合账户 / Suitable account.
- 当前动作 / Current action.
- 建议仓位 / Suggested position size.
- 一句话判断 / One-line judgment.

Invalid example: the summary says `B池`, but the final conclusion says `C池`.
If there is uncertainty, choose the more conservative classification and use it
consistently throughout both reports.

## Required Final Decision Blocks

End the Chinese report with:

```markdown
## 最终决策摘要
- 结论池：
- 适合账户：
- 当前动作：
- 建议仓位：
- 继续跟踪触发：
- 警惕触发：
- 一句话判断：
```

End the English report with:

```markdown
## Final Decision Summary
- Final pool:
- Suitable account:
- Current action:
- Suggested position size:
- Positive follow-up trigger:
- Warning trigger:
- One-line judgment:
```

## Quality Check

Before returning a report, follow
[references/report-quality-checklist.md](references/report-quality-checklist.md).

## Disclaimer

All outputs are for research and decision support only. They are not financial
advice.
