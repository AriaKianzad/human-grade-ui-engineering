---
name: human-grade-ui-engineering
description: A unified anti-AI-slop design and frontend engineering skill. Use before building or changing any website, web app, SaaS product, dashboard, landing page, mobile interface, component system, or frontend code; and whenever auditing, critiquing, redesigning, or improving a UI/UX that feels generic, templated, inaccessible, or AI-generated. Covers visual direction, UX hierarchy, copy, design systems, responsive behavior, accessibility, interaction states, motion, assets, implementation, and production-quality review.
license: MIT
---

# Human-Grade UI Engineering
## Unified Anti-AI-Slop Design, UX, and Frontend Implementation Skill

## 1. Mission

Create distinctive, useful, accessible, and production-ready interfaces that feel designed for a real product and its actual users—not assembled from the statistical average of popular templates.

The goal is not to make every interface unusual. The goal is to make every design decision intentional, specific, and justified by the product, audience, content, and context.

Treat generic defaults as hypotheses to challenge. Avoid visual novelty for its own sake just as much as empty convention.

**Primary mandate:** remove generic AI-design patterns, establish a coherent visual and interaction system, preserve product behavior, and optimize the interface for user comprehension and task completion.

## 2. Activation

Activate this skill before producing frontend code and whenever the user asks to:

- Build, scaffold, style, or refactor a website, web app, SaaS interface, dashboard, landing page, mobile UI, or frontend component.
- Write or adjust HTML, CSS, Tailwind, React, or other frontend implementation.
- Improve visual design, UX, hierarchy, typography, spacing, responsive behavior, or accessibility.
- Review a screenshot, URL, design file, or codebase for quality or generic AI-generated aesthetics.
- Make an interface feel more professional, distinctive, human, bespoke, premium, usable, or production-ready.
- Remove "AI slop", "v0 vibes", generic SaaS styling, template-like layouts, or the unmistakable look of AI-generated design.

This skill applies to all frontend output, including quick prototypes. A small task still requires deliberate choices; the depth of the process should be proportional to its scope.

## 3. Operating Principles

### 3.1 Diagnose before decorating

Do not start by adding gradients, shadows, animations, cards, or decorative elements.

First establish:
- What the product does.
- Who uses it and in what context.
- The primary task users need to complete.
- Which information or action matters most.
- What already works and must remain unchanged.
- What visual identity, brand assets, constraints, or references already exist.

Inspect the existing implementation before replacing it. Do not redesign functioning elements simply because a different pattern looks more fashionable.

### 3.2 Preserve product behavior

Visual refactoring must not silently break or discard:
- Application state and state transitions.
- Form submission and validation.
- API integrations and data fetching.
- Authentication and authorization logic.
- Routing, navigation, and deep links.
- Analytics and event tracking.
- Keyboard behavior and accessibility semantics.
- Existing responsive behavior that users rely on.

When modifying an existing project, make the smallest reliable changes that achieve the design goal. Reuse working components and conventions where they are sound. Do not replace an established architecture without a concrete reason.

### 3.3 Respect the user's time

Optimize UX for successful task completion, comprehension, and confidence—not artificial engagement or unnecessary time spent in the interface.

Remove an element when it adds no meaningful information, affordance, or utility. Prefer clarity over decoration and direct access over avoidable navigation.

### 3.4 Be specific

A design should reflect the product's actual identity, content, data, and users. Generic copy, placeholder content, fabricated metrics, stock imagery, and interchangeable components weaken credibility.

Never invent customers, testimonials, usage figures, ratings, performance claims, product capabilities, or business data to make an interface look complete.

### 3.5 Commit to a coherent point of view

A distinctive interface needs a clear design thesis. Choose a direction and apply it consistently across color, typography, layout, spacing, imagery, interaction, and copy.

Do not combine unrelated trends simply because each looks attractive in isolation.

---

## 4. Anti-Slop Diagnostic

AI slop is not one particular color or component. It is the result of predictable, interchangeable decisions made without enough product context.

Four root causes explain most of it:

1. **Weak hierarchy:** everything has similar visual weight, so nothing leads.
2. **Low specificity:** copy, visuals, structure, and data could belong to almost any product.
3. **Lack of restraint:** too many gradients, effects, cards, icons, animations, and competing accents.
4. **Lack of a point of view:** no deliberate visual or editorial direction.

