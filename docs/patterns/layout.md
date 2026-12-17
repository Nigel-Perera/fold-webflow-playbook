# Layout patterns

## Repeated cards

Fold Projects uses `u-grid-autofit` on its CMS list and `u-flex-horizontal-wrap` on its filter row. Autofit suits repeated items with a shared minimum width. Wrapping flex lets items with variable labels break onto another line.

For equal-height Kolamba venue cards, stretch the outer grid items, give the inner content stack room to grow, and group the address and Explore as a footer with automatic top margin. Check with descriptions of unequal length and at the point the grid stacks.

## Image and copy

Use the native Lumos Layout component for two-column placement. Use vertical flex and Lumos gaps inside the copy column. Check both the image variant and the Layout column that contains it. A parent with its own height, aspect ratio, radius and overflow clipping can determine the visible image frame. Inspect both layers before making an instance-scoped adjustment.
