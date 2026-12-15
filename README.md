# Harvest Moon: Echoes of Teradea Flower Planner

Static page. Shows all 80 flowers in Harvest Moon: Echoes of Teradea &mdash; best season, soil, shipping price, seed price, and derived profit, plus where it grows wild when the source gives one. Filter by season or soil, search by name, sort by any column. A season view ranks every flower in season by profit.

## Data

Parsed from `../source.html` &mdash; bloxodes.com/wiki/harvest-moon-echoes-of-teradea/flowers, fetched 2026-12-15 &mdash; via `../parse.py` into `../parsed.json`, then converted into `data.js` by `../build_data.py`.

All 80 rows parsed, matching the source page's own "All 80 Flowers" title. 4 flowers (Orchid Cactus, Desert Rose, Rock Daisy, Desert Hibiscus) have no seed price in the source &mdash; they are grown from another flower or found rather than bought &mdash; so their profit is blank rather than a guessed number. "Where it grows wild" is populated for 18 of the 80 flowers in this fetch; the CHARTER's estimate of 29 did not match what the live page actually showed, so this is reported here rather than forced to match.

Profit is shipping price minus seed price. It does not account for regrowth, since the source's flower fields (unlike its crop fields) carry no harvest-count or regrow-interval data.

## Files

- `index.html` &mdash; the page
- `data.js` &mdash; the 80 flowers, also usable from Node via `module.exports`
- `test.js` &mdash; known-answer tests, run with `node test.js`

## Caveat

Single source, game version unstated. Shipping price and seed price may change with game updates. Verify in game before committing real playtime.
