# Ada Texts — Ada Split result page

Mobile-first single-page result page for the Ada Texts SMS bill agent, created in Shelled AI (project `Ada Texts`, `shelled://edd358eb`) and deployed as a standalone `index.html` for GitHub Pages.

## Preview

https://hlm428.github.io/ada-texts-result/

Demo fallback (no `?task=`): total $216.00, $72.00 each for 3 people, Bob → Charlie $24.00, Bob → Alice $18.00; expenses Alice/Dinner $90.00, Bob/Taxi $30.00, Charlie/Hotel $96.00.

## Data

With `?task=<task_id>` the page fetches `/results/<task_id>.json` (configurable via `BASE_URL` at the top of the script in `index.html`). Loading, error/retry, empty, and demo states are included. Amounts are formatted as $X.XX.