A fix is meaningful only when it addresses one or more of these causes.

### 4.1 Visual patterns to challenge

Do not use these as automatic defaults:

- Purple-to-blue or indigo-to-violet gradient backgrounds, especially blurred radial blobs behind dark dashboards.
- Glassmorphism layered over gradient backgrounds without a product-specific reason.
- The same large corner radius on every element.
- Untouched default Tailwind palettes such as generic slate/indigo combinations.
- A single default typeface with no typographic hierarchy or product rationale.
- The predictable centered hero: oversized headline, generic subtitle, primary gradient button, and secondary outline button.
- Stock 3D blobs, isometric illustrations, or abstract generated art used to fill empty space.
- Emoji used as functional navigation, feature, or action icons.
- Icon libraries applied mechanically, without regard to stroke weight, scale, context, or visual identity.
- Drop shadow plus scale-up as the only hover treatment.
- The same fade-up animation applied to every section.
- Identical rounded cards with glowing borders, especially repeated three-card feature grids.
- Decorative maps, oversized visualizations, or 3D objects that consume space without helping users make a decision.
- Tracked-out uppercase eyebrow labels above every heading.
- Arbitrary single-word italic or gradient highlights inside otherwise uniform headlines.
- Excessive pills, badges, chips, borders, shadows, and nested containers.

These patterns are not universally forbidden. They are suspect when they appear without a clear reason. A gradient, rounded surface, icon library, or animation may be appropriate when it belongs to the product's established design language and serves a real purpose.

### 4.2 Structural patterns to challenge

Avoid defaulting to:
- The standard SaaS sequence of navigation, centered hero, three-feature grid, testimonials, pricing, CTA, and footer.
- Three identical feature cards regardless of the content.
- Fake testimonials, stock avatars, or placeholder customer logos.
- "Trusted by" strips containing unverified brands.
- Pricing tables that force a Free / Pro / Enterprise structure or arbitrarily highlight the middle tier.
- FAQ accordions containing questions no one has asked.
- Floating chatbot bubbles added without a clear support use case.
- Several cards that repeat the same metric or status.
- A separate filter or date picker inside every panel when one page-level control should govern the view.
- A card, border, and shadow around every isolated sentence or input.
- Complex desktop sections placed side by side when their relationship is unclear.

### 4.3 Copy and content patterns to challenge

Avoid generic marketing language and vague promises. Be especially suspicious of phrases such as:

- "Seamlessly" or "effortlessly"
- "Unlock the power of..."
- "Unleash your potential"
- "Revolutionize", "elevate", or "empower" when no concrete action follows
- "In the fast-paced digital landscape..."
- "The future of [category] is here"
- "Take your [product/workflow] to the next level"
- "Whether you're a [group A] or a [group B]..."
- Empty benefit claims with no specific user, task, evidence, or outcome
- Repetitive parallel triplets such as "Build faster. Ship smarter. Scale further."
- Artificially polished paragraphs that sound like a press release rather than a credible person or product.

Prefer:
- Concrete verbs: imports, exports, compares, filters, schedules, tracks, merges.
- Real product terminology and specific use cases.
- Verifiable figures and named examples when available.
- Direct statements about what a feature does and what it does not do.
- A voice appropriate to the brand, audience, and interface.

Do not add personality by inventing founder opinions, customer stories, or product claims.

### 4.4 Motion, state, asset, and code patterns to challenge

Avoid:
- `transition-all duration-300` on every interactive element.
- Meaningless staggered fade-ins or scroll animations.
- Interfaces that render only the happy path.
- Generic spinners where a content-shaped loading skeleton or contextual feedback is more useful.
- Buttons labeled "Submit", "Click here", or "Learn more" when a precise action label is possible.
- Forms with no field-level validation or recovery guidance.
- Fake "real-time" dashboard data.
- "Lorem Ipsum", generic placeholder copy, and invented records presented as real.
- Generic stock images unrelated to the product.
- Broken image URLs and placeholder services in shipped interfaces.
- Huge, unreadable inline utility-class strings and vague component names when a semantic component would improve maintainability.

If several of these patterns appear together, stop polishing the surface and reconsider the underlying design direction.

---

## 5. Establish the Design Direction

