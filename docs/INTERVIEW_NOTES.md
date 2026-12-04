# Interview notes: Account Research Agent (pre-sales)

Prep notes for talking about this project in an interview. Independent project: the pre-sales stage of a simulated
hotel engagement. The agent reads real public web pages about real companies; the eval also uses fictional companies
on purpose. Every number here is in a saved report in this repo or on the
[case study](https://vamsialla.com/projects/fde-account-research-agent.html).

## The 30-second version

Before a first client call, I used to spend an hour on a company's website, reports and news, and end up with notes
half of which had no link. This agent writes the brief: who they are, recent news, what guests say, tech hints, ten
questions, three use-case guesses and a short email. Every line has a source, and every quote is re-checked on its
page. When a company has almost nothing public, it says so instead of filling the gap.

## The decision I'd defend

**The critic is plain code, not a model.** It keeps only sentences that web search cited, scrubs personal data,
flags old news, and re-reads each cited page (robots.txt first) to find the quoted text. It can't be talked into
keeping a claim. The writer can only cite what the critic kept; anything else is dropped in code.

What it costs: code can't tell whether a sentence says what its source says. That needs a person, and 30 sampled
claims are ready to label.

## Numbers I'd quote

| Number | What it means | Source |
|---|---|---|
| 17/18 dev, 4/6 held-out | briefs passing every check (3 runs per company) | `eval/reports/research-2026-10-25-dev.md`, `eval/reports/research-2026-10-25-heldout.md` |
| 15/18 and 3/6 | the same, as measured before two fixes to my own checks | `eval/reports/research-2026-10-25-dev-asmeasured.md`, `…-heldout-asmeasured.md` |
| 88% / 68% | cited quotes found on their page, dev / held-out | the dev and held-out reports |
| $0.14, p95 about 109 s | cost and time per brief | same |
| $27,000 a year (base), $1,200 to $66,000 | projected prep time saved for 8 engineers: a projection, not a result | `docs/BUSINESS_CASE.md`, `scripts/business_case.py --scenarios` |

## What went wrong, and what I did

- **The email described me with the wrong title.** The first run's outreach emails said "I'm a Forward Deployed
  Engineer". No check looked at that. Now the writer never describes the sender, and a check fails any email that
  does. Lesson: read the outputs, not just the scores.
- **Two bugs in my own checks:** a hype-word check fired on a cited page's title, and a fictional-company check
  failed an honest "the closest matches are different businesses". Both fixed with the real sentences as tests.
- **Fictional companies with real near-namesakes** are the weak spot (honest in 1 of 3 held-out runs). Reported, not
  tuned.

## Likely questions

- *Why not let a model judge the citations?* A model can be argued with; the critic's job is to refuse. The open gap
  (does the sentence match the source) is exactly what a person should label first.
- *What would you change for a real team?* Run the six researchers in parallel (about 90 s to about 20 s), then
  label the 30 sampled claims to get an unsupported-claim rate.
- *How do you keep cost safe on a public demo?* Every step shows its cost; a run stops near $0.25; per-visit and
  daily limits; all live runs stop at $10 a month.
