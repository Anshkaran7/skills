---
name: deslop
description: Audit an app or website for generic AI-looking UI, remove the slop, and verify every screen still works. Use when the user says "deslop" or "/deslop", or asks to make a UI look less AI-generated, cleaner or more professional.
---

# deslop

If the user named a page or area, work on that. Otherwise audit the whole product.

Act as a senior product designer, UX engineer and frontend architect specialising in production-grade web applications.

Perform a comprehensive UI/UX audit of my entire application.

Inspect the actual source code, rendered pages, shared components, layouts, typography, spacing, responsiveness, interaction patterns and visual hierarchy.

Your goal is to eliminate generic AI-generated design patterns and make my product feel intentional, polished and professionally designed.

Preserve existing functionality, business logic, brand identity and useful design patterns.

Do not blindly redesign everything. Understand why something exists before changing or removing it.

## Step 1: Remove unnecessary copy

- Remove every sentence that users don't need to complete their task.
- Eliminate repetitive headings, descriptions, subtitles and labels.
- Stop explaining features that are already self-explanatory.
- Remove unnecessary marketing copy from dashboards and functional pages.
- Use simple language that actual customers understand.
- Remove engineering terminology from customer-facing interfaces.
- Maintain consistent terminology across the entire product.
- Display the same information only once per page.
- Give every input one meaningful label.
- Remove redundant helper text unless it prevents confusion or errors.
- Replace generic button labels like "Submit" with specific actions like "Create Project".
- Remove decorative uppercase labels above headings.
- Remove unnecessary motivational messages and AI-generated filler copy.
- Move optional explanations into accessible contextual help.
- Never hide essential information inside tooltips.

The user came here to use the product, not read an essay.

## Step 2: Kill the visual noise

- Remove unnecessary cards, containers and decorative sections.
- Eliminate cards inside cards.
- Remove nested borders that communicate nothing.
- Remove random gradients, background glows and excessive shadows.
- Stop using badges for every piece of information.
- Reserve badges for meaningful statuses, warnings and exceptions.
- Remove generic sparkle icons and unnecessary decorative icons.
- Keep icons only when they improve recognition or communicate an action.
- Remove meaningless statistics, counters and KPI cards.
- Remove unnecessary coloured borders and decorative accents.
- Use colour intentionally instead of using it to fill empty space.
- Hide sections that are irrelevant to the current user.
- Remove background patterns that distract from the main content.
- Avoid turning every feature into a separate bento card.
- Create useful empty states with relevant actions.
- Maintain enough visual contrast to distinguish important information.

Every single element on the screen should have a reason to exist.

## Step 3: Fix layout and visual hierarchy

- Identify the most important task on every screen.
- Make the primary action immediately obvious.
- Establish one strong visual anchor per page.
- Keep related elements close together.
- Create meaningful separation between unrelated sections.
- Position controls beside the content they affect.
- Remove excessive padding and unnecessary whitespace.
- Stop using oversized headers on functional pages.
- Use available horizontal space before truncating content.
- Remove arbitrary maximum widths that waste screen space.
- Align headings, buttons, inputs, tables and content precisely.
- Maintain consistent heights for sibling controls.
- Keep important information visible without unnecessary scrolling.
- Check whether the main content is visible on a typical 14-inch laptop.
- Prevent layout shifts during loading, hovering and selection.
- Avoid changing font weights when doing so causes elements to move.
- Ensure the interface works naturally on smaller screens.

Not every page needs to look like a landing page.

## Step 4: Fix typography and spacing

- Audit every font family, font size, weight and line height.
- Establish a clear and limited typography hierarchy.
- Stop making everything bold.
- Remove unnecessarily large headings.
- Use consistent font sizes for information of equal importance.
- Improve readability and text contrast.
- Standardise spacing using existing design tokens.
- Remove arbitrary margin and padding values.
- Maintain consistent border radii across similar components.
- Stop using excessively rounded corners on every element.
- Use monospace fonts only where they make sense.
- Align numerical values consistently in tables.
- Maintain readable line lengths.
- Improve information density without making the interface feel crowded.
- Ensure typography scales properly across different screen sizes.

Good spacing isn't about adding more whitespace. It's about knowing where to put it.

## Step 5: Fix interactions and user experience

