---
name: analytics-report
description: Produces a short report of the Brilliant metrics for a period compared with the previous one, with the main findings and one action each. Use when the merchant asks how Brilliant is doing. Spanish - "cómo va Brilliant", "dame un informe de métricas", "resultados del último mes", "conversión del asistente". English - "how is Brilliant doing", "metrics report", "performance last month", "conversion rate".
---

# Metrics report

1. Call `get_analytics` for the period with `compareTo: "previous-period"` (`startDate` and `endDate` in ISO 8601).
2. Only if the merchant wants example messages per result, call `count_chats` with `groupBy: "result"`. Use it for its sample messages, never for counts: counts come from `get_analytics` (`chatStatistics`).
3. Deliver a short report:
    - purchases and their amount, conversion rate, share of assisted purchases, chats started;
    - the funnel: chats, products visited, added to cart, assisted purchases;
    - what changed against the previous period, with the percentages from the tool;
    - the splits by device and entry point, how chats end and how long they last.
4. Highlight the three most important findings, positive or negative, with one recommended action each. If a metric has no previous-period value, say so instead of comparing.
