# Dashboards and admin UI

Applies to dashboards, admin panels, KPI screens, analytics pages, and any review of "looks AI-made". Where these rules and the general rules above differ for a dashboard, these win. `DESIGN.md` tokens still win over both.

Core rule: the number is the hero. Color, icons, shadows and gradients never compete with data, and every visual choice carries meaning. Remove decoration, never information.

### The 5 signs, in this order

1. **Gradients with no meaning.** Plain surface header, no gradient bar. Solid buttons, one primary CTA. Thin single-color chart lines, no fill under them. One accent. Color means something: green positive, red negative, brand color the primary action.
2. **Colored icon tiles.** Remove one-color-per-card tiles. If an icon is needed, one neutral muted color for all. Small muted label plus big number is enough.
3. **Flat hierarchy.** Four same-size KPI cards is the tell. With 3 or more metrics: one large primary card (the most important metric, biggest and heaviest, about 2.5-3x the secondary size, with its breakdown inside it) and the rest as compact secondary rows. With fewer metrics, still one leader.
4. **Everything floats.** Radius by element, as tokens: chips, tags, badges 6, fields 8, cards 12. Never one radius for all. Shadow only on what floats: dropdowns, popovers, modals, toasts. Cards and fields sit flat with a 1px subtle border or a surface step. Nested radius `outer = inner + padding` still applies where a child sits inside a padded parent.
5. **Generic text, fake numbers.** No "Welcome back, Name" and no emoji. Title states what and when: "Revenue · 1-31 August 2026". Explicit comparisons: "+12.5% vs July", not "vs last month". Each metric has its own delta with the right unit (`+3.1%`, `+0.4 pts` for rates). Delta is plain colored text, not a pill. Numbers have shape: `tabular-nums`, decimal alignment, consistent decimals and currency. Optional small sparkline beside the primary number.

### Modes

- **Review.** Read the design. One-line verdict; each of the 5 signs pass or fail, naming the exact element and the fix with values ("cards radius 16 to 12"); top 3 changes by impact. Offer to apply them.
- **Fix code.** Read first: gradients, icon tiles, card grid, `border-radius`, `box-shadow`, greeting, delta badges. Apply all 5 inside the existing structure, through tokens. Report what changed per sign.
- **Build.** Defaults: neutral surfaces, one accent, one primary KPI plus compact secondary ones, radius tokens 6/8/12, shadow on overlays only, specific title with period, tabular numerals, distinct deltas with units. Then follow the Method above.

### Sample data

Real data when it exists. When mock data is unavoidable, label it as sample, keep it varied and realistic (no identical deltas, no round percentages), and keep units. Never present it as a real fact or metric.

### Done when

All 5 signs pass, shadows only on overlays, radius from tokens, deltas distinct, screenshots inspected. Arabic dashboards stay RTL (see RTL and Arabic).
