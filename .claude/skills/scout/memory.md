---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-27 | company | home, about, platform, use cases, customer stories, careers, press, contact, partner page in six languages | curl -sL raw HTML: server-rendered, full text, no scraper credit | the YouTube channel of the founders' podcast by Firecrawl, links only |
| 2026-11-27 | company | founders' profiles and posts, the LinkedIn company page, the press | Exa search and fetch; Firecrawl fullenrich people/match for the four LinkedIn ids, 4 credits | none |
| 2026-11-27 | competitors | eventfirst, SMACE and Always Friday pages; the candidates' homes | curl -sL raw HTML, 33 reads | naboo.app by curl, a Vercel checkpoint of 190 characters, read by Exa fetch; meetreal.com 114 characters; spacebase.com empty |
| 2026-11-27 | audience | customer stories, use-case pages, job boards mirroring the company's ads | curl -sL raw HTML, 43 reads; Exa | /it/faq is a 404 |
| 2026-11-27 | narrative | Meta and LinkedIn ad libraries | Chrome, Playwright held by another chat | the hackathon page returns the home page; the press boost page an empty shell |
| 2026-11-27 | voice | stylesheet, font query, press kit logo files, company and founders' posts | curl -sL; Exa; Firecrawl branding as a cross-check | Instagram behind a login |
| 2026-11-27 | audience, deeper pass | Reddit threads, survey PDFs | Firecrawl search excerpts for Reddit; Firecrawl scrape for the Amex GBT and OICE PDFs | Reddit thread pages refused by Firecrawl, Exa and curl (403) |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
