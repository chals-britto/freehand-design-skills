---
name: freehand-enhanced-ds
description: Freehand V1 Enhanced Studio design system covering tokens, components (with ready-to-copy HTML/CSS), list and detail page patterns, the dispute docket pattern, content rules and the decision log behind them. Use this whenever building, changing or reviewing any Freehand V1 Enhanced Studio page or prototype, including invoices, exceptions, dispute dockets, contracts, payments, GL coding, or a new list or detail page "like Enhanced Studio", even if the request only says "V1", "enhanced", "Freehand list page", "match the studio", or shares a screenshot of these screens. Also use it to check a design or PR against the agreed Enhanced Studio decisions. Do not use it for the V2 / Studio orange redesign or Pando DS V1 (FAP) Figma builds.
---

# Freehand V1 Enhanced Studio design system

This skill holds what was agreed while building the Enhanced Studio prototype (https://claude.ai/artifact/3nHsfS72fAKxGfLYznm1Hm) with Charles, Murugesh and Utsav. It's checked against the production repo `qatipl-freehand/freehand-studio`.

The point is that every new page looks and behaves like the pages already approved, without re-deciding things that are already settled.

## How to use it

1. **Read `DESIGN.md`** before writing any markup. It has the foundations, the 27 components, the page patterns, the content and behaviour rules, and the decision log.
2. **Build from `snippets/`.** The skill is self-contained; it doesn't depend on any other repo.
   - `tokens.css` for every colour, size and radius
   - `components.html` for the markup and CSS of all 27 components (open it in a browser to see them)
   - `behaviours.js` for any list inside a scrolling detail page

   Copying beats re-creating: re-created components drift in small ways (a 32px dropdown instead of 36px, a blue link), and those are exactly the things reviewers have already pushed back on.
3. **Compare with `screens/`** at 1440×900 before calling something done.
4. **Check production when something isn't covered.** Use `reference/production-freehand-studio.md`, or the repo itself on `origin/main`, so you don't invent a component, column or status production doesn't have. If production doesn't have it either, ask Charles.

## Rules that are easy to get wrong

These came from review comments. Each has a reason, so apply the reason in cases not listed.

- **Sentence case everywhere:** "Dispute dockets", "Rows per page", "Rate overcharge". Proper nouns and acronyms keep their capitals. Production still uses Title Case; that's a known gap, so don't copy it.
- **No AI wording:**
  - Say "Suggested", "suggested action" or "N to review", never "agent", "AI" or "recommend(ation)".
  - Freehand Audit gets no "Agent" or "Automated" tag.
  - This is about descriptive copy. Product and nav names stay as they are ("Agents", "Ask Freehand", "Freehand Audit").
  - No em dashes or semicolons in sentences. Write short, plain sentences that say what happens.
- **Names, not codes:** "Rate overcharge", not `RATE_OVERCHARGE`. Drop rule codes in brackets.
- **Fixed terms:**
  - Dispute dockets (pages, nav, breadcrumb)
  - Disputes (the lines inside a docket)
  - Open · Escalated · Partly resolved · Resolved. "Settled" is not used; Utsav still has to confirm "Resolved".
- **Status filters on list pages are tabs, with a count chip in each.** Same tab as the detail page (Details / Activity): 14/500, grey when off, dark with a 2px orange underline when on. Pills are no longer used for first-level status (changed by Charles, Nov 3). The line under the tabs runs end to end.
- **Three table looks, one table component** (Nov 28, 2026): **List** = full width (table edge to edge, page parts keep 24px). **Section** = outlined card with 24px padding left and right, never full width, also in sheets and pop-ups (component 29); its pager is the range plus numbered pages, 10 per page. **Compact** = 32px rows, no checkbox, pager or sort, inside an expanded row, widget or popover (component 30). Nested = Section + expandable rows.
- **Second-level status is pills, not a second row of tabs** (component 28): Payments › Blocked invoices, or status inside a card. One pill always on; short labels, amounts in the tooltip.
- **Keep production's line structure.** One-line content stays on one line and truncates with a tooltip; two-line cells only where production stacks lines.
- **Links to other pages:** dark grey with a grey underline and a new-tab icon, opening a filtered list in a new tab. Never blue, never the icon alone.
- **Money:** disputed or held amounts in red; resolved amounts in green only when above 0; every other amount neutral. Two decimals, with the currency code in small grey after.
- **Rows per page:** 20 on list pages, 10 for lists inside a detail page.
- **Don't stub components.** The sidebar, toolbar and column picker are in the snippets. Anything else is in `reference/enhanced-studio-v106.html`, the full approved prototype (DESIGN.md §10 lists the functions). A columns button that doesn't open the picker counts as broken.
- **Same component, same look.** The footer pager, sort menu, dropdown filters and badges are identical on every page. Don't make a "slightly different" pager for one screen.
- **Ask Freehand:** orange-only rotating ring, docked bottom-right by default, and it moves up when a footer pager appears. It (and a chat bubble beside it) docks only bottom-right or bottom-left: while dragging, the page dims under a light scrim and both docks show as white placeholders, the nearer one outlined orange; on release it glides into that dock. Never left mid-screen.
- **Date filters use the date panel (component 23).** Presets with a check mark (one choice), Clear dates, Between / On or after / On or before and a month calendar. No "Any time" option. Past dates: Last 7 days, Last 30 days, This month, Last month, Last 90 days. Future dates (due, bid end): short windows such as Next 48 hours, By next Sunday, Next N days, plus the already-passed case.
- **Skeletons take the page's shape.** Each page loads with a skeleton that matches its layout (list, detail, multi-pane, table, timeline), so nothing jumps when the content arrives, however long it takes.
- **No page jumps.** Anything that changes layout (folded totals, pinned bars, minimum heights) must survive a re-render. A filter or page change made while a bar is pinned keeps the bar in place.
- **Measure, don't hard-code.** Offsets and spaces that depend on screen height are measured from real elements, and re-measured on resize. Check at 1280×720, 1440×900 and 1920×1080.
- **Tooltips wrap at 320px.** Every truncated value gets a tooltip.
- **Text links turn brand orange on hover.** Link text and its underline change to `#FE6301` on hover (View, Clear, Generate file, Rejected list…); at rest they stay dark grey with a grey underline.
- **Rows that open a slide-out look clickable.** Pointer cursor and row hover; the open row keeps a 2px orange left stroke; the sticky identifier column (Job ID, invoice #, lane name) underlines on hover.
- **Measure, don't eyeball, before calling a page done.** Open the new page and Enhanced Studio at 1440×900 and compare computed styles of the same parts (logo, nav item gap, workspace tile, status tabs, title, filter bar, table header and cell, footer). Any difference is a bug in the page or in these snippets; fix the snippet too.
- **No font smoothing, and keep line height 1.45 in every `font:` shorthand.** Both silently change how text looks.

## Where production and Enhanced differ

`DESIGN.md` §9 lists 24 known differences, such as Open status red vs amber, purple exception badges, the toast position and table padding.

- Follow Enhanced Studio by default.
- If your work touches one of those rows, tell Charles which way you went, so the open decisions get settled instead of drifting.

## Proposed vendor V2 patterns

`DESIGN.md` §11 and `snippets/proposed-vendor-v2.css` hold patterns proposed from the Procure V2 vendor portal (event header, danger button, bid field, confirmation dialog, lane card, rate match and more, numbered P1–P22). They are still waiting for design-team review.

- Use them for vendor V2 / Procure work (the Procure V2 vendor portal, not the V2 / Studio orange redesign).
- When you use one, say it's proposed (for example "P11 confirmation dialog, proposed").
- Don't treat them as approved for other products. Anywhere else, use only §2 and `components.html`; if a page needs one of these, ask Charles.

## Working with Charles

- **Multi-point requests:** restate your understanding and plan, and wait for his OK before editing a shared artifact.
- **"What do other products do?":** run a real web search and cite it; don't answer from memory.
- **Where things live:**
  - V1 work goes to the Enhanced Studio artifact.
  - The Seven Skins artifact is a frozen "before" comparison. Don't change it unless he asks.
- **Keep this skill current.** When a new decision is made, add a row to the decision log in `DESIGN.md` §8. If it changes a value, update `tokens.css` and `components.html` too.
