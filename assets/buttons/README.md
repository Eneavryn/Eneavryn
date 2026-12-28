# Profile button assets

These transparent SVG labels are embedded inside ordinary README links, making the icon-and-label graphic clickable.

## Design system

- Transparent background: no card, pill, border, panel, or trailing chevron.
- Exact Lucide outline icons from the upstream [Lucide icon set](https://github.com/lucide-icons/lucide).
- One dusty-blue accent (`#839BB8`) for icon strokes and square brackets.
- Dark slate text (`#4A586B`) for contrast.
- Uppercase, bold JetBrains Mono with system monospace fallbacks.
- 24 px canvas height with compact, label-specific widths.

## Icon mapping

| Asset | Lucide icon |
| --- | --- |
| `explore-projects.svg` | `folder-code` |
| `github-profile.svg` | `user-round` |
| `open-repository.svg` | `external-link` |
| `browse-repositories.svg` | `folders` |
| `take-a-look.svg` | `compass` |

## Customize

1. Change the visible label in both the `<title>` and the middle `<tspan>`.
2. Replace icon paths inside `<g>` with SVG path data from another Lucide icon, preserving the 24 × 24 coordinate system.
3. Change the shared accent or text colors in the SVG.
4. Update the SVG `width` and matching README image width when label length changes.
5. Keep the height at 24 px for consistency.

The buttons deliberately avoid background fills and outlines so they read as understated, high-contrast link controls rather than large CTA badges.
