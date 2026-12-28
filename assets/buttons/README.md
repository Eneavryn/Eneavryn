# Profile button assets

These are transparent, self-contained SVG link labels. The README wraps each image in a normal Markdown/HTML link, so the entire icon-and-label area is clickable.

## Design system

- No background, border, pill, card, or trailing chevron.
- One dusty-blue accent (`#839BB8`) for Lucide-style outline icons and square brackets.
- Dark slate label text (`#4A586B`) for contrast.
- Uppercase, bold JetBrains Mono with system monospace fallbacks.
- 24 px canvas height; each SVG has a width tuned to its label.
- One consistent treatment across every action.

## Customize

Edit the corresponding SVG:

1. Change the visible label in both `<title>` and the middle `<tspan>`.
2. Change the icon by replacing the paths inside `<g>` with Lucide SVG path data. Keep the 24 × 24 viewBox coordinates.
3. Update the accent or text colors in the SVG.
4. Adjust `width`, the SVG `viewBox`, and the README image width together if the label length changes.
5. Keep the height at 24 px unless the whole button system is intentionally redesigned.

The design deliberately avoids background fills and borders so the labels feel like understated navigation links rather than large CTA badges.