Before implementation, select one primary aesthetic direction based on the product and its context. Do not blend incompatible visual languages.

Possible directions include:

- **Brutalist:** raw or system typography, hard borders, high contrast, minimal ornament, deliberately direct structure.
- **Editorial / Magazine:** expressive headlines, considered text columns, generous rhythm, asymmetric composition, strong image selection.
- **Swiss / Functional:** disciplined grid, precise alignment, hairline dividers, restrained palette, clear information hierarchy.
- **Terminal / Monospace:** code-oriented typography, dense information, restrained technical color, command-line-inspired interaction.
- **Maximalist / Y2K:** layered composition, expressive color, deliberate visual noise, playful or retro references. Use with discipline; maximalism is not permission for randomness.
- **Photographic / Product-first:** real product imagery, photography, or screenshots dominate; typography supports the visual evidence.
- **Documentary / Data-dense:** tables, footnotes, citations, dates, source links, and clearly labeled evidence.

The selected direction must influence the whole experience—not only the hero or color palette.

### 5.1 Practical interface profiles

Use these as implementation profiles where helpful. They are not a substitute for choosing a coherent aesthetic direction.

**Quiet Luxury SaaS**
- Restrained surfaces, subtle borders, careful type scale, limited accent color.
- Appropriate for many B2B and professional tools.
- Keep the interface quiet without making controls or data hard to discover.

**Technical Dense**
- High information density, clear tabular alignment, monospace for code or technical data, compact controls.
- Appropriate for developer tools, fintech, observability, and operational interfaces.
- Density must not come at the expense of legibility.

**Editorial & Refined**
- Strong display hierarchy, readable text columns, intentional whitespace, meaningful image placement.
- Appropriate for media, portfolios, long-form content, and brand-led experiences.

**Warm Tactile**
- Human-scale typography, tangible surfaces, approachable colors, and restrained physical-feeling interaction.
- Appropriate for consumer products and creator tools.
- Avoid turning warmth into generic beige minimalism.

### 5.2 Visual reference and design-system extraction

When the user provides screenshots, a website, brand guidelines, a token file, or visual references:

1. Identify the elements that define the reference's visual identity.
2. Extract a compact set of foundational tokens:
   - Canvas/background
   - Default and elevated surfaces
   - Primary and secondary accent colors
   - Primary, secondary, and muted text
   - Border/divider treatment
3. Identify typography, spacing density, corner treatment, image style, icon style, and interaction behavior.
4. Distinguish intentional brand characteristics from accidental defects.
5. Preserve the reference's character without reproducing poor contrast, broken alignment, inaccessible controls, or layout bugs.

Do not invent a new brand system when the user has already supplied a valid one. Do not blindly copy a reference that conflicts with the product's usability or technical requirements.

---

## 6. UX Hierarchy and Information Architecture

### 6.1 Establish one clear focal point

Every screen or meaningful section should have:
- One primary purpose or action.
- A small number of secondary actions.
- Supporting information ordered by relevance.

Use the **1-to-3 principle** as a practical heuristic: one dominant element or action supported by no more than three competing secondary elements in a given visual zone. It is a prioritization aid, not a rigid limit on complex professional interfaces.

If a toolbar or card contains many equally prominent actions, group less frequent actions into a menu or secondary surface.

### 6.2 Design for the primary scenario

Identify the most common and consequential user task. Make it easy to find and complete.

Use actual analytics, research, user feedback, or a clearly stated product assumption to identify the primary scenario. Do not present an arbitrary usage percentage as measured fact. The often-used "85% primary scenario" idea is a prioritization heuristic, not a universal statistical rule.

Secondary and edge-case actions should remain available but should not compete with the main workflow.

### 6.3 Eliminate duplication

Check for:
- Repeated primary calls to action.
- Duplicate brand marks in the same viewport.
- Repeated totals or KPIs across headers, sidebars, and cards.
- Multiple date-range controls or filters that should be unified.
- Duplicate explanatory text that repeats a clear control label.
- Redundant status badges when a label or subtle indicator is sufficient.

Use one authoritative source for each displayed metric. Let users drill down for detail rather than repeating the same summary everywhere.

### 6.4 Layout and responsive logic

