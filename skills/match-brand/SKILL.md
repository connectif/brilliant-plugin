---
name: match-brand
description: Restyles the Brilliant shopper widget so it matches the store brand (colours, corners, logo), checking text contrast. Use when the merchant wants the chat to look like their store. Spanish - "adapta el widget a mi marca", "que el asistente tenga los colores de mi tienda", "cambia el diseño del chat", "no pega con mi tema". English - "match the widget to my brand", "use my store colors", "restyle the store assistant".
---

# Match the widget to the brand

1. Call `get_design`. It returns `design` (what the widget uses now), `guide` (what each field controls) and `brand` (colours, button and card radii, fonts and logo read from the store's main theme). `brand` may be null: `brandError` says why. Tell the merchant and ask for the colours they want instead of guessing.
2. Compare brand with design and propose only changes that make a visible difference: the brand colour (`variables.primary500`), button and card radii, the logo. Fonts cannot be set in the design: say so if the brand has distinctive fonts.
3. Show a table of field, before and after. Check contrast with [references/contrast.md](references/contrast.md): each listed pair must reach 4.5:1 (WCAG AA). If a pair fails, propose a darker or lighter value and say so.
4. After the merchant approves the exact changes, call `update_design` with just those fields and show the before and after it returns.
