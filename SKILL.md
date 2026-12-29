---
name: design-ui
description: >-
  Design, build, improve or review a user-facing software interface for its
  intended users and tasks. Use for new screens, layouts, visual direction,
  UI polish, usability and accessibility reviews, and redesigns. Do not use
  for unrelated backend changes, copy-only proofreading or general visual art.
---

# Design UI

Make the interface unmistakably useful for this product, not merely attractive
or less recognisably AI-generated. Preserve the proven behaviour and identity
of an existing product unless the user authorises a change. Follow its rules,
design system, platform conventions and agreed scope.

## 1. Establish the design problem

- Identify the intended user, the primary task, what information enables that
  task, and the relevant device, environment, brand and constraints.
- Inspect existing screens, actual content, design tokens, shared components
  and the interaction flow. Use a running preview or screenshot when available.
  Distinguish directly observed problems from code-based hypotheses. For a
  new interface, use the brief and representative content rather than inventing
  a product history, customer evidence or capabilities.
- Match the request: review-only means findings, not edits; targeted polish
  means local changes; a new screen or authorised redesign allows a new
  direction. If substantial design or behaviour changes are outside the scope,
  present options and trade-offs before implementing. No change is a valid
  result when a screen already works well.

## 2. Choose a direction that belongs to the product

For new screens or consequential redesigns, establish a concise direction
before implementation: the user's task, the experience's character and
material or cultural context, its visual focal point, layout, type and colour.
Choose concrete qualities connected to the subject rather than generic
"modern", "clean" or "premium". Before building an open-ended new screen or
major redesign, consider at least two genuinely different arrangements of
content and action (not just palettes). Choose the one that best serves the
task, content and constraints; briefly explain the choice when material.
Do not force alternatives for a prescribed layout or minor refinement.

For homepages, let the visitor's first useful encounter guide the composition.
Possible starting points include:

- Product-first: show the product or its outcome when that explains the value.
- Action-first: offer a search, input or other meaningful action when visitors
  arrive to do something rather than read about it.
- Editorial: use type, content and an appropriate grid when the story or
  collection is the main attraction.
- Immersive: use a scene or subject-led image when atmosphere or a physical
  experience communicates what matters.
- Split: place copy and media beside one another when each adds meaning and
  the balance serves the content.

These are examples, not a fixed menu or required page recipe. Combine them
or invent a different arrangement; choose alignment and section structure
according to the content, rather than repeating the same hero or card pattern.

- When references or brand materials are provided, extract relevant
  composition, typography, material and interaction principles; do not copy
  another product's distinctive assets or visual identity. Without references,
  derive those decisions from the actual subject and user context.
- Test for interchangeability: if replacing the product name and image
  leaves a convincing design for an unrelated service, revisit the structure
  and visual focus. Familiar treatments such as cream palettes, oversized
  serif or italic headings, split heroes, and card grids are not inherently
  wrong; keep them only if they serve this specific brief.

- Give the most important content or action a recognisable visual moment:
  a useful result, a document, a physical object, a distinctive illustration
  or a meaningful data display. Put expressive detail there and keep the
  supporting chrome quieter. Do not add a hero, KPI tiles or cards by default.
  On a landing page, show what the service does with a subject-specific
  composition, real product preview or concrete illustration; if no asset is
  needed or available, use typography, layout or a meaningful native visual.
  Avoid generic floating UI mock-ups, glossy abstractions or unrelated imagery.
  Keep the headline and primary action legible in the first view; do not force
  every section above the fold.
- Let content determine structure. Use typography, grouping, alignment and
  whitespace to make importance and relationships legible. Keep related
  items closer than separate groups and align repeated controls and values.
  Use lists, tables or divided sections instead of nested or identical cards
  when the entries do not need independent surfaces. Prefer the existing
  type and spacing scales; create shared tokens only where they help.
- Use a deliberate type hierarchy, readable line length and text wrapping.
  Account for real labels, longer translations, CJK typography, numbers and
  user-generated content. Avoid applying Latin letter-spacing rules blindly.
