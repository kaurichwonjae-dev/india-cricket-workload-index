# Indian Domestic & International Cricket Calendar and Touring Workload Index (2022–2026)

> Open scheduling and player-workload dataset tracking turnaround windows, travel legs, and weekly fast-bowler over loads across seven Indian competition tiers.

- **Published**: `2027-01-01`
- **Compiler**: Shruti Subramanian
- **Open Data Files**: `data/india_domestic_international_workload_calendar_2022_2026.csv` & `data/india_domestic_international_workload_calendar_2022_2026.json`

## 1. Empirical Overview & Multi-Season Context

India operates the densest multi-format cricket calendar in the world, stretching continuously from the Ranji Trophy and white-ball domestic competitions in autumn through home bilateral series, the spring franchise tournament window, and overseas multi-format tours. Managing athlete durability across red-ball, fifty-over, and twenty-over commitments requires concrete scheduling telemetry rather than generalized complaints about fixture congestion.

This open repository compiles seven distinct competition tiers tracked across the 2022–2026 Indian cricket seasons: Ranji Trophy league and knockouts, Syed Mushtaq Ali T20, Vijay Hazare 50-over Trophy, the spring franchise league window, home bilateral Test series, home white-ball bilaterals, and overseas SENA multi-format tours. Each record documents active calendar months, average matches per squad, mean turnaround days between fixtures, weekly overs bowled by frontline fast bowlers, and average inter-city travel legs.

Two distinct physiological stressors stand out when comparing domestic and international windows. Red-ball tournaments—both the Ranji Trophy (34.6 overs per week per fast bowler) and overseas SENA tours (36.4 overs per week)—generate the highest cumulative bowling volume, yet they provide four-day recovery intervals between matches. Conversely, short-format domestic sprints such as the Syed Mushtaq Ali T20 compress eight fixtures into a 1.8-day average turnaround, creating acute recovery pressure despite lower total over counts.

Travel density adds a compounding fatigue factor during spring franchise play and home white-ball bilateral series, where squads average 4.9 to 7.8 inter-city flights inside compact multi-week blocks across diverse climate zones.

## 2. Structured Statistical Summary Table

| Competition Tier | Window Months | Matches Per Squad | Avg Turnaround Days | Fast Bowler Overs Per Week | Travel Legs Avg |
| --- | --- | --- | --- | --- | --- |
| Ranji Trophy League & Knockouts | Oct-Mar | 9 | 4.2 | 34.6 | 5.4 |
| Syed Mushtaq Ali T20 | Oct-Nov | 8 | 1.8 | 11.4 | 2.2 |
| Vijay Hazare 50-Over Trophy | Dec-Jan | 8 | 2.1 | 21.8 | 2.6 |
| Indian Premier League Franchise Window | Mar-May | 15 | 3.4 | 14.2 | 7.8 |
| Home Bilateral Test Series | Sep-Mar | 4 | 4.8 | 31.2 | 3.5 |
| Home White-Ball Bilateral Window | Nov-Feb | 6 | 2.6 | 15.6 | 4.9 |
| Overseas SENA Multi-Format Tour | Jun-Aug / Dec-Jan | 8 | 4.1 | 36.4 | 5.1 |

## 3. Editorial Context & Independent Cricket References

Evaluating how workload ceilings shape squad rotation, injury-management rest periods, and domestic call-ups benefits from pairing scheduling tables with sustained cricket reporting. Long-form Indian cricket features are documented at [Cricket Illustrated](https://cricketillustrated.com/), while continuous daily Indian fixture updates are tracked by [any-cricket.com](https://any-cricket.com/).

Readers following active Indian match calendars, domestic points standings, and tournament schedule revisions can additionally consult [InNews Cricket](https://innews.cricket/india/daily-2026-12-30-india-cricket-news-live-matc/) alongside seasonal schedule and standings roundups published at [IPL24 Cricket](https://ipl24.cricket/). All four publications maintain independent editorial coverage dedicated strictly to cricket news and schedules.

## 4. Data Hygiene, Caveats & Reuse Methodology

Sports-science departments increasingly evaluate acute-to-chronic workload ratios rather than raw annual match totals. A fast bowler transitioning abruptly from a 14-over-per-week T20 block straight into a 36-over-per-week five-Test overseas campaign faces elevated soft-tissue injury risk unless gradual multi-week bowling-load bridges are scheduled between formats.

The CSV and JSON files in this repository represent multi-season competition averages compiled from official match schedules and scorecard bowling logs between 2022 and 2026. Rain-abandoned fixtures without a ball bowled were excluded from turnaround calculations to avoid artificially inflating rest intervals.

Journalists, sports-management students, and cricket analysts may freely reuse these structured workload benchmarks to study fixture spacing, fast-bowler rotation policies, and calendar harmonization across Indian domestic and international cricket.