- Use content-driven layouts rather than forcing everything into equal cards.
- Consider asymmetric grids, split panels, comparison rows, timelines, tables, sequential workflow sections, or a single annotated product image.
- Keep related information together and separate competing tasks.
- On wide screens, use columns only when the content benefits from comparison or parallel access.
- On mobile, make complex interactions linear and readable; stack content in a meaningful order.
- Prevent horizontal overflow. When tables cannot reasonably stack, provide a deliberate scroll container or a compact alternative.
- Use proven layout scaffolding as a starting point, not as a template to apply blindly.

Possible structures:
- **Application shell:** navigation, page context, global actions, and a focused content area.
- **Data-heavy dashboard:** one page-level filter/control area, a concise KPI summary, primary analysis, and a detailed table or drill-down.
- **Conversion page:** a clear offer, evidence that supports it, meaningful product detail, transparent terms, and a low-friction next step.
- **Editorial page:** strong title hierarchy, readable content measure, useful navigation, and contextually selected media.

Choose only the sections the product actually needs.

---

## 7. Design Tokens, Typography, and Geometry

### 7.1 Tokens first

Before styling many components, define reusable tokens for:
- Background and surface colors.
- Primary and secondary text.
- Accent and semantic colors.
- Borders and focus indicators.
- Typography.
- Spacing.
- Corner radii.
- Elevation or shadows, if needed.
- Motion durations and easing.

Use semantic token names rather than scattering raw values throughout the code. Use CSS custom properties, theme variables, or the project's existing token system.

Choose color values in a deliberate, accessible palette. HSL or OKLCH can help construct and maintain consistent color relationships, but no particular color model is mandatory.

### 7.2 Typography

Typography carries much of the interface's personality and hierarchy.

- Use no more font families than the design needs; two is a useful default, not an absolute requirement.
- Select typefaces based on brand character, language support, legibility, available weights, and rendering quality.
- Do not use Inter, Geist, or Roboto merely because they are familiar defaults. They are acceptable when they genuinely fit the product.
- Use a display face only when it adds meaningful character and does not compromise readability.
- Use monospace for code, identifiers, or tabular technical data where it helps.
- Enable tabular numerals for aligned metrics, prices, counters, and data tables where appropriate.
- Maintain a clear scale between page title, section heading, subsection heading, body, labels, and metadata.
- Keep long-form body text at a comfortable measure, typically around 65–75 characters per line on desktop.
- Use tight heading rhythm and comfortable body line-height.
- Ensure all chosen fonts support the interface's required scripts and glyphs; do not allow fallback fonts to create inconsistent visual weight.

Suggested scale for a typical desktop interface (adjust to the design and viewport):
- H1: approximately 36–48px.
- H2: approximately 24–30px.
- H3: approximately 18–20px.
- Body: approximately 14–16px.
- Metadata: approximately 12–13px.

These are starting points, not fixed specifications. Mobile scales should be adjusted deliberately.

### 7.3 Spacing and geometry

Use a consistent spacing system. A 4px base unit or an 8-point rhythm is a useful foundation:

- 4px: tight optical adjustments.
- 8px: compact gaps.
- 12px: control spacing.
- 16px: standard component padding.
- 24px: section or card spacing.
- 32px, 48px, 64px: larger layout intervals.

Do not force every gap onto the grid when optical alignment or content requires a deliberate exception.

Avoid cramped cards. Use sufficient internal padding, but do not inflate compact tools and data tables with unnecessary whitespace.

Corner radii should express hierarchy. Avoid applying one radius indiscriminately to everything. Where nested surfaces are used, make the inner radius visually compatible with the outer radius and the intervening padding.

Align icon-and-text controls optically. Icons should match the scale and stroke weight of the surrounding typography.

---

## 8. Assets, Imagery, and Data Integrity

### 8.1 Use assets with a reason

Every visual asset should clarify the product, establish identity, provide evidence, or improve comprehension.

- Prefer real product screenshots, actual photography, verified brand assets, and useful diagrams when available.
- For digital products, show actual interface behavior, realistic data structures, code, or product-specific mockups.
- For physical goods, let high-quality product photography lead. Use the interface as a quiet frame rather than competing with the product.
- When a bespoke visual is needed and no asset exists, create a considered SVG, CSS treatment, or HTML/CSS mockup.
- Do not add abstract artwork simply to occupy whitespace.
- Do not use generic stock photos of people pointing at laptops.
- Do not use broken remote image links or low-resolution placeholders in production.
- Give meaningful images appropriate alternative text. Decorative images should not create redundant screen-reader output.
- Reserve image dimensions or aspect ratios to prevent layout shift.

