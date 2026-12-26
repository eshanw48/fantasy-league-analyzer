# League Analyzer — ESPN Fantasy Football

Record lies. The numbers don't.

A dynamic analyzer for ESPN fantasy football leagues:

- **Power rankings** blending scoring average, all-play win%, and recent form
- **Luck index** — actual wins vs. all-play expected wins
- **All-play records** for every team, every week
- **Consistency** (scoring volatility), best/worst weeks
- **Weekly scoring chart** vs. league average
- **Title odds** via Monte Carlo simulation of the playoff bracket
- **League superlatives** — luckiest, most screwed, most consistent, biggest roller coaster

## Dynamic by design

- Paste any ESPN league link or ID + season to load **live data** from ESPN's unofficial fantasy API in the browser
- Team selector, week-range filters (full season / last 4 / last 6 / first 6)
- Optional 60-second auto-refresh for live weeks
- Ships with a **Union Boys (2026)** snapshot as the default dataset, because that league is private and ESPN blocks unauthenticated reads of private leagues

No credentials are collected or stored. Live mode only works for public/viewable leagues.

Built by Eshan Wadhwa.
