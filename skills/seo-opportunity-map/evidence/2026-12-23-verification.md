# Next SEO Moves 5.2.0 — verification

23 December 2026. Status: **Verified; review due 2027-01-22.** Internal rehearsal on Scrollport's own public site; not Customer-proven. Nothing on the site was changed or published.

This version reads pages with Firecrawl Scrape and checks the site's own pages with ScrapeCreators' Google Search. Bright Data and Serper, which 5.1.3 used for those jobs, are leaving Scrollport. The method is otherwise unchanged.

## Brief

scrollport.com, United States, English, no Search Console export. The site ranks for 40 phrases, so this run tests the small-site rule, the rivals' gap and the new-page hand-off. Striking distance was last tested on a large public site on [14 October 2026](2026-10-14-verification.md), and that step hasn't changed. None of the 20 rivals found automatically sells something similar, so two were named: composio.dev and firecrawl.dev.

## What was checked

| Check | Result |
| --- | --- |
| All tools live at the documented prices before the run | Pass; planned maximum $0.272200 |
| Under 50 phrases: said under the title, rivals' gap leads | Pass: 40 phrases, none at positions 4–15 |
| Site search before each new page | Pass: five searches; three topics already had a page on the site, two passed as new pages |
| Today's results page for every move, AI Overview marked | Pass: six pages, all six with an AI Overview |
| Every position is today's or dated | Pass |
| Page read for every move | Pass: six reads, all status 200 with their main content; no second read needed |
| Five moves with an exact edit, the number behind it, effort and a done-when check | Pass: three updates and two new pages |
| Plan file for each new page, used by Article Brief + Draft | Pass: both parse; the brief ran from the first |
| Spend within the maximum | Pass: $0.264500 |

## A fault found and fixed during the run

The first set of six results pages named google.com for every result, because Google now sends each result through its own redirect. The run was stopped, the results-page tool was repaired and released, and the six pages were read again. The moves use only the second set. The first set cost $0.084000 and isn't counted in the run's total.

Finding the real addresses takes longer. The six pages were read one after another in about eight minutes, so this version tells the agent to start them together and then read each one. Two pages started together this way both finished within two minutes.

## Result

**Pass.** Evidence level Medium, because there was no Search Console export. About four minutes of research before the repair and ten after it, eight of them waiting for results pages one at a time.

## Receipt

| Purpose | Tool | Run ID | USD |
| --- | --- | --- | ---: |
| Home page read | `firecrawl.web-scrape` | b3ce8270-c492-4cd3-8a47-0c7066528d00 | 0.002500 |
| Find rivals, 20 rows | `dataforseo.organic-competitors` | 349997d2-c45d-4edd-8cc1-98fe931a71d8 | 0.020800 |
| Site sample, 100 rows | `dataforseo.ranked-keywords` | a7e433c7-43eb-4dd2-96db-a7afece11080 | 0.036800 |
| Rival 1 sample, 100 rows | `dataforseo.ranked-keywords` | 42cb38cc-797a-43e6-9d47-e4f2d782ce9c | 0.036800 |
| Rival 2 sample, 100 rows | `dataforseo.ranked-keywords` | bd63a715-795c-435f-bf2e-1bb40c678a6f | 0.036800 |
| Overview, 20 phrases | `dataforseo.keyword-overview` | c9492b87-1f71-49ea-8906-c0e022f496b9 | 0.020800 |
| Site search | `scrapecreators.v1-google-search` | 7acf039f-ebc6-46dd-b486-c555aa131738 | 0.002700 |
| Site search | `scrapecreators.v1-google-search` | 9fa493c3-37d9-4b79-b061-5a79d5acc63f | 0.002700 |
| Site search | `scrapecreators.v1-google-search` | bc9fdda0-1b64-4f39-aceb-352788538e1d | 0.002700 |
| Site search | `scrapecreators.v1-google-search` | 4df1749d-c1a6-4d3d-aad4-a769664b393f | 0.002700 |
| Site search | `scrapecreators.v1-google-search` | 4b77ad5a-4541-4dd6-9997-6e41d8c02faa | 0.002700 |
| Today's results page | `dataforseo.google-serp-organic` | 3ce7b09a-4c2c-47b8-8674-b29bea961013 | 0.014000 |
| Today's results page | `dataforseo.google-serp-organic` | 90c8b3e5-2a21-4bf1-9135-d18b3af79978 | 0.014000 |
| Today's results page | `dataforseo.google-serp-organic` | f684d140-5281-47e4-91ae-6fb6c416d309 | 0.014000 |
| Today's results page | `dataforseo.google-serp-organic` | b2bc3310-bcda-481a-ba65-396ed19c30a2 | 0.014000 |
| Today's results page | `dataforseo.google-serp-organic` | c62fcb25-9ef5-421a-b835-0faaabea502f | 0.014000 |
| Today's results page | `dataforseo.google-serp-organic` | f63fc36c-8ec8-4653-9497-ebaf27b7a29f | 0.014000 |
| Page read | `firecrawl.web-scrape` | c52dd137-4997-45e1-8e2c-5f29a4ea797f | 0.002500 |
| Page read | `firecrawl.web-scrape` | 0815f2cb-7847-4f89-8dd3-705bb7ceead5 | 0.002500 |
| Page read | `firecrawl.web-scrape` | 865f4f8c-7b6b-402d-aa1c-6656b3c6fcac | 0.002500 |
| Page read | `firecrawl.web-scrape` | 453e0685-9f9a-4040-87df-594d084a284e | 0.002500 |
| Page read | `firecrawl.web-scrape` | 4c9fcb45-e204-4243-a7b9-3d8aa7edbe3b | 0.002500 |
| **Total** | | | **0.264500** |

Not counted above:

| Purpose | Tool | Run ID | USD |
| --- | --- | --- | ---: |
| Results page before the repair, not used | `dataforseo.google-serp-organic` | 703cff36-340a-4881-886d-bb3e0290a85e | 0.014000 |
| Results page before the repair, not used | `dataforseo.google-serp-organic` | 71d382a4-92f8-4086-9498-27607e182060 | 0.014000 |
| Results page before the repair, not used | `dataforseo.google-serp-organic` | 19adc44b-1179-4c2d-8910-652e2438e6b7 | 0.014000 |
| Results page before the repair, not used | `dataforseo.google-serp-organic` | 5ee723ec-fd76-4d12-ba51-2eab256d79ca | 0.014000 |
| Results page before the repair, not used | `dataforseo.google-serp-organic` | f4c3e12e-47ec-46a5-9993-f4c00535a33f | 0.014000 |
| Results page before the repair, not used | `dataforseo.google-serp-organic` | f868626a-a0d0-49a2-b22f-dd269966a69b | 0.014000 |
| Results page, started together | `dataforseo.google-serp-organic` | cdcb51ec-31fe-4eef-95a4-022a417a8898 | 0.014000 |
| Results page, started together | `dataforseo.google-serp-organic` | b1e2ec19-c7bf-43d3-a682-22ebea62d3fb | 0.014000 |

## Limits

One site, one market and 100-row samples from one provider, so a phrase that wasn't seen may still rank. Results pages were checked on one day from one location. Technical SEO, indexing, links and conversions weren't checked. External review is still needed to establish customer value. This note omits raw provider payloads.
