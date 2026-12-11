# Contrast check

For each hex colour, convert each channel c (0-255) to c/255, then to linear: if c <= 0.03928 use c/12.92, otherwise ((c+0.055)/1.055)^2.4. Luminance L = 0.2126 R + 0.7152 G + 0.0722 B.

Ratio = (L_lighter + 0.05) / (L_darker + 0.05).

Pairs to check after a change (minimum 4.5:1 for text):

- `variables.mainButtonColor` (icon and text of the floating button) on `variables.primary500`, the button background.
- `variables.productIconColor` (icon of the product page button) on `variables.primary500`. When `variables.productIconTransparentBackground` is set the icon sits on the store page instead, so check it against the page background the merchant gives.
- `variables.secondaryGray500` (secondary text) on `variables.homeBackground`.
