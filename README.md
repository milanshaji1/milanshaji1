# Milan Shaji

I build data and AI systems, test whether they work, and publish the answer either way.

I'm finishing Data Science and Business at QUT, and looking for a graduate or junior role as a data analyst or data scientist from **February 2027**. I live on the Gold Coast and I'm open to relocating within Australia.

**[Portfolio and résumé →](https://milanshaji.com)**

### Featured projects

**[Gold Coast Crash Hotspots](https://github.com/milanshaji1/gold-coast-transport-evidence)**: where should road-safety investigation start on the Gold Coast? **[Open the dashboard →](https://milanshaji.com/gold-coast-transport-evidence/)**

- I ranked 500 m squares by their serious crashes in 2021–2023, using Queensland Government open data. The top 20 cover 0.35% of the city and held **55 of the 695 serious crashes in 2024**, about 23 times their share by area. In 2025 the same squares held 40 of 661.
- Most of those squares are on state roads, so I added a separate list for the roads the council manages. 2025 was its first test on new data. It caught 38 of 365 serious crashes on council roads, twice as many as the combined list.
- Python and SQL, a spatial check in BigQuery, and a Power BI report on a star schema with DAX measures.

**[Dispatch](https://github.com/milanshaji1/dispatch)**: a daily brief on Australia's electricity market, checked against its own data.

- A LightGBM model flags the regions most at risk of a price spike. Allowed to flag one region-day in five, it caught **69% of spike days in the backtest**, against 58% for the best baseline. In the six months after that it caught 49%, against 46%. The README explains the drop.
- Claude writes the brief, and every figure it cites is re-run against the database before anything is published. From 3 July to 24 December 2026 it published 159 of them.

**[PaperTrail](https://github.com/milanshaji1/paper-trail)**: a stock screener that tests its own advice.

- It rates about 1,550 US stocks and 50 cryptocurrencies, replays its rules over past prices, and trades them forward with simulated money next to an index fund.
- The ratings haven't beaten the index fund. On 200 random groups of stocks over 14 months, the best of its three risk settings came out ahead in 40.
- A second strategy, momentum, went from 39.6% a year to 15.1% once I took the hindsight out of the list of stocks it could choose from.

**[Gesture Canvas](https://github.com/milanshaji1/gesture-canvas)**: a particle scene that follows your hand, and that you change by typing. Claude turns a phrase such as "make it blue and slow" into settings, and they have to pass a strict check before anything changes.

**[Handtracked VFX](https://github.com/milanshaji1/handtracked-vfx)**: three live video filters stretched between the fingertips of your two hands, made in TouchDesigner.

### Tools I work with

Python · SQL · R · Power BI / DAX · Tableau · BigQuery · PyTorch · JavaScript / Node.js · AWS (S3, EC2) · TouchDesigner
