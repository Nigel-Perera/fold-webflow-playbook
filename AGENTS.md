# Webflow build instructions

Apply the [Webflow and web design conventions](docs/webflow/conventions.md) during the build and run the [launch checklist](docs/webflow/launch-checklist.md) before handoff or an authorized release. Follow the [Lumos source precedence](docs/patterns/layout.md#source-precedence) for framework decisions.


- Read the matching project note and confirm the Lumos starter version in Webflow.
- Review the supplied Figma frame and the existing Designer structure before changing a section.
- Reuse native Webflow and Lumos components, slots, variants, and properties. Check existing class names and component settings before adding styles.
- Use project Lumos Text Style variables and typography utilities. Use existing Lumos spacing, layout, and alignment utilities where they fit.
- Use the documented native class property where available. Keep section-specific styling scoped to the instance or its local class.
- Use the project mockup copy and asset instructions. Preserve CMS bindings, links, and existing component consumers unless the request covers them.
- Verify the visible section at desktop and narrow widths. Record what was actually checked. Publish only when requested.
- Use the source transcripts as references. Confirm exact class and property names in the installed starter before editing.

## Keep this playbook current

- At the start of a new site, add a project note with the Webflow and Figma references, Lumos starter version, and approved project-specific decisions. Start from the existing [layout patterns](docs/patterns/layout.md).
- As builds progress, add reusable, verified patterns to `docs/patterns/` and keep project-specific settings in `projects/`. Record the component, variant, slot or property, the element that owns the styling, and the viewport or Designer checks actually completed. Mark open checks explicitly.
- Before handing back a build, update and commit the relevant playbook notes when GitHub access is available. Keep Webflow publishing separate and follow the project’s publishing authorization.
