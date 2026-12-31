# design-ui

> An Agent Skill for purposeful, product-specific UI design and review.

## Motivation

An interface can look polished without making the user's task clear. This
skill helps agents choose a design direction that suits the product, preserve
its behaviour and essential information, and remove what does not help the
user. It does not prescribe a visual style or forbid familiar UI patterns.

## What It Does

- **Design:** consider different arrangements of content and actions, drawing
  on the actual workflow and relevant visual references.
- **Improve:** clarify priorities, wording, grouping and visual hierarchy
  while preserving the product's identity and behaviour. Adapt the task for
  smaller screens rather than merely shrinking the desktop layout.
- **Verify:** inspect the rendered interface, exercise representative user
  flows and relevant states, and distinguish verified behaviour from
  untested assumptions.

Use it for new interfaces, targeted UI improvements and design reviews.
Review-only requests produce findings, not edits. Unrelated backend changes
and general copy editing are out of scope.

## Verification and Limitations

Earlier revisions were evaluated through independent comparisons using
fictional interactive prototypes, including a voucher wallet, a film lab
estimator and a bicycle-share dock finder. Desktop and mobile interaction
checks and visual feedback informed the revision. Preference varied between
designs; the comparisons do not establish general visual or usability
superiority.

The current instructions were also evaluated on an equipment-loan dashboard
and a clothing-repair booking page. All compared variants passed the same
functional and data-preservation checks across three viewport widths. The
latter comparison evaluated guidance only, not full third-party harnesses.
The skill metadata and structure were checked. Automatic activation, less
capable models, cross-agent consistency and real-product performance remain
unverified. Functional checks are not evidence of accessibility conformance
or improved user outcomes.

## Getting Started

- [SKILL.md](SKILL.md): standalone guidance in the
  [Agent Skills](https://agentskills.io/specification) format.
- [develop-software](https://github.com/liminal-cipher/develop-software):
  a separate skill for implementation, requirements, testing and handover.
  Use both when the task includes design and software changes.

Ask a compatible agent to read `SKILL.md` directly, or place it in a
`design-ui` skill directory according to the agent's registration instructions.
Automatic discovery and explicit invocation vary by environment. The skill
itself requires no separate script, model, external service or runtime
dependency; visual verification depends on the agent's available tools.

**Example request**

> Review this screen on desktop and mobile. Identify whether users can easily
> find the main action, compare the rendered states, and propose only changes
> that improve the task.

## Status

Completed: first major revision of the skill instructions. The repository
contains guidance rather than a deployed service. Last reviewed 2026-12-31.

## References

The guidance was independently written, informed by
[Gokhan Kurt's UI critique series](https://x.com/gkurttech/status/2136014514784989589),
[unslop-ui](https://github.com/una/unslop-ui) (Una Kravets, MIT),
[deslop-ui](https://github.com/gwevans/skills) (Grant Evans, MIT),
[unslop](https://github.com/heydamir/unslop) (Damir Sokolovsky, CC BY 4.0),
[frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design),
[Vercel Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines)
and [WCAG 2.2](https://www.w3.org/TR/WCAG22/).
See [SKILL.md](SKILL.md) for additional sources. These are references, not
dependencies or design templates.
