# Layout patterns

## Source precedence

1. Use the creator-built [Lumos clone](https://webflow.com/design/lumos-clone-e8d333) and the [official Lumos documentation](https://timothyricks.notion.site/Lumos-Framework-6d1139068f7442d49494ec3b581cf09d) as the primary references for Lumos methodology. Confirm the relevant component, variant, property, and behavior in the target site’s installed starter. Selected settings and the Home Navigator were verified in the signed-in Designer on 2026-12-17. Confirm the clone version and any other settings before transferring them.
2. Treat Fold 2026 as a project example built by Nigel. Reuse a Fold pattern only after confirming it agrees with the creator’s workflow for the installed starter. For example, check the Fold Projects grid and filter row against official [Grid](https://timothyricks.notion.site/Grid-28d2df07d1a4808da65bd498b9dde337) and [Flexbox](https://timothyricks.notion.site/Flexbox-28d2df07d1a48058b11bd1608a39e052) guidance before transferring those settings.


## Repeated cards

Fold Projects uses `u-grid-autofit` on its CMS list and `u-flex-horizontal-wrap` on its filter row. Autofit suits repeated items with a shared minimum width. Wrapping flex lets items with variable labels break onto another line.

For equal-height Kolamba venue cards, stretch the outer grid items, give the inner content stack room to grow, and group the address and Explore as a footer with automatic top margin. Check with descriptions of unequal length and at the point the grid stacks.

## Image and copy

Use the native Lumos Layout component for two-column placement. Use vertical flex and Lumos gaps inside the copy column. Check both the image variant and the Layout column that contains it. A parent with its own height, aspect ratio, radius and overflow clipping can determine the visible image frame. Inspect both layers before making an instance-scoped adjustment.

## Designer reference builds

| Reference | What to use it for | Access verified |
| --- | --- | --- |
| [Official Lumos documentation](https://timothyricks.notion.site/Lumos-Framework-6d1139068f7442d49494ec3b581cf09d) | Component conventions, Grid variants, responsive spacing, flex and state. Check names against the installed starter. | Public docs available. |
| [Fold 2026 Designer](https://webflow.com/design/foldmedia?utm_medium=project_link&utm_source=designer&utm_content=foldmedia) · [Projects staging](https://foldmedia.webflow.io/projects) | CMS list with `u-grid-autofit`, wrapping filter controls, and deliberate column placement with `u-grid-custom`. | Published markup and layout inspected. The connected Webflow account does not expose the private Designer project. |
| [Lumos clone Designer](https://webflow.com/design/lumos-clone-e8d333?utm_medium=project_link&utm_source=designer&utm_content=lumos-clone-e8d333) | Reference for the native component library. Confirm the clone version before copying a setting. | Home Navigator and selected Section, Layout and Grid properties inspected in Designer on 2026-12-17. Starter version unverified. |

### Creator clone · Home assembly

- The Home Page Slot contains open Section instances with separate Background and Container slots. The inspected Section exposes padding, height, clipping, ID, tag and scoped class properties.
- The Container holds native Layout instances with Column 1 and Column 2 slots. These contain typography, media and, where needed, a nested Grid. One section uses Slider below its intro layout.
- The inspected nested Grid uses Default with Large / Medium / Small / Smallest set to `2 / 1 / 0 / 0`. Kolamba’s restaurant Grid has the same settings. Use other layouts where the project calls for them.

### Kolamba Home · Our Restaurants

Verified in the live Webflow component tree on 2026-12-17 against the Kolamba project using Lumos starter v2.2.4. The project uses a native Grid component for this section.

1. In the section container, use a Content Wrapper for the intro and populate its Content slot with Eyebrow and Split Heading. Keep the small accent editable on the Split Heading instance.
2. Add the native Grid alongside the intro. Kolamba uses its base variant with Large Screen set to `2`, Medium Screen to `1`, and Small Screen and Smallest Screen to `0`. Put both reusable Venue Cards in Grid → Content. For freely flowing CMS cards, see the Fold autofit example above.
3. In the Venue Card, use the Content Wrapper’s Classes property for `u-flex-vertical-nowrap u-align-items-start u-gap-row-4`. Place the venue details and native buttons in the card. The Typography Paragraph’s Text property is connected to the card’s rich-text description property, currently named `Description 2`. This is a working example of forwarding a nested component property to its parent.
4. Before reuse, check that each instance has its own image and alt text, venue number, name, address, description, and button labels and destinations. The current cards share a placeholder image, and the nested booking button still uses `Book Soho` as a shared label. Check button link and label forwarding, card alignment, and the two-to-one-column transition before handing back a future build.

### Kolamba Home · Careers

The component tree uses Eyebrow followed by Layout → Columns. Column 1 contains a Content Wrapper with Split Heading, Typography Paragraph and Button Wrapper. Column 2 contains Visual Image. Inspect the parent column’s height, aspect ratio, border radius and overflow when the visible crop or corners differ from the image variant. Keep any override in the Careers Layout instance’s Column 2 Classes and verify the result at wide and narrow widths.
