# Kolamba

[Lumos starter v2.2.4 reference](../docs/lumos/v2.2.4/README.md) · [Figma](https://www.figma.com/design/8gRSqZirxOKPI29LCyH3px/Kolamba-Website-Mockup) · [Webflow Designer](https://kolamba-restaurant.design.webflow.com/)

- Home hero uses video. Keep booking links as placeholders until the final URLs are supplied.
- Split Heading uses separately named text blocks with Lumos Text Style variables, editable rows, and a vertically centered small accent.
- Our Restaurants uses reusable Venue Card instances. Check the title, address, image, description and existing button destination before editing either instance.
- Home Diaries uses the CMS Stories collection and its featured switch. Preserve the slider and the existing View All link state.
- Careers uses Layout → Columns and Visual Image. Check parent column sizing and corner clipping when changing the Visual Image variant.

## Home · Our Restaurants

The homepage uses an open native Lumos Section named **Our Restaurants**, between About and Private Dining. The Section owns the `restaurants` anchor, inherited theme, Main top and bottom padding, and Auto height. Its Container slot holds the Content Wrapper with Eyebrow and Split Heading, followed by the native Grid with two Venue Cards. Grid Default uses `2 / 1 / 0 / 0`.

Verified in Designer on 2026-12-17 at 997 px and 393 px. Both cards are side by side at the wide viewport and stack Soho above East at the narrow viewport. Shared card CTA defaults and the narrow card-header wrap are follow-up items. The previous section remains available as a component definition.
