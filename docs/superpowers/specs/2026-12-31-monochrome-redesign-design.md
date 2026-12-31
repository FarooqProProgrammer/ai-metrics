# Black-and-white redesign of the whole site

## Intent
Rebuild the UI and UX of every page in `apps/admin` in black, white and grey.
Assumed purpose (correct if wrong): a calmer product where spend, unused seats
and next actions are quicker to find.

## Goals
- A new layout for all 60 pages: public, sign-in and onboarding, signed-in app.
- One monochrome design system used by all of them.
- Each screen leads with one main number or action, then supporting detail.
- Tables and navigation that are easy to scan, on desktop and phone.

## Non-goals
- No change to data, calculations, API routes, database, auth or billing logic.
- No change to URLs, page titles, metadata, structured data or article text (SEO).
- No new features and no removed features.
- Emails and PDF reports keep their current look.
- The separate request to remove the CLI tool is parked.

## Anti-goals
- A number that differs from today's, or a lost action, filter, tab or export.
- A status that can only be told apart by shade of grey.
- A recolour that leaves the old layouts in place.

## Design rules
- Light only. White background, near-black text and primary buttons, neutral
  greys for borders, secondary text and fills. All colours are tokens in
  `app/globals.css`; no literal colour in components. The unused `.dark` block
  and grid textures go.
- Status (error, warning, success): a text label plus an icon; errors also get a
  heavier border.
- Charts: greys that differ clearly in lightness, plus direct labels, line dash
  or bar pattern when there is more than one series.
- Tool and vendor logos, photos and video are shown in greyscale.
- Keep the current fonts (DM Sans, Figtree, JetBrains Mono).
- Build on the existing shadcn components in `components/ui`.
- Text contrast meets WCAG AA; visible keyboard focus; reduced motion respected.

## Approaches considered
| Approach | Trade-off |
|---|---|
| Recolour only | Quickest; UX unchanged |
| Shared system first, new layouts for key pages only | Consistent and staged; minor pages change less |
| **Rebuild every page (chosen)** | Biggest change; most work and most risk to how data is shown |

Chosen by the user. The risk is handled by changing presentation only and
keeping data loading, component props and tests in place.

## Order of work
Each stage is reviewable on its own and leaves the site working.
1. Tokens, shared components, app shell and navigation, public header/footer.
2. Home, pricing, sign-in, sign-up, password, invite, join, connect, onboarding.
3. Overview, dashboard, work and spend, team, team member pages, tools.
4. Signals, activity, reports, features, accounts, settings, my data.
5. Remaining public pages: compare, solutions, for, guides, blog, resources,
   authors, legal, security, contact, system and error pages.

## Testing
- A test that fails if a non-grey colour appears in `app/` or `components/`
  (emails and PDF excluded).
- Existing unit, component, calculation and browser tests keep passing. Tests may
  change only where they assert old layout or colour, never a number.
- Each stage: screenshots at desktop and phone widths for review.

## Constraints and open points
- `CLAUDE.md` asks for a GitHub issue on the project board before code. This
  repository has Issues turned off, so none can be opened here.
- Work stays on `claude/sharp-euler-kqxlc9`.

## Left to the builder
Exact grey values, spacing, per-page layout within the rules above.
