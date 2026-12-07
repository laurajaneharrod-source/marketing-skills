# Paid media skills

Skills that make one paid media buyer work like a team of senior buyers. They run in Claude Code, Claude (Cowork) and any agent that reads `SKILL.md` files.

Written by Laura Harrod, from judgement and mental models built over a 10-year career in paid media.

An agent straight out of the box does not know your business. It will happily scale your cheapest campaign without knowing that its leads never pay. So this pack learns the business first, writes what it learns to one file, `BUSINESS.md`, and every other skill reads that file before it does anything.

The pack only drafts. It never changes an ad account. Every change it suggests is a draft for you to check and load yourself.

Version: `v0.1.0`

## Install

Claude Code (from your project folder):

```
npx skills@latest add laurajaneharrod-source/marketing-skills
```

Claude (Cowork): add the `.plugin` file from the [releases page](https://github.com/laurajaneharrod-source/marketing-skills/releases).

## From install to your first read

Three steps.

1. **Run `learn-the-business`.** It has two modes. Quick-start is twenty short questions, one ask each, in four batches, and takes about fifteen minutes. Full asks for every field, the most useful first; stop when you like and the rest stays `unknown` for a later refresh. Share what you have: platform exports, a plan, past write-ups. With no files, it starts asking at once. Point it at a whole drive and it asks which few files to read first. It reads what you share, asks which mode you want, asks for the rest and shows you the draft. Say yes and it saves `BUSINESS.md` as `approved`. See `examples/BUSINESS.example.md` for a finished one (an invented business).
2. **Run `start-here` with your question.** It checks the profile and points you to one of the nine skills below. If no skill covers the job, it says so plainly.
3. **Run that skill.** It reads `BUSINESS.md` and your exports, then gives you its answer first and the draft changes below it. That is your first read.

After that, correct it when it is wrong. Run `learn-from-corrections` at the end of a session: it turns your corrections into rules, once you approve them, so the next run does not repeat the mistake.

If you give corrections and leave before approving them, it saves each as "provisional, to confirm" so the next run still uses it. The next reply opens with those lines for a yes or no. A provisional rule never overrides one you have confirmed.

### What a draft profile means

If you are away when `learn-the-business` runs, it still saves `BUSINESS.md`, built from your files and marked `draft, unconfirmed`. Every skill reads it and says in one line that it is unconfirmed. Anything the skill had to assume is tagged `(assumed)`, and a gap reads `unknown`. An unknown switches off only the calls that need it; the rest of the read goes ahead.

With the draft you get five questions at most, ranked by how many calls each one unlocks. The ones you can answer alone in ten minutes are marked. Your yes turns the draft into an approved profile.

## The skills

| Skill | Answers |
|---|---|
| `start-here` | Which skill fits this question? |
| `learn-the-business` | Builds and refreshes `BUSINESS.md` |
| `learn-from-corrections` | Turns your corrections into saved rules |
| `search-term-triage` | What to negate, route or add from the search terms report |
| `keyword-expansion` | Which new searches to cover beyond the keywords you already have |
| `keyword-prune` | Which live keywords to keep, cut, hold or fix, with two cut lines |
| `search-ad-refresh` | Which search ad lines work, where ads are tired or off-intent, and the next headlines and descriptions to upload |
| `upper-funnel-weekly` | The weekly cycle for video and prospecting: triage, creative, audience, placement, one batch of changes |
| `chatgpt-ads-weekly` | The weekly read for a ChatGPT ads account, and a set-up check before launch |

These nine are the whole release.

## What is in the pack

```
LICENSE
README.md
skills/
  paid-media/
    README.md  (this file)
    examples/
      BUSINESS.example.md
    chatgpt-ads-weekly/SKILL.md
    keyword-expansion/SKILL.md
    keyword-prune/SKILL.md
    learn-from-corrections/SKILL.md
    learn-the-business/SKILL.md
    search-ad-refresh/SKILL.md
    search-term-triage/SKILL.md
    start-here/SKILL.md
    upper-funnel-weekly/SKILL.md
```

## How they behave

- **Draft only.** No skill changes your ad account. Every change is a draft for you to upload or approve.
- **After the click wins.** Calls rest on qualified conversions, paying customers and value from your own data, where you share it. With platform counts only, the skill says so.
- **Answer first.** Every skill opens with the answer or a status in 150 words or fewer. In the search, ad, upper-funnel and ChatGPT ads skills, detail sits below it and full tables go to an appendix.
- **Honest about gaps.** "Unknown" is an allowed answer. Every fact in `BUSINESS.md` is tagged as stated by you, taken from data, or assumed, and outputs say which figures are provisional.
- **Your figures come first.** A rule or figure you have saved beats everything else. Where you have saved none, `learn-the-business` asks which benchmark you want each read to use. With no choice on file, a skill asks you. If you are not there, it works down this order and says which one it used: the account's own history, from a period at similar spend; the platform's benchmark or the pack author's rule of thumb, named as such; the skill's own default, labelled as a default.
- **Two routes.** The search, ad, upper-funnel and ChatGPT ads skills each offer two. The full read waits for enough data and tests for noise. The quick read is a judgement call for accounts with little data or buyers in a hurry, and is labelled as one. You set your default in `BUSINESS.md`.

## Works for

Ecommerce, lead gen, sales-led and subscription businesses. The full read suits accounts with enough spend to test, and some down-funnel data. It works from plain platform exports on day one. With exports alone, expect a read on meaning: which searches, keywords and ad lines fit the business. Calls on cost need a target in the account's currency and a conversion count you trust, and they get better with CRM or warehouse data joined in.

## What this release covers, and what it does not

- **Deep:** Google Search: search terms, new keywords, keyword pruning and search ads.
- **Covered:** Microsoft Advertising search, where its features match Google's. The weekly cycle for Demand Gen, YouTube and Meta prospecting: campaign triage, pace against plan, the ad, audience and placement reviews inside that cycle, and a one-line budget call. ChatGPT ads: the weekly read and a set-up check before launch.
- **Not in this release:** budgets, pacing and targets (outside the pace check in the weekly upper-funnel cycle); customer quality reads; tracking audits; landing page and form checks; one-off creative reads and briefs; new channel launches; the design and reading of holdouts and geo tests; weekly reporting. Also outside the pack: Performance Max and Shopping feed optimisation, Meta account structure and Advantage+ set-up, building tracking or server-side events, LinkedIn, TikTok and Microsoft-only features. Skills say so when a question falls outside them.

## Getting your data in

Exports are the main route: keyword, search term, ad, campaign and change history reports from each platform, plus a file from your CRM or warehouse with qualified conversions and revenue by campaign. For search work, export your negative keywords and shared negative lists too. Connectors and API tools work too, but they are optional. A live pull is fine for reading: it can step through time periods and slice the data well when the ask is specific. Keep each pull to one narrow question and one table. A result that comes back cut off or paged is partial: the skill says so and re-runs a smaller pull, and never reads part of a list as the whole. Even when a connected tool could change the account, the pack does not: an upload file you load yourself is quicker than a tool clicking through edits.

A few things trip people up with Google Ads downloads. The "CSV" file is often UTF-16 and tab-separated, with a title line and a date line above the real header row. The search term and keyword skills look for the real header row first and drop totals rows before they add anything up. Before any analysis, each of those skills confirms the file is the report the job needs: search term work needs a search term report, and a keyword report will not do. If you share the wrong one, the skill tells you which questions it cannot answer from it.

## Licence

MIT. See `LICENSE` at the top of the repo.