- Select colour and imagery for meaning, brand or deliberate atmosphere.
  Gradients, rounded cards, shadows, expressive type, icons and motion are
  choices, not automatic defects or requirements. Look for competing accents,
  decorative gradients/glows, repeated pills, gratuitous icons, oversized
  headings, inconsistent control geometry and effects on every surface.
  Remove or revise elements that obscure hierarchy, misrepresent state or
  have no specific purpose. Keep distinctive brand choices and meaningful
  status cues; minimalism does not mean sacrificing information or character.
- Write for the user's task: a heading names the section or outcome; a
  control names its actual action. Use one term per concept. Remove redundant
  eyebrow labels, boilerplate subtitles, vague marketing claims, badges with
  no decision value and decorative symbols. Keep instructions, status, error
  recovery and legally required information visible where needed.
  Treat hero subtitles and supporting paragraphs as optional. Use a short
  heading alone when it communicates enough, or add only information that
  clarifies the product, its use, or a decision. Let sections differ in form
  and density when their content has different purposes.
  Avoid middle dots (·) and em dashes (—) as routine decorative separators
  in authored UI copy. Prefer natural sentences, grammatical punctuation or
  spacing and grouping. Preserve punctuation needed for meaning, locale
  conventions, official names, quotations or user-provided content.
- Never invent testimonials, metrics, logos, user records or implemented
  features. In a private design comparison, identify synthetic data and mock
  interactions in the handoff or caption, not in the product UI. Show a
  contextual sample/demo disclosure in the interface only when requested
  or necessary to avoid misleading its actual audience; never advertise
  hypothetical capabilities as real.

## 3. Design the interaction, not just the happy-path screenshot

- Place controls close to what they affect and make the next relevant action
  discoverable without hover. Match components to their purpose; use existing
  component semantics and shared states. Avoid unnecessary navigation,
  competing calls to action, duplicated controls and nested panels.
- For applicable flows, account for loading, empty, error, success, disabled,
  selected and long-content states. Distinguish unavailable data from zero
  data; never hide failed operations or change their meaning. Offer a useful
  next step and preserve the user's input or work where possible.
- Preserve routes, events, data, labels with business meaning and existing
  accessible interactions. Never replace a working control with decoration
  or invent backend behaviour to fit a visual concept.
- Respect platform accessibility and interaction guidance. Use semantic
  elements or native equivalents, meaningful names, visible focus, logical
  keyboard navigation, sufficient contrast, readable text, usable touch
  targets, and non-colour status cues. Support reduced motion and zoom or
  text scaling; do not conceal overflow or focus to make a screenshot tidy.
  For web, consult applicable WCAG criteria when needed; Android and other
  native platforms have their own conventions and units.

## 4. Verify and report

For implementation, render and inspect the actual changed interface if
possible, not just its source. Compare representative before/after states
when modifying an interface. On the rendered screen, ask what draws the
eye first, whether that is what the user needs, and what can be removed
without losing meaning. Check against the product's direction; refine
specific failures rather than repeatedly redesigning. Exercise the main
user task and affected failure/recovery states at appropriate screen sizes
and input methods.
Check content overflow, keyboard/focus, accessibility, and visual hierarchy;
use existing project tests and tools, with no new paid service or dependency
unless authorised. For a review without write permission, inspect available
evidence and propose the smallest useful changes instead.

- Report concrete findings with the screen or component, evidence, impact,
  proposed or applied change, and verification. Prioritise blockers over
  optional polish. Do not claim visual quality, working behaviour, accessibility
  conformance or user acceptance solely from a static mock-up or a passing build.
- State PASS, FAIL or NOT RUN for relevant checks with the observation or
  reason; separate a rendered static prototype from a tested live user flow.
  If preview is unavailable, say what was not visually verified and how to
  check it. When the requested task is small, keep the report small.

When software implementation is also in scope, use the project's applicable
engineering workflow for requirements, tests, data integrity and handoff.
This skill adds design-specific judgement, not another mandatory project
lifecycle. It does not require a separate skill, tool, agent, installation,
commit or publication.

## Sources of inspiration

Original synthesis informed by the design approaches of
[deslop-ui by Grant Evans](https://github.com/gwevans/skills),
[unslop by Damir Sokolovsky](https://github.com/heydamir/unslop)
(CC BY 4.0), [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design),
and [Vercel's Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines).
For web accessibility criteria, see [WCAG 2.2](https://www.w3.org/TR/WCAG22/).
These are references, not dependencies; follow the actual project's requirements.
