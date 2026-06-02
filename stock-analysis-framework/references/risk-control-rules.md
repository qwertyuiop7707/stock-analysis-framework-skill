# Risk-Control Rules

Hard rules override scoring:

1. Extreme valuation plus a sharp rally cannot receive `A`.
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
10. Do not chase the first large green candle after a news-driven spike.
11. Do not treat abnormal price events as normal catalysts.
12. Never present outputs as financial advice.

## Examples

| Situation | Required treatment |
| --- | --- |
| High valuation plus sharp rally | `B` at best; wait for a better setup |
| Weak financials | `C` at best |
| Abnormal data | Isolate and require manual verification |
| Below 200DMA without catalyst | `C` at best |
| No news or filing data | Lower confidence and mark attribution as hypotheses |

All output is for research and decision support only, not financial advice.
