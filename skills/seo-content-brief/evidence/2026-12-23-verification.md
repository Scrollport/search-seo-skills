# Article Brief + Draft 4.2.0 — verification

23 December 2026. Status: **Verified; review due 2027-01-22.** Internal rehearsal on Scrollport's own public site; not Customer-proven. Nothing was published.

This version reads pages with Firecrawl Scrape, runs the site search with ScrapeCreators' Google Search, and takes readers' questions from Reddit and Quora. Bright Data and Serper, which 4.1.3 used, are leaving Scrollport, and no live tool returns Google's own related questions.

## Brief

Topic: "claude connectors", United States, English, for founders and small teams who use Claude. Started from the plan file that Next SEO Moves 5.2.0 wrote the same day. Agreed maximum $0.118700.

## What was checked

| Check | Result |
| --- | --- |
| All tools live at the documented prices | Pass |
| Plan file reused without paying again | Pass: demand, today's results page, the site search and one page read |
| Fewer than three related phrases in the plan, so ideas and the overview were bought | Pass: 3 of 50 ideas held both key terms, 14 variants added, 16 of 20 phrases measured |
| Questions listed with where each came from | Pass: three from Reddit threads, two from measured search phrases and one from ChatGPT; Quora returned none |
| Three ranking pages read | Pass: #2, #3 and #4, all status 200; #1 is a video |
| ChatGPT answer recorded with its sources | Pass |
| At most 10 sources, at most two per publisher, at least one primary | Pass: 7 from 6 publishers, two of them primary |
| Every heading has a source or [you] | Pass: seven headings |
| Draft has the editing label, a meta title with the target phrase, citations that match its list, placeholders and the 28-day check | Pass: four placeholders |
| Spend within the maximum | Pass: $0.080500 |

The results page and the site search weren't bought in this run. Next SEO Moves bought them earlier the same day with the same tools and inputs. The re-pick and update-an-existing-page branches were last tested on [14 October 2026](2026-10-14-verification.md) and haven't changed.

## Result

**Pass.** Evidence level Medium: both source searches returned mostly the product maker's own pages, so there were seven usable sources, one short of Strong. The brief says so. Research, brief and draft took under three minutes with the results page already in hand; that page alone can take one to four.

## Receipt

| Purpose | Tool | Run ID | USD |
| --- | --- | --- | ---: |
| Keyword ideas, one seed, 50, default order | `dataforseo.keyword-ideas` | c1febe1e-7322-49ab-8b74-4bb8942ce3e6 | 0.026800 |
| Overview, 20 phrases | `dataforseo.keyword-overview` | 72356810-f268-4154-86b2-14abb33cf2fc | 0.020800 |
| Questions on Reddit and Quora | `scrapecreators.v1-google-search` | 3e499d95-643e-440c-9be2-4bcefa8ca483 | 0.002700 |
| Page read, #3 today | `firecrawl.web-scrape` | bb876153-f925-461a-beb9-2670a5e1bc65 | 0.002500 |
| Page read, #4 today | `firecrawl.web-scrape` | d04e85a1-6f33-44a8-a0c5-3b7681591621 | 0.002500 |
| ChatGPT answer with sources | `dataforseo.chatgpt-search` | bba9d5ba-4dd7-41f0-a2a7-a8e3a61936bb | 0.005600 |
| Source search 1: the reader's question | `exa.search` | b87b3a5e-4cde-4722-99f0-9610081acb9e | 0.009800 |
| Source search 2: primary sources | `exa.search` | 38c35fc7-99f4-4403-8fcb-3c69f6d0f52c | 0.009800 |
| **Total** | | | **0.080500** |

Reused from the plan at no cost:

| Purpose | Tool | Run ID |
| --- | --- | --- |
| Today's results page | `dataforseo.google-serp-organic` | 3ce7b09a-4c2c-47b8-8674-b29bea961013 |
| Site search | `scrapecreators.v1-google-search` | 7acf039f-ebc6-46dd-b486-c555aa131738 |
| Page read, #2 today | `firecrawl.web-scrape` | 453e0685-9f9a-4040-87df-594d084a284e |

## Limits

One market, one day. The ChatGPT answer varies between runs. Reddit threads were read from their titles and snippets, not opened. Steps inside the product it describes change often, so the draft asks for them to be followed once before publishing. External review is still needed to establish customer value. This note omits raw provider payloads.