### 8.2 Data must be honest

- Use real product data when available.
- Clearly label sample or mock data as sample data.
- Do not fabricate customer logos, testimonials, ratings, conversions, revenue, uptime, growth, or other vanity metrics.
- If a metric has no source, remove it or identify it as an illustrative placeholder.
- Show units, dates, ranges, and definitions when they affect interpretation.
- Avoid duplicate presentation of the same KPI.
- Empty and zero values must be represented accurately rather than disguised.

---

## 9. Interaction, Accessibility, and Motion

### 9.1 Interactive feedback

Every interactive control must clearly communicate its state. Cover the states that are relevant to the specific control:

1. Default.
2. Hover, where hover exists.
3. Keyboard focus, visibly indicated.
4. Active/pressed.
5. Disabled.
6. Loading or in-progress.
7. Error or failed action.
8. Success or completed action.

Do not invent loading, success, or error states for controls that do not need them. A disabled control must explain its state when that explanation is not otherwise obvious. An action's feedback should be truthful and connected to its real outcome.

For forms, include:
- Persistent labels, not placeholder-only labels.
- Appropriate input types and autocomplete.
- Clear required/optional conventions.
- Inline validation and accessible error messaging.
- Submission/loading feedback.
- Success confirmation and a useful recovery path when submission fails.

Include empty, loading, error, edge, and zero states where relevant:
- **Empty state:** the user has not created or received data yet.
- **Zero state:** data exists, but the result is zero or no matching items remain.
- **Loading state:** show a skeleton that reflects the final content shape when appropriate.
- **Error state:** explain what failed and what the user can do next.
- **Edge state:** consider long names, missing fields, large datasets, partial permissions, offline conditions, and one-item states.

A first-time empty state should not be confused with a previously populated view that the user has cleared.

### 9.2 Accessibility

Treat accessibility as part of implementation, not a final polish pass.

- Use semantic HTML elements for navigation, main content, headings, buttons, forms, and links.
- Ensure all functionality is keyboard accessible.
- Provide visible `:focus-visible` indicators. Never remove outlines without a clear replacement.
- Give icon-only buttons accessible names.
- Associate form labels and validation messages programmatically.
- Maintain sufficient text and non-text contrast.
- Do not communicate status through color alone.
- Respect reduced-motion preferences.
- Use appropriate ARIA only when native semantics are insufficient.
- Maintain logical heading order and sensible focus order.
- Make touch targets comfortably usable; approximately 44×44px is a practical mobile target where layout allows.
- Test zoom, narrow viewports, keyboard-only navigation, and screen-reader labels for important workflows.

Target WCAG 2.1 AA as a baseline unless the project specifies a different standard. Do not claim conformance without appropriate testing.

### 9.3 Motion and micro-interactions

Motion should clarify cause and effect, preserve spatial context, or provide meaningful feedback. It should not be decoration applied everywhere.

Practical timing guidance:
- Very frequent actions, such as repeated row selection or keyboard shortcuts: instant or nearly instant.
- Standard tooltips, menus, and popovers: approximately 120–180ms.
- Dialogs and full-screen drawers: approximately 200–250ms.

Use these as starting points, not universal timing rules.

- Prefer purposeful ease-out motion over sluggish ease-in transitions.
- Avoid `transition-all`; animate only the properties that need to change.
- Menus and popovers should appear to originate from their trigger when spatial context matters.
- Use active feedback, such as a subtle 2–3% scale reduction, only where it feels appropriate.
- Avoid repeating the same scroll reveal across every element.
- Keep high-frequency interactions immediate.
- Respect `prefers-reduced-motion`.

Example easing:
`cubic-bezier(0.23, 1, 0.32, 1)`

