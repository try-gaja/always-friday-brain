---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-27
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-27 | status: active | trust: trusted | weight: 0.75 | source: 01-foundations/02-audience/01-icp/icp.md · 05-projects/complete-your-brain/history.md -->

**How well an account fits Always Friday, from 0 to 100, read from outside with nobody on a call.** [HYPOTHESIS] The weights are our reading of 2026-11-27, built from the customers the company names and its own pages before any closed deal was read; they are re-derived from the CRM after the first 30 closed deals, won and lost.

## The rows

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | Italy, **10** | Spain, the United Kingdom and the rest of Europe, **5** | outside Europe, **0** |
| 2 | Size | the band of the segment, **25** | one band out, **13** | under 15 people, **0** |
| 3 | Their customers | business customers the company meets in person, **5** | consumer brands that launch to press and buyers, **3** | customers met only online, **0** |
| 4 | The role that opens the door | a head of People, an office manager, an executive assistant or a field marketing manager in seat for less than a year, **10** | the same role in seat longer, **5** | none of them, **0** |
| 5 | Events in the open | a retreat, offsite, kickoff, launch or client event posted by the company or its people in the last 12 months, **20** | a job ad that lists internal events among its duties, **10** | none, **0** |
| 6 | Funding or momentum | a round in the last six months, **10** | in the last twelve, **5** | older or none, **0** |
| 7 | Hiring | several roles open, **10** | one role, **5** | none, **0** |
| 8 | Offices and countries | three or more offices or countries, **10** | two, **5** | one, **0** |

Row 2 per segment: A, about 20 to 250 people; B, about 50 to 5,000; C, 250 and more.

## Where each row is read

| Row | Read from |
|---|---|
| Geography | the headquarters country of the LinkedIn company page |
| Size | the LinkedIn headcount |
| Their customers | the logos and case studies of the account's own site |
| The role that opens the door | a LinkedIn people search by title at the account, with the start date of the role |
| Events in the open | the account's LinkedIn company posts and its people's posts, searched for retreat, offsite, kickoff, convention, launch; the job boards for its open roles |
| Funding or momentum | the press and a funding database |
| Hiring | the account's careers page and LinkedIn jobs |
| Offices and countries | the locations of the LinkedIn company page and the contact page of the site |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
