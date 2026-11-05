# QA Gate — run before every HTML delivery

The gate is a BUILD step. Run it, fix, rerun. Deliver only when everything passes. Learned from a 29-route site + 7-page portal where every pass still found 2–6 real bugs.

## 1. Render matrix
- Every route / page × widths **1920 / 1440 / 1024 / 768 / 430** × **dark and light**.
- Check per render: no horizontal scroll (`scrollWidth > innerWidth`), no overlap, no clipped labels, headlines not wrapping into orphans, cards equal height in a row, photos not stretched, HUD chips off the subject.
- If anything overflows, list the elements whose right edge passes the viewport — but remember absolutely-positioned children of scroll boxes count too.

## 2. Retina check
- Screenshot at device scale 2 for any text drawn on or over photos (logos, chips, stats). Blurry text = it was baked into the image; make it live.

## 3. Text scan
- After rendering each route, scan visible text for `undefined`, `NaN`, `null`, `[object Object]`. Any hit fails the gate.

## 4. Interaction script
Automate (e.g. Playwright) and assert results, don't eyeball:
- Every form: invalid input shows an inline error and focus moves to it; valid input shows success.
- Every tab / radio group: click + arrow keys change selection and panels.
- Filters, sort, search, pagination: row counts change as expected; empty result shows the empty state.
- Real state triggers: loading appears, unknown ID shows empty, the demo error trigger shows error.
- Menus / drawers / sheets: open, Escape closes, closed state is `visibility:hidden`.
- Zero JS errors (`pageerror`) across all routes.

## 5. Brand & images
- Logo placement per `brand-imagery.md` on every photo in both themes, zoomed to 100%.
- Same photo not used twice on a page.

## 6. Delivery
- Publish significant revisions as a NEW link so the user can compare versions; small fixes update the same link.
- Report results only, in short: what changed, what was fixed during the gate, gate passed at which widths.