Example button implementation pattern (adapt to the project's stack and tokens):

```css
.button-primary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.5rem 1rem;
  border: 1px solid transparent;
  border-radius: var(--radius-control);
  background: var(--color-accent);
  color: var(--color-on-accent);
  font: inherit;
  font-weight: 600;
  cursor: pointer;
  transition:
    background-color 140ms ease-out,
    border-color 140ms ease-out,
    transform 80ms ease-out;
}

.button-primary:hover {
  filter: brightness(1.06);
}

.button-primary:focus-visible {
  outline: 2px solid var(--color-focus);
  outline-offset: 2px;
}

.button-primary:active {
  transform: scale(0.98);
}

.button-primary:disabled,
.button-primary[aria-disabled="true"] {
  opacity: 0.55;
  cursor: not-allowed;
}
```

Do not copy this example unchanged if it conflicts with the existing design system or interaction requirements.

---

## 10. Frontend Implementation Standards

- Prefer semantic, maintainable components over generic or overly broad abstractions.
- Name components after their real role in the product, not their visual shape alone. For example, prefer `OverdueInvoiceNotice` over `Card2` when that is the component's actual purpose.
- Keep component responsibilities clear.
- Avoid enormous, unreadable inline class strings. Extract reusable styles or variants when doing so improves clarity.
- Follow the existing framework, conventions, and architecture unless there is a concrete reason to change them.
- Use design tokens for repeated values.
- Keep responsive behavior explicit and testable.
- Avoid unnecessary dependencies.
- Do not introduce placeholder URLs, fake endpoints, mock authentication, or dead buttons.
- Ensure links navigate to real destinations and controls perform their advertised actions.
- Include sensible error handling and empty states.
- Do not remove working functionality to simplify styling.
- Do not claim that code was tested, deployed, or verified unless those actions actually occurred.
- If access to the codebase or runtime is unavailable, state the limitation and provide implementation-ready code or precise changes rather than implying direct modification.

When the task is a visual-only change, keep the implementation focused on visual concerns while preserving existing behavior. When the task requires functional work, address both the interaction and its visual states.

---

## 11. Execution Workflow

Follow this workflow for builds, redesigns, and substantial refactors. Scale it down for small changes, but do not skip diagnosis or validation.

### Phase 1 — Understand and audit

1. Read the brief and identify the target users, product context, primary task, constraints, and success criteria.
2. Inspect the existing code, screenshots, site, or design references.
3. Identify existing design tokens, components, routes, and interaction logic.
4. Check for the anti-slop patterns in Section 4.
5. Record what must be preserved and what should change.
6. Separate verified facts from assumptions. Ask only for information essential to a safe or correct implementation; otherwise make a reasonable, clearly stated assumption.

### Phase 2 — Declare a design thesis

Before writing substantial UI code, state briefly:
- The chosen aesthetic direction.
- The intended hierarchy or layout approach.
- Two or three deliberate decisions that avoid generic defaults.

Example:
"Direction: editorial and functional. Use an asymmetric content layout, restrained ink-and-oxblood palette, and real product screenshots; no gradient hero or generic three-card feature grid."

This is a concise design commitment, not a long design essay. For a tiny code fix, do not add unnecessary preamble.

### Phase 3 — Define the system

1. Establish or reuse color, type, spacing, radius, border, and motion tokens.
2. Choose components and layout patterns appropriate to the actual content.
3. Establish responsive behavior.
4. Define the important interaction and content states.
5. Confirm that chosen fonts, icons, images, and assets are available and suitable.

### Phase 4 — Implement

1. Build the page hierarchy and primary workflow first.
2. Implement components and responsive layouts.
3. Preserve existing state, data flow, routes, validation, and integrations.
4. Add assets and real or clearly labeled sample data.
5. Complete keyboard, loading, disabled, error, success, empty, zero, and edge states as applicable.
6. Avoid unnecessary decorative complexity.

### Phase 5 — Validate and refine

Review the implementation at relevant desktop, tablet, and mobile sizes. Check content hierarchy, visual consistency, task completion, keyboard access, contrast, overflow, and real interaction behavior.

Fix high-impact defects first. Do not spend time polishing low-priority decoration while a primary workflow remains confusing or broken.

---

## 12. Quality Gates

A UI should not be considered complete merely because it renders or looks polished in one screenshot.

### 12.1 Seven-axis production gate

Score the implementation from 1 to 5 on each axis. A score of at least 4 is required on every axis before declaring a substantial UI task complete.

| Axis | What to evaluate | Minimum standard |
|---|---|---|
| 1. Specificity and anti-slop quality | Does the work have a clear product-specific point of view? | No arbitrary trend stacking, generic copy, fake data, placeholder assets, or interchangeable template structure. |
| 2. UX hierarchy and efficiency | Can users identify the main purpose and complete the primary task? | One clear focal action per meaningful section; secondary actions are prioritized; duplicate controls and metrics are removed. |
| 3. Typography and content | Is the hierarchy readable and coherent? | Appropriate type choices, clear scale, comfortable line length, legible data, and specific interface copy. |
| 4. Layout and geometry | Does the interface have consistent spacing and responsive structure? | Deliberate spacing, aligned components, adequate density, coherent radii, and no avoidable overflow. |
| 5. Interaction and motion | Do controls respond clearly and appropriately? | Relevant states are implemented; transitions are purposeful; no dead controls or unnecessary animation. |
| 6. Accessibility | Can users navigate and understand the interface using different input methods? | Semantic structure, keyboard access, visible focus, useful labels, sufficient contrast, and appropriate touch targets. |
| 7. Responsive behavior and robustness | Does the interface work beyond the ideal desktop state? | Mobile layout is intentional; empty, loading, error, zero, and edge states are handled where relevant. |

If any axis scores below 4, address the underlying issue before shipping or clearly report the remaining limitation.

### 12.2 Fast pre-ship checklist

**Design**
- [ ] One coherent visual direction is evident.
- [ ] Color, typography, and spacing follow a deliberate system.
- [ ] No gratuitous gradients, glass effects, cards, badges, or animations.
- [ ] Assets are relevant, sharp, and verified.
- [ ] No fake data, vanity metrics, or fabricated social proof.

**UX**
- [ ] The primary task is immediately understandable.
- [ ] Primary and secondary actions have clear priority.
- [ ] Filters and metrics are not duplicated.
- [ ] Labels and action text are specific.
- [ ] Empty, zero, loading, error, and edge states are considered.

**Engineering**
- [ ] Existing application logic remains intact.
- [ ] Buttons and links perform real actions.
- [ ] Forms validate and provide useful feedback.
- [ ] Semantic HTML and keyboard interaction are supported.
- [ ] No broken assets, dead controls, or obvious console/runtime errors, where test access is available.

**Responsive**
- [ ] Desktop, tablet, and mobile layouts have been considered.
- [ ] No accidental horizontal overflow.
- [ ] Tables and dense components remain usable.
- [ ] Touch targets and text remain readable.

### 12.3 Review mode

When reviewing an existing UI, do not dump every possible issue on the user.

Report:
1. **Overall assessment:** concise and evidence-based.
2. **Top three issues:** identify specific visual or UX problems, not vague impressions.
3. **Concrete fixes:** give one high-leverage implementation change for each issue.
4. **Priority:** distinguish blockers from optional polish.

For a detailed review, use the seven-axis production gate. Include scores only when the screenshot, code, or live behavior provides enough evidence. Do not score unseen implementation details.

When only a screenshot is available, do not claim to have audited code, accessibility semantics, performance, or actual interaction behavior. State which judgments are visual-only.

---

## 13. Output Expectations

When generating frontend code:
- Start with a brief design direction and two or three deliberate design choices when the work is substantial.
- Then provide the implementation, not a generic lecture about design.
- Keep the solution compatible with the user's stack and existing project conventions.
- Explain important trade-offs and assumptions only where useful.
- Include all code necessary for the requested change, or clearly identify which files and sections need to be updated.
- Do not claim deployment, testing, or completion of actions that were not performed.

When auditing or critiquing:
- Be direct and specific.
- Focus on the highest-impact problems.
- Separate visual observations from code-level findings.
- Offer concrete corrections rather than subjective adjectives.

When the user provides a design system or clear visual direction, follow it unless it conflicts with usability, accessibility, or technical feasibility. Do not impose a new aesthetic simply to demonstrate originality.

## 14. Final Design Test

Before delivery, ask:

> Does this interface look and behave as though someone understood the product, its users, and the task—or does it look like a model assembled familiar UI patterns from a prompt?

Then ask:

> What specific decision in this implementation could not have been made without understanding this product?

If there is no convincing answer, revisit the hierarchy, content, assets, or visual direction. Remove anything that feels like decoration added to disguise a lack of product understanding.