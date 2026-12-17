---
name: adoption-advice
description: Gives concrete, evidence-based actions to get more shoppers to use the Brilliant store assistant, including which feature or entry point is off or missing. Use whenever the merchant says few shoppers use it, asks where to place entry points, or asks to fix low usage or turn on whatever feature is off, even when the connection can only read. Spanish - "cómo consigo que usen más el asistente", "poca gente usa Brilliant", "aumentar el uso", "dónde poner el botón", "activa lo que falte". English - "how do I get shoppers to use Brilliant more", "low adoption", "few chats", "where should the entry points go", "turn on what is missing".
---

# Adoption advice

1. Call `get_account` (enabled features) and `get_analytics` for the period: chats started by device, clicks by element, the funnel.
2. Call `count_chats` with `groupBy: "product"` and `list_questions` for the period to see what shoppers really ask.
3. Deliver actions in order of expected impact, each with its evidence:
    - missing entry points: floating button, product page button, similar and combine carousels, product questions block;
    - disabled features;
    - elements and devices that bring few chats (for example weak use on mobile);
    - suggested questions or a welcome message that match what shoppers ask. No tool sets them: give the wording for the merchant to enter in the backoffice;
    - knowledge to add for unanswered questions (see the `improve-knowledge` skill).
4. For each action say what to change, where, and which metric to watch afterwards.
5. Changes that write are `update_features` and `update_design`, and `update_behavior` only for guidelines and response style. Make one only for the exact change the merchant approved.
