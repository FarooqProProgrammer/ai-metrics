# Black-and-white redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Give all 60 pages of `apps/admin` a new black-and-white layout without changing data, URLs or features.

**Architecture:** Grey tokens and a few shared layout components first, then the screens that use them, stage by stage. A colour-scan test with a shrinking `PENDING` list tracks what is still coloured.

**Tech Stack:** Next.js 15, React 19, Tailwind 4, shadcn components in `components/ui`, Recharts, Vitest, Playwright.

**Spec:** `docs/superpowers/specs/2026-12-31-monochrome-redesign-design.md`

## Global Constraints
- Paths are relative to `apps/admin`.
- Light only. Neutral greys only (`r = g = b`); colours live in tokens in `app/globals.css`.
- No change to data, calculations, API routes, database, auth, billing, URLs, titles, metadata, structured data or article text.
- No removed or new feature, action, filter, tab or export.
- Status is a text label plus icon; errors also get a 2px border. Multi-series charts differ by lightness and by dash, pattern or direct label.
- Fonts stay: DM Sans, Figtree, JetBrains Mono. WCAG AA text contrast, visible focus, reduced motion.
- Emails and PDF (`lib/email/`) are not touched.
- Tests change only where they assert old layout or colour, never a number.
- Invoke `ui-skills` and `hallmark` before UI edits; if ui-skills.com is unreachable, say so.

## Review Focus
1. A large or long value (`$1,234,567.89`, a 60-character name) at 375px: wraps or truncates, never scrolls the page sideways (Tasks 3, 6).
2. Empty, loading, error and not-connected states: each still has a heading and its action (Task 6).
3. Manager and member roles: same navigation items as today, nothing extra (Task 4).
4. A saved workspace colour: still saves and selects in the picker, shown as a grey with a non-colour name (Task 2).
5. Charts with several series or one data point: series stay distinguishable and visible (Task 2).

## Every task ends with
- [ ] Remove the task's files from `PENDING`.
- [ ] `pnpm --filter @usejunction/admin exec tsc --noEmit --incremental false` and `pnpm --filter @usejunction/admin test`: pass.
- [ ] Screenshots of the task's pages at 1280px and 375px (seed per `docs/testing.md`); no sideways scroll, nothing clipped.
- [ ] Commit and push.

## Tasks

### Task 0: Baseline
- [ ] Install, migrate and seed per `docs/testing.md`; run `pnpm verify:e2e`; record failures that exist before any change.
- [ ] Save "before" screenshots of the seeded pages to the scratchpad.

### Task 1: Colour scan and grey tokens
**Files:** Create `tests/helpers/colour-scan.ts`, `tests/monochrome.test.ts`. Modify `app/globals.css`.
**Produces:** `findColour(source: string): string[]`; `PENDING: string[]` (paths still coloured).
`findColour` reports non-grey hex, `rgb()`, `hsl()`, `oklch()` with chroma, Tailwind palette classes other than `gray|zinc|neutral|slate|stone`, `slate`/`stone` classes, and `brand-(yellow|orange|olive)`.
- [ ] Write tests: `findColour('#08758a')` and `findColour('text-emerald-600')` are non-empty; `findColour('#111111 bg-white text-neutral-500')` is `[]`; every file under `app/`, `components/`, `lib/` outside `PENDING`, `lib/email/`, `lib/workspace-colors.ts` returns `[]`; `app/globals.css` is never in `PENDING`; every `PENDING` entry still has a finding.
- [ ] Run: fails on `globals.css`.
- [ ] Set tokens: background/card `#ffffff`, foreground/primary `#111111`, muted/secondary/accent `#f5f5f5`, muted-foreground `#595959`, border `#e5e5e5`, input/border-strong `#c7c7c7`, ring `#111111`; success/warning `#3d3d3d`, destructive `#111111`; `--chart-1..5` `#111111 #4d4d4d #808080 #adadad #d4d4d4`. Point `brand-*` tokens at greys. Remove `.dark`, grid textures and the `.dark` custom variant; add `img, video { filter: grayscale(1); }`.
- [ ] Fill `PENDING` from the scan. Run: pass.

### Task 2: Status, chart and brand marks
**Files:** `components/status-badge.tsx`, `components/ui/state-chip.tsx`, `components/ui/chart.tsx`, `components/signals/signals-trend-chart.tsx`, every other Recharts user, `components/tools/tool-brand-icon.tsx`, `components/features/integration-provider-logos.tsx`, `components/auth/oauth-provider-buttons.tsx`, `components/workspace-icon.tsx`, `components/workspace-switcher.tsx`, `components/settings/workspace-settings-card.tsx`, `lib/workspace-colors.ts`. Create `lib/charts/series-style.ts`, `tests/components/monochrome-primitives.test.tsx`.
**Produces:** `seriesStyle(index: number): { color: string; strokeDasharray?: string }`; `workspaceShade(color: WorkspaceColor): string`.
- [ ] Tests: each `StatusBadge` variant other than `default` renders an `svg` and its text, `error` has `border-2`; `StateChip` renders an `svg` and `MERGED`/`OPEN`/`NOT MOVING`/`CLOSED`; `seriesStyle(0..4)` are pairwise different; `workspaceShade` returns a grey for all 8 `WORKSPACE_COLORS`, and `WORKSPACE_COLOR_LABELS` are `Shade 1`..`Shade 8`.
- [ ] Run: fail. Implement. Stored workspace hex values and `isWorkspaceColor` do not change. Logo files keep brand fills, get `grayscale`, and are listed in the scan's exclusions. A one-point series shows a dot or bar.
- [ ] Run: pass.

