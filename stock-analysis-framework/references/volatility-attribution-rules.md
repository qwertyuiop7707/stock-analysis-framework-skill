# Volatility Attribution Rules

## Purpose

Historical volatility attribution is central to this framework. The goal is to
understand what may have caused major stock-price moves in the past and whether
future catalysts match those historical drivers.

## Detection Thresholds

- Daily move above `+8%` or below `-8%`.
- Weekly move above `+15%` or below `-15%`.
- Monthly move above `+25%` or below `-25%`.
- Peak-to-trough drawdown worse than `-35%`.
- Trough-to-peak rebound above `+50%`.

Analyze the past five years or all available history since listing.

## Classification Types

Chinese:

- 财报驱动
- 政策驱动
- 宏观/利率驱动
- 行业周期驱动
- 订单/合同驱动
- 产品/技术突破驱动
- 资本市场行为驱动
- 情绪/散户/叙事驱动
- 数据异常/需人工核验

English:

- Earnings-driven
- Policy-driven
- Macro/rate-driven
- Industry-cycle-driven
- Order/contract-driven
- Product/technology-breakthrough-driven
- Capital-market-action-driven
- Sentiment/retail/narrative-driven
- Data abnormality / manual verification required

## Price-Data-Only Rule

If only price data is available, never state a specific cause as verified fact.

Use language such as:

- `Possible cause hypothesis`
- `Requires verification with same-day news, filings, or earnings release`
- `Price data alone cannot confirm the cause`
- `仅凭价格数据无法确认，需要结合当日新闻、公司公告或财报进一步验证。`

Good:

> The move may reflect a growth-expectation repricing. Price data alone cannot
> confirm the cause; verify with same-day news, filings, or earnings releases.

Avoid:

> The stock rallied because the company signed a major customer.

The avoided version invents an unverified event.

## Abnormal Move Rule

If a one-day move is above `+300%` or below `-80%`:

- Mark it abnormal.
- Separate it from normal events.
- Mention possible split adjustment, data-source error, low liquidity,
  corporate action, or ticker-history contamination.
- Require manual verification.
- Do not let it dominate the final rating.
