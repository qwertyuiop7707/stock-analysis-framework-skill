# Report Quality Checklist

## Good Report

A good report must:

- Automatically trigger for natural stock-ticker analysis requests.
- Directly output both complete Chinese and English reports in the conversation.
- Explain the core story.
- Separate verified facts from hypotheses.
- Clearly state verification needs.
- Provide qualitative framework-based analysis even when data is missing.
- Include historical volatility attribution.
- Include future catalyst mapping.
- Include financial-quality review.
- Include valuation status.
- Include technical position.
- Include key risks.
- Include a scoring table.
- Include final A/B/C/D classification.
- Include account-type classification.
- Include next-review triggers.
- Apply risk-control rules.
- Flag abnormal price events.
- Keep final decisions consistent across every section and both languages.
- Use the more conservative classification when uncertainty remains.
- Avoid mentioning API keys or app runtime logic in normal analysis output.
- Avoid presenting itself as financial advice.

## Bad Report

A bad report:

- Requires the user to write `Use stock-analysis-framework`.
- Outputs only one language by default.
- Mentions `OPENAI_API_KEY` when the user only asked for stock analysis.
- Says `LLM analysis unavailable`.
- Says `data-only draft`.
- Outputs an English-report placeholder instead of the full English report.
- Uses `Full generated draft` or a file reference instead of writing the full
  English report in the conversation.
- Gives inconsistent final-pool classifications.
- Generates file or download behavior when the user only asked for analysis.
- Sounds like an app fallback report rather than reasoning-based analysis.
- Only dumps data.
- Lacks historical volatility attribution.
- Leaves catalysts empty.
- Lacks a final pool or account type.
- Lacks risk-control adjustment.
- Ignores valuation risk or abnormal moves.
- Invents news or filings.
- Creates an app or code when the user only asked to analyse a stock.
- Presents output as financial advice.

## Consistency Check Rule

Before finalising the report, verify that these fields match across the Chinese
and English reports, final conclusions, and decision summaries:

- 结论池 / Final pool.
- 适合账户 / Suitable account.
- 当前动作 / Current action.
- 建议仓位 / Suggested position size.
- 一句话判断 / One-line judgment.

A summary that says `B池` while the final conclusion says `C池` is invalid. If
there is uncertainty, choose the more conservative classification and use it
consistently throughout both reports.

## English Report Completeness Rule

The English report must be a complete report, not a summary. Confirm that it
includes:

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

Reject labels, placeholders, links, file references, and collapsed English
sections.

## Trigger Behaviour Checklist

Correct behaviour:

- The skill activates for natural stock-ticker analysis requests.
- The user does not need to explicitly mention the skill name.
- Both complete reports are fully written in the conversation.
- The report follows the complete stock-analysis-framework structure.
- The response does not default to code unless the user asks for software
  implementation.
- The response does not provide financial advice.

Bad behaviour:

- Requires explicit Skill invocation.
- Outputs only one language by default.
- Outputs a shallow data summary.
- Creates an app or code for an analysis-only request.
- Treats output as financial advice.
- Ignores A/B/C/D pool classification.
- Ignores historical volatility attribution.