- Make interactive elements obvious before hovering.
- Make navigable rows clickable across their available area.
- Preserve independent row actions and text selection.
- Maintain proper keyboard navigation and focus states.
- Display summaries before detailed information.
- Collapse unnecessarily long lists using meaningful controls.
- Use one filled primary action per view wherever possible.
- Visually distinguish primary, secondary and destructive actions.
- Never unnecessarily nest modals inside modals.
- Use drawers, inline interactions or dedicated pages where appropriate.
- Preserve relevant filters, tabs, sorting and pagination in the URL.
- Ensure refreshing the page restores the expected state.
- Use loading skeletons that accurately represent the final layout.
- Remove unnecessary loading spinners and loading flashes.
- Never display an empty state while data is still loading.
- Provide clear feedback after successful or failed actions.
- Prevent accidental duplicate submissions.
- Remove animations that delay interactions.
- Respect reduced-motion preferences.
- Ensure every interaction works on touch devices.

Animations should improve the experience, not make users wait.

## Step 6: Make the entire product consistent

- Inventory all existing shared components before creating new ones.
- Reuse existing buttons, inputs, tables, dropdowns and dialogs.
- Identify duplicate components performing the same function.
- Consolidate unnecessary component variations.
- Fix shared component issues at their source.
- Apply improvements consistently across related pages.
- Standardise page headers, navigation and action placement.
- Maintain consistent hover, focus, disabled, selected and error states.
- Use a consistent icon library, icon size and stroke width.
- Use recognisable brand logos for integrations where appropriate.
- Preserve accessible names for icon-only controls.
- Maintain consistency between light and dark themes if supported.
- Remove charts that provide no actionable information.
- Ensure charts represent data accurately without decorative distortion.
- Handle isolated data points and single-value datasets properly.
- Avoid introducing an entirely new design system unless necessary.

Consistency doesn't mean making every page look identical.

## Step 7: Actually study good design

Before implementing anything:

- Understand what my product does.
- Understand the target audience and their primary goals.
- Identify the most important user journeys.
- Study relevant professional design references using Mobbin or available alternatives.
- Understand why products like Linear, Stripe, Notion and Vercel feel polished.
- Identify relevant interaction patterns instead of blindly copying their aesthetics.
- Preserve my product's own visual identity.
- Evaluate whether each proposed change actually solves a problem.
- For major redesigns, create three structurally different design directions using Figma, Paper, Subframe or available design tools.
- Explain the benefits and trade-offs of each direction.
- Wait for my approval before implementing major structural changes.
- Proceed independently with smaller, clearly justified improvements.
- Critique your own design decisions.
- Perform a second simplification pass before presenting anything.

Don't just copy Linear and call it good design.

## Step 8: Implement and verify

- Capture the current UI before making changes.
- Implement improvements incrementally.
- Prioritise shared components before individual pages.
- Remove obsolete styles, unused imports and redundant state.
- Verify that removed components have no remaining consumers.
- Preserve existing API contracts, database schemas and business logic.
- Preserve authentication, authorisation and permissions.
- Test all affected buttons, forms, menus, filters and interactions.
- Verify loading, empty, populated, error and disabled states.
- Test keyboard navigation and accessibility.
- Verify layouts at 1440px, 1280px, 1024px, 768px and 390px.
- Check for horizontal overflow, clipping and alignment issues.
- Capture before-and-after screenshots using identical data and viewport sizes.
- Run existing type checks, lint checks, builds and automated tests.
- Inspect the actual rendered application before declaring completion.
- Clearly report anything you couldn't verify.

Do not tell me the UI looks better just because the code compiles.

## Important rules

- Do not introduce unnecessary dependencies.
- Do not redesign unrelated features.
- Do not add gradients, animations or decorative elements just to make something look premium.
- Do not remove useful functionality for visual simplicity.
- Do not sacrifice accessibility for aesthetics.
- Do not replace real functionality with mock data.
- Do not introduce hardcoded values where dynamic data already exists.
- Do not break existing user flows.
- Do not modify production infrastructure or deploy changes.
- Do not claim visual verification without inspecting the rendered application.
- Do not make unnecessary changes just to show that you've done something.

Every change must have a clear usability, accessibility or maintainability justification.

## Final deliverables

1. Complete page-by-page UI slop audit.
2. Prioritised list of design and usability issues.
3. Unnecessary elements identified and removed.
4. Before-and-after copy improvements.
5. Components simplified, consolidated or reused.
6. Before-and-after screenshots.
7. Responsive layout verification.
8. Accessibility and functional regression test results.
9. Obsolete code removed.
10. Remaining issues requiring manual design decisions.

For every significant change, explain:

- What was wrong?
- How did it affect the user?
- What did you change?
- Why is the new approach better?
- How did you verify it?

Before finishing, review every screen one final time and ask yourself:

Can a new user understand this page within 5 seconds?

Can they immediately figure out what to do next?

Does every visible element serve a purpose?

Can anything else be removed without making the product less useful?

If something can be simplified further, do it.
