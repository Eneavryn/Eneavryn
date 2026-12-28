# Profile button assets

These buttons are self-contained SVG images embedded inside normal README links. The SVG is the design surface; the surrounding Markdown anchor makes the entire graphic clickable.

## Visual system

- **Shape:** 38 px-high rounded rectangle, 9 px corner radius, thin 1.2 px outline.
- **Typography:** uppercase, bold 11.2 px JetBrains Mono with system monospace fallbacks.
- **Iconography:** Lucide-style 16 px outline icons, with a small trailing chevron.
- **Text:** dark slate for contrast; no brackets or standalone label-only images.

## Palette

| Variant | Background | Border | Icon / chevron | Text |
| --- | --- | --- | --- | --- |
| Dusty blue | `#EAF1F8` | `#B9CDE1` | `#6D91B9` | `#405166` |
| Soft lavender | `#F0EAF7` | `#D0C0E0` | `#987BB8` | `#4B4058` |
| Sage | `#EAF2EC` | `#C1D4C6` | `#6F9C7B` | `#405448` |

## How to customize

Edit each SVG in this directory:

1. Change the label in both the `<title>` and `<text>` elements.
2. Change the canvas width in `width` and `viewBox`; keep the height at `38`.
3. Tune the palette by editing the `fill`, `stroke`, and text color values on the outer `<rect>`, icon group, and text.
4. Replace the icon paths inside the first `<g>` with another Lucide outline icon. Keep the group transform and stroke settings to preserve alignment.
5. Adjust the label's x-position or font size only when the new text needs more room.

The README controls displayed image size with the `width` and `height` attributes on each `<img>`. Keep those in sync with the SVG dimensions to avoid scaling inconsistencies.

Use repository-relative paths (for example, `assets/buttons/open-repository.svg`) so the assets remain versioned with the profile README.
