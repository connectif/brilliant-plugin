---
name: product-questions
description: Reports which products shoppers ask the Brilliant store assistant about most and what they ask, grouped by theme, with what shoppers do afterwards. Use whenever the merchant wants to know what customers ask about products, even if the same message also asks for a change to the store such as adding knowledge. Spanish - "qué productos preguntan más", "qué preguntan los clientes", "productos más consultados", "informe de preguntas por producto". English - "which products do shoppers ask about", "what do customers ask", "most asked products", "product questions report".
---

# Product questions report

1. Call `count_chats` with `groupBy: "product"` for the period. Quote the counts as returned. Its sample first messages are only for spotting themes, never for counts.
2. For the top products call `list_chats` with `productId` (and `results` when useful) and open a few chats with `get_chat`. `list_questions` `search` matches the wording of the store assistant's lookup, not product names, so searching it by product name is best effort: rely on `list_chats`.
3. Call `count_chats` with `groupBy: "result"` and the same `productId` to show what shoppers do per product: buy, add to cart, visit or leave.
4. Deliver:
    - the top products with chat count and result;
    - what shoppers ask, by theme (sizes, materials, shipping, compatibility, price, stock), one example message each, worded "in the chats read" when it comes from a sample;
    - the questions the store knowledge could not answer (`list_questions` with `answered: false`).
5. Finish with three or four concrete suggestions: product page content, knowledge to add (see the `improve-knowledge` skill), products to highlight.
