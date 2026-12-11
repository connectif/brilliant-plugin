---
name: improve-knowledge
description: Finds what shoppers ask that the Brilliant store assistant could not answer from the store knowledge, and drafts the knowledge texts to add. Use when the merchant asks to improve the knowledge base, see knowledge gaps or unanswered questions, or add knowledge. Spanish - "mejora la base de conocimiento", "qué preguntas no sabe responder el asistente", "qué debería añadir al conocimiento", "preguntas sin respuesta". English - "improve the knowledge base", "what can't the store assistant answer", "knowledge gaps", "add knowledge".
---

# Improve the knowledge base

1. Call `list_questions` with `answered: false` for the period and read more pages while the questions stay useful. `question` is how the store assistant phrased its lookup; `shopperMessage` is the shopper's own words.
2. Group the questions by theme and count them per theme from the list. Open a few representative chats with `get_chat` to see what was answered.
3. Call `list_knowledge` once (report items with status `error` to the merchant, they help nobody), then `get_knowledge` on the closest items so nothing is duplicated. Decide per theme: missing, incomplete text, or wrong answer despite having knowledge.
4. Draft the texts following [references/limits.md](references/limits.md).
5. Show a prioritised list: theme, number of questions, two example questions, and the full draft with its name and description. Mark every fact you do not know (shipping times, returns, prices, policies) as "to confirm" and never invent it.
6. Ask which drafts to add. After approval of the exact text, call `add_knowledge`, one text at a time.
