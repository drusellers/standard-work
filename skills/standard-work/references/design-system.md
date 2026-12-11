# Design Guidance

Use [Dru's design site](https://design.drusellers.com/) as the source of truth for design philosophy, visual decisions, tokens, and component examples. Do not maintain a parallel design specification here.

## Agent Workflow

- Consult the site's current navigation and any published agent-facing guidance; load only the pages relevant to the task.
- Start with the relevant foundation or pattern for layout, typography, spacing, surfaces, navigation, or accessibility. Use the token catalog and component lab when implementing those decisions.
- Use the active repository's instructions and existing implementation for package choices, component APIs, stylesheet organization, and product-specific branding. The design site is not a mandate to install a particular UI stack or copy its application architecture.
- If local requirements conflict with the design guidance, follow the active repository's instructions and call out the conflict.
- If the site is unavailable, report that limitation and use the active repository's documented conventions. Do not invent token names or claim to have verified the site's guidance.

Keep reusable HTML behavior and form implementation guidance in `references/ui.htmlComponents.md`. Keep product positioning, fonts, and app-specific design decisions in the owning product repository.
