# Project Guidance

This repository contains a pure Codex / Agent Skill for bilingual stock analysis.

When editing this repository:

- Keep it as a pure skill repository.
- Do not add apps, demos, Gradio, Streamlit, API clients, databases, Notion integrations, scheduled jobs, or automated trading logic unless explicitly requested.
- Preserve the stock-analysis-framework/ folder as the installable skill folder.
- Preserve the default behavior: when triggered by a stock ticker analysis request, the skill should produce both a complete Chinese report and a complete English report.
- Write both complete reports directly in the conversation unless the user explicitly requests files.
- Keep final pool, account type, action, position size, and one-line judgment consistent across both languages and every conclusion section.
- Provide framework-based qualitative analysis when data is missing.
- Preserve automatic trigger behaviour for natural-language stock analysis requests.
- Preserve bilingual Chinese/English report support.
- Preserve historical volatility attribution as a core feature.
- Preserve future catalyst mapping.
- Preserve A/B/C/D pool classification.
- Preserve account type classification.
- Preserve strict risk-control rules.
- Preserve the distinction between verified facts and hypotheses.
- Do not include real API keys.
- Do not present outputs as financial advice.

When improving the skill:

- Put core instructions in SKILL.md.
- Put long templates in templates/.
- Put detailed reference rules in references/.
- Put sample outputs in examples/.
- Keep README clear for public GitHub users.