### Task 3: Shared layout
**Files:** Create `components/key-figure.tsx`, `tests/components/key-figure.test.tsx`. Modify `components/page-header.tsx`, `components/panel.tsx`, `components/ui/{button,card,table,tabs,input,badge,stat-card}.tsx`, `components/hub-nav.tsx`.
**Produces:** `KeyFigure({ label, value, detail, action }: { label: string; value: ReactNode; detail?: ReactNode; action?: ReactNode })`, root `data-slot="key-figure"`. `PageHeader` keeps its props.
- [ ] Test: renders label, `$1,234,567.89`, detail and action; the value has `break-words`.
- [ ] Run: fail. Implement: large display numeral, hairline rules instead of boxed cards, sentence-case labels.
- [ ] Run: pass.

### Task 4: App shell and public header/footer (end of stage 1)
**Files:** `components/{workspace-shell,app-shell,workspace-user-menu,brand-logo}.tsx`, `components/ui/sidebar.tsx`, `components/public/{marketing-top-nav,site-footer}.tsx`.
**Produces:** `navForRole(role)` keeps its signature and every `href`.
- [ ] Add to `tests/components/workspace-shell-navigation.test.tsx`: the href lists for owner, manager and member equal today's lists. Passes before and after.
- [ ] Redesign: white sidebar with a hairline edge, active item black on white text; flat top nav and footer.
- [ ] Tests pass; run `e2e/mobile-workspace.spec.ts` and `e2e/mobile-public.spec.ts`.

### Task 5: Home, pricing, sign-in and onboarding
**Files:** `components/public/home-*.tsx`, `hero-section.tsx`, `use-junction-home-content.tsx`, `app/{login,signup,forgot-password,reset-password,onboarding,connect,i,join,auth}/**`, `components/{auth,onboarding}/**`, public classes in `app/globals.css`.
- [ ] Each page: one headline, one sentence, one primary action first; forms in a single narrow column.
- [ ] Keep all copy, links and form fields. Rename colour-named classes (`public-btn-yellow`, `-teal`, `-on-teal`) to `public-btn-primary|outline`.
- [ ] `hero-section`, `home-*`, `device-connect-card`, `onboarding-experience` tests and `e2e/public.spec.ts`, `e2e/device-sign-in.spec.ts` pass.

### Task 6: Overview, usage, cost, work, people (stage 3)
**Files:** `components/{overview,dashboard,tools,features,team,developers}/**` and their pages.
Lead `KeyFigure` per screen: Overview `AI spend this month`; Usage `Estimated usage`; Cost `Your plan cost`; Work, the first state total; People, the existing invite action beside the title; member page `Sessions`. Other figures sit in one quieter row. On Overview, `What to do.` moves above the charts.
- [ ] For Overview, Usage and Cost add a component test: `[data-slot="key-figure"]` contains the named label and the fixture's value, also in a 60-character-name fixture. Run: fail. Implement. Pass.
- [ ] Each loading, empty and error state keeps its `h1` and action.
- [ ] `pnpm --filter @usejunction/admin verify:calcs` and `e2e/{workspace,developer,work-spend,tools-add-subscription,people-count,billing-seats,api-credits,opencode}.spec.ts` pass.

### Task 7: Rest of the signed-in app (stage 4)
**Files:** `components/{signals,activity,reports,settings,me,security,saas-billing,empty-states}/**`, `app/(workspace)/**`, `app/me/**`.
Lead: Adoption `Requests`; Signals `Sessions`; Reports, the existing send action; Settings, accounts, audit, my data: title then grouped hairline sections, no figure.
- [ ] Adoption and Signals: component test as in Task 6. Fail, implement, pass.
- [ ] Apply to the other screens; `e2e/{gdpr,navigation-performance}.spec.ts` pass.

### Task 8: Remaining public pages (stage 5)
**Files:** `app/(public)/**`, `app/contact`, `app/{error,global-error,not-found}.tsx`, the rest of `components/public/**`, `components/system-route-screen.tsx`, `lib/public/web-app-manifest.ts`, `app/layout.tsx` (theme colour only), `public/favicon.svg`.
- [ ] Article and legal pages: one readable column, plain contents list. Index pages: ruled lists instead of card grids.
- [ ] `seo-content`, `seo-live-pages`, `resource-*`, `site-icons`, `og-image` tests pass with no text change.

### Task 9: Finish
- [ ] Add test `expect(PENDING).toEqual([])`; it passes.
- [ ] `pnpm verify:e2e` shows no failure beyond the Task 0 baseline.
- [ ] Before/after screenshots for review; record the monochrome rule in `CLAUDE.md`.
