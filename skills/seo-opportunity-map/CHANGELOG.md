# Changelog

## 5.2.0 — 2026-12-23

Moves off tools that are leaving Scrollport, with a fresh live run.

- The check for a page you already have uses ScrapeCreators' Google Search
  ($0.0027) instead of Serper.
- Pages are read with Firecrawl Scrape ($0.0025) instead of Bright Data. A
  second read of the whole page replaces the backup reader.
- Results pages now come back with each site's real address, which takes from
  one to four minutes, so the agent starts all six together and then reads
  each one. A result whose address Google hid is named by its title only.
- At prices inspected on 23 December 2026 a run costs at most $0.2722, or
  $0.2514 when you name the rivals.

## 5.1.3 — 2026-11-09

Wording only: the Skill now says what leaves the conversation. Up to 20
shortlisted phrases, export queries among them, go through Scrollport to
DataForSEO and Serper, and page addresses to Bright Data; export rows and
metrics never do, and private queries are left out. The approval message names
the providers. ClawHub's security audit flagged the missing notice. The workflow,
tools, prices and the 14 October verification are unchanged. Adds a link to the Skill's page on scrollport.com (an example result, prices and setup), so readers on ClawHub and other mirrors can find it.

## 5.1.2 — 2026-10-18

Wording only: the summary no longer names an audience. It starts "It checks
what your site and two rivals rank for". The workflow, tools, prices and the 14
October verification are unchanged.

## 5.1.1 — 2026-10-14

From the second paid verification of 5.1.0 on cal.com, which passed every
check except that no new-page move survived, so the plan file and the Brief
this page hand-off went untested:

- Write a plan file for every CREATE candidate that passes its site search,
  including held ones; a held one shows [Brief this page] in the Held line.
- Keep a CREATE that passed its site search in the five unless today's results
  page shows a different page type wins.

## 5.1.0 — 2026-10-14

Fixes from the first paid verification of 5.0.0 (cal.com, United States:
five useful UPDATE moves for $0.26 in 11.4 minutes):

- State the honest time, about 10–15 minutes.
- Clean all three samples before use: drop rows from pages the site's users
  make (profiles, booking pages, user subdomains) and other brands'
  navigational searches. When most of the site's sample is dropped, say so
  and lead with the rivals' gap.
- Quote today's position from the results page; when today's page disagrees
  with a sample position or does not show the site, give the sample position
  with its data date.
- Keep at least two CREATE candidates among the six checked, so one usually
  survives the site search.
- Trim Details: drop the sources table that repeated the moves table; the
  moves table now carries the pages and dates checked.
- Plan files record the site search, so Article Brief + Draft does not repeat
  it.

## 5.0.0 — 2026-10-14

- Rename the Skill to Next SEO Moves (id unchanged) with the promise "Your next
  five SEO moves: which page to fix or write, the exact edit, and why."
- Open the result with five numbered moves (CREATE or UPDATE, page, exact edit,
  why with the number behind it, effort), a short held list and an evidence
  line. The nine-column table, sources, run ids, costs and limits move to a
  Details appendix.
- Ask for an optional Search Console export (queries and pages, up to 1,000
  rows each, plus the AI features report when available) with a one-line
  export instruction; without it the evidence is Medium.
- Add a striking-distance step: the site's phrases at positions 4–15 become
  UPDATE moves first.
- Check one live results page per candidate with
  `dataforseo.google-serp-organic`, mark AI Overviews and favour comparison,
  pricing and use-case pages over top-of-funnel posts. `serper.google-search`
  now confirms that no existing page covers a proposed new page.
- Each CREATE move writes a small plan file and ends with "Brief this page",
  handing its keyword, results page, rivals and page reads to Article Brief +
  Draft so nothing is bought twice.
- New defaults: one market, two auto-found rivals, three 100-row samples, a
  20-phrase overview, six results pages (five moves plus one reserve), up to
  six page reads and five moves. Maximum $0.275800 at 14 October 2026 prices
  ($0.255000 with named rivals), approved before the first paid call; above
  $0.30 needs a new approval.
- With under 50 ranked phrases, say so and lead with the rivals' gap. Missing
  volume reads "too small to measure", never 0, and volume ranks options rather
  than forecasting traffic.
- Retries reuse the original run: `get_run`, or the identical CLI command
  without `--new` (MCP/HTTP: the same idempotency key). Drop the unused
  `list_apps` control dependency.
- The 12 October 2026 evidence verified version 4.0.1; this version awaits its
  own paid verification run.

## 4.0.1 — 2026-09-15

- Point the existing workflow at the preferred published catalog route after duplicate consolidation; preserve its method, budgets and verification dates.

## 3.0.0 — 2026-09-07

- Combine market metrics, current search results and inspected page content into update/create/hold decisions.
- Select sample ordering for the research question and use a bounded extraction fallback only when needed.
- Add commercial-fit, source, owner and completion checks; reuse scoped budget approval.
- Rehearse on a public trade-business brief; keep customer proof false.

## 2.1.0 — 2026-08-31

- Add context-first intake and discriminating activation phrases.
- Add a reusable output artifact template and human-readable quality checks.
- Keep the verified tool route, cost ceiling and rehearsal evidence unchanged.

## 2.0.0 — 2026-08-31

- Move the canonical package into the SEO and search category repository.
- Rename the Skill id to `seo-opportunity-map` and retain the former public id
  as an alias.
- Keep the verified workflow, approval boundaries and evidence contract
  unchanged.

> Historical through 28 August 2026. Git history and GitHub releases are the
> canonical change record from version 1.1.0 onward.

## 1.1.1 — 2026-08-29

- Reject or defer ambiguous topics whose relevance cannot be supported.
- Require page mapping and live-result inspection before recommending new
  content when target-page ownership remains uncertain.

## 1.1.0 — 2026-08-28

- Remove maintainer-only authoring guidance and redundant version metadata from
  the runtime package.

## 1.0.2 — 2026-08-28

- Adopt the shared Scrollport outcome category and capability-to-tool contract.
- Combine the public summary into one concise description.

## 1.0.1 — 2026-08-27

- Split approval into target/discovery, exact selected-competitor and exact
  shortlisted-topic checkpoints.
- Keep all three phases inside one reserved $0.100000 workflow ceiling.

## 1.0.0 — 2026-08-27

- Publish the first verified Organic Opportunity Map workflow.
- Bound the trial to one target, two competitors and ten validated topics.
- Require explicit labels for sampled absence, provider facts and agent
  inference.
