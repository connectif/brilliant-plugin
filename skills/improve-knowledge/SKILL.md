---
name: improve-knowledge
description: Reviews and improves the Brilliant store knowledge base. It finds what shoppers ask that the store assistant could not answer, flags knowledge items that failed or need fixing, and drafts or adds knowledge texts. Use whenever the merchant asks to add, write or paste text into the knowledge, review the knowledge base and say what to fix or add, see knowledge gaps or unanswered questions, even when the connection can only read or several stores are reachable. Spanish - "mejora la base de conocimiento", "revisa mi base de conocimiento y dime qué arreglar", "añade este texto al conocimiento", "qué preguntas no sabe responder el asistente", "qué debería añadir", "preguntas sin respuesta". English - "improve the knowledge base", "review my knowledge base", "add this text to the knowledge", "what can the store assistant not answer", "knowledge gaps".
---

# Improve the knowledge base

1. Call `list_questions` with `answered: false` for the period and read more pages while the questions stay useful. `question` is how the store assistant phrased its lookup; `shopperMessage` is the shopper's own words.
2. Group the questions by theme and count them per theme from the list. Open a few representative chats with `get_chat` to see what was answered.
3. Call `list_knowledge` once (report items with status `error` to the merchant, they help nobody), then `get_knowledge` on the closest items so nothing is duplicated. Decide per theme: missing, incomplete text, or wrong answer despite having knowledge.
4. Draft the texts following the [knowledge text rules](references/limits.md).
5. Show a prioritised list: theme, number of questions, two example questions, and the full draft with its name and description. Mark every fact you do not know (shipping times, returns, prices, policies) as "to confirm" and never invent it.
6. Ask which drafts to add. After approval of the exact text, call `add_knowledge`, one text at a time.
