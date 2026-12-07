---
name: keyword-expansion
description: Finds keywords a Google Ads or Microsoft Advertising account does not bid on yet, starting with clicked search terms worth adding, then new phrases from account data, customer research, BUSINESS.md and organic data, none repeating what is live. Use when the buyer says "find new keywords", "keyword research", "expand my keywords", "cover more searches", "what else should we bid on", "we have run out of obvious keywords" or "turn this research into keywords". For negatives or a whole search terms report, use search-term-triage; to keep or cut live keywords, use keyword-prune.
---

# Keyword expansion

Written by Laura Harrod, from judgement and mental models built over a 10-year career in paid media.

This skill answers "what else should we bid on". It drafts new keywords in order of evidence: clicked on-intent search terms with a conversion, then unseen searches. Terms seen with impressions only are ideas, rarely drafts. It does not draft negatives (`search-term-triage`), cut or re-enable keywords (`keyword-prune`), or change the account.

## Hard rules

1. **Check every suggestion against live keywords and negatives, or their stand-in.** Repeats are the commonest failure; a missing list never stops the draft.
2. **Clicked on-intent terms lead the list,** by the shared ADD rule. Negatives and other clicked terms belong to `search-term-triage`.
3. **One label in the shared order for every candidate.**
4. **Tag every phrase's source:** customers' own words, the account's data, organic data, or invented. A phrase in no data file needs a volume source before upload.
5. **Claim nothing about competition or cost per click without planner or auction data.**
6. **Never the business's own brand as a competitor,** and competitors only as the shared rule allows.
7. **New keywords are a change,** batched and dated by the shared rules.
8. **Draft only, and keep page one short.** The buyer uploads.

When rules clash: a section 10 rule, then a section 9 entry, the lane list, defaults.

## Before you start

Read `BUSINESS.md` (sections 1 to 11). Missing: stop, point to `learn-the-business`, and offer a quick-start: intent groups and their pages, brand and competitor names, the good and poor customer's search words, target cost per qualified conversion per market, and the match type set-up. A profile marked "draft, unconfirmed" is read as it stands, said in one line; lines marked "provisional, to confirm" are used, and never override a confirmed line.

**No intent map?** Propose one group per ad group, marked assumed; offer to save it through `learn-the-business`.

Data stocktake. Confirm each file is the report it claims, and open it in full or by script, never a preview. List what you read and what each gap does:

- **Search terms report,** with ad group, match type, status, impressions, clicks, cost and conversions. Missing: no adds from search terms; say so.
- **Live keywords** (every status) **and negatives,** plus other skills' drafts for the same slot (section 7's "Existing negatives" line says where negatives live). Missing or partial: the shared stand-in.
- **Down-funnel data** and any quality column. Missing: platform conversions; say so once.
- **Customer research.** Missing: angles rest on section 2 alone. **Organic data** (a search console export). Missing: skip it.
- **Volume data** (a planner or research export, with its pull date). Missing: volume reads "unknown", which blocks only phrases found in no data file.
- **Impression share lost to budget, and the change log.** Missing: headroom unknown; go-live "to confirm".

"Today" is the date the buyer gives, else the last complete day in the data. Buyer away: profile values tagged stated or data count as confirmed; one tagged assumed is named in a line and never holds up a call.

## Shared rules: search-term-triage, keyword-prune, keyword-expansion

Same text in all three skills, so one item gets one call. They win over the rest of this file.

**Who owns what.** Only `search-term-triage` drafts negatives; only `keyword-prune` pauses or re-enables keywords. First row that fits:

| Phrase | Owner | The other two |
|---|---|---|
| An enabled keyword in the market, or a close variant | keyword-prune | triage: KEEP, no negative with its text (ruled out: prune alone asks the buyer); expansion: DROP |
| A paused or removed keyword, or a close variant | keyword-prune (past cut check) | ASK, "a past cut"; never re-add |
| Has clicks in the evidence window, on-intent, not a keyword | triage and expansion alike, by the shared ADD rule | prune: HOLD (new) once added |
| Has clicks, anything else | search-term-triage | expansion hands it over |
| Anything else | keyword-expansion | |

A **close variant**: the same words in another case, number, spelling or order. The same meaning in other words is a new term.

**Live or excluded, without the exports.** An enabled keyword is one a keyword export lists as enabled, or one the search terms report shows with status Added, or on a row typed plain exact match (no "close variant" tag). Enabled inside a paused ad group or campaign counts as paused. A row with status Excluded is an existing negative there, level unknown. A missing or partial export never stops the job: draft on these stand-ins and mark each list "check against live keywords and negatives before upload".

**Bars, windows and floors.** Each takes the first that exists: (a) the buyer's figure, from the profile or asked now; (b) the account's own history, only from a period at similar spend scale, with a stretch multiplier if the buyer wants one; (c) the platform's benchmark or the pack author's rule of thumb, named as such; (d) this file's labelled default. Section 8's read table holds the buyer's figures ("Readable after spend of" for the spend tests, "Minimum count" for proven, "Fails at" for losing's cost, "Window"), and its "Benchmark source" line the next source.

**The bar** is the cost per qualified conversion an item is judged against ("target" in this file's cost and spend tests). It already holds any incrementality factor; inside a holdout or other incrementality test, platform cost flags nothing. No section 4 target for the market: what its "No target yet" line says to read against, else the account's own cost per qualified conversion over every row in the file for that market (platform conversions if no qualified data), labelled "account's own, this window". A target in another currency: convert at section 6's "Planning exchange rate" and say so. Never a recalled rate. No rate in the profile or files: show the target in its own currency, say cost calls against it are off, and ask; judge on the account's own figure meanwhile.

**Evidence window:** the buyer's; none named: every date the files cover, stated; pulling data yourself: the 180 days to the last complete day (default; full-history review 12 months). A window the buyer names for listing ("this week's terms") only sets which items are listed. A short file never makes a call provisional. Down-funnel stages count only matured days (section 3).

**Proven:** qualified conversions in the evidence window, summed across the market's campaigns, at a cost each at or under the bar; how many is the buyer's count (section 8), else two (default). Expansion seeds from proven items; prune never cuts on cost a keyword at or under its bar.

**Losing** (a search term; defaults): spend of 2 × the bar or more with no qualified conversions, or cost per qualified conversion over 2 × the bar.

**Words used in all three skills.**

- A **theme** is a group of keywords or search terms that share a meaning (one need, in different words) inside one intent group. It may span ad groups, and the whole campaign where section 7's intent groups are only ad group names.
- Data is **thin** when the campaigns read hold fewer than 30 conversions in the evidence window (default).
- **The campaign's own rate** is the campaign's qualified conversions ÷ its conversions over the evidence window: the file's campaign total row, else every row summed.

**Adding a clicked term (ADD).** Triage (ADD) and expansion (DRAFT, "Add from search terms") list the same rows. A term with clicks in the evidence window that is on-intent, not losing and not a keyword is an add; only group 1 below is drafted, as exact, in the campaign that holds exact for that intent. Add it as broad too only when it opens a keyword domain the account does not cover yet; say so and pass it on for keyword research. The ad group, first that fits: the one section 7 names for the term's intent group; else the live ad group with the most enabled exact keywords in that group; a tie or none: "ad group to confirm", one ASK per intent group, never your own pick. The groups: (1) Conversions in the evidence window summing to 1 or more (under 1 counts as none): drafted as a keyword. That is the pack author's floor; the buyer's own floor (section 8) wins. (2) No conversion yet, and at least the click floor (section 8, else 2 clicks (default)): not drafted. Group these by theme and judge the whole theme, live keywords included: clicks at or over the floor, converting per click at under half the campaign's rate (default) or not at all, make it a landing page test candidate, listed with its terms, clicks and cost. Otherwise its terms are just "group 2, not drafted". (3) The rest: "seen once", kept in the appendix file, not drafted. The reply shows group 1, most conversions first, then group 2's themes. Never drop a group 1 term for want of a target or a longer window. Adds tagged "how-to" form their own block at the end.

**After the click first.** Use any after-the-click quality column on file (section 2's "Marker in the data, for qualified share" names it); internal data beats platform counts. A column nobody has defined may rank themes, said as such; it never sets counts, and ASK what it measures before it decides a cut. No down-funnel join: qualified conversions = conversions × that share; if the platform action is already the qualified event, never multiply: the share is a side read. Read it by theme before drafting a new keyword. A theme whose live keywords sit below the campaign's own rate is "weak after the click": no new keyword without an ASK, shown with both rates.

**Readable date:** the day an item's spend in the evidence window (since launch, if added inside it) reaches 2 × target (its **readable spend**, default), at its average daily spend over the last 30 complete days (default). Not yet live: 30 days after go-live (default). Over 90 days away (default): "low volume, no call"; low volume alone never cuts or negates. Still no call 90 days on (default): ASK once, keep or pause.

**Labels.** One per item; the first that fits wins:

1. A name. The business's own name, misspelt or run together: own brand, even with a rival in the same search. A brand the business sells (section 1) is a product term: go to 3. A search meant for another company's own customers (its opening hours, phone number, login, order tracking): ruled out. A company or tool by name (a rival section 7 names included): if it meets the same need as the business, competitor. If its product is plainly something else, ruled out. If you cannot tell, label "named tool, not checked" and put the whole list in one ASK with clicks, cost and conversions; never negate on the name alone. A plain word that is also a name counts as a name only beside "app", "login", "pricing" or "vs", or where a product of that name fits the query. The conversion guard works by name: if any term with that company's name converted, on an excluded row too, every term with the name goes to the same ASK. A competitor's pricing, reviews, alternatives and comparisons stay with it.
2. Ruled out: a search for nothing the business sells, a section 2 poor-customer search, or a theme section 7 or 10 rules out.
3. An intent group, the most specific that fits: this is what **on-intent** means. A how-to or question search that names a problem the business solves takes that problem's group, tagged "how-to".
4. A flag: outside existing intents, too generic, or information only (any other how-to, what-is or definition search).

The words on section 7's "Never negate alone" line (none listed: "free", "cheap", "DIY" and "used", default) never set a label alone: follow section 2 or 10, else the other words. The ad group a broad or phrase term matched into says nothing about its intent; only an exact match ad group does.

**Competitors.** Section 7 or 10 rules competitor bidding out: ruled out. Rules it in: ROUTE, as a pair: a negative in each non-brand ad group the term served in, and an exact keyword in the market's competitor ad group; terms with conversions first. Hold the negative until the catching ad group is live; never offer it alone. No competitor group in that market, or a rival section 7 does not name: still draft the pair, marked as such, and ASK once. Silent: ASK once for all competitors. A rival name with clicks never sits on WATCH. Rival terms with no clicks get no row; offer one phrase negative on the rival's name.

**Match types and structure** (default; section 5 wins). Exact and broad run together in one campaign, split by intent, with little phrase. Split by match type only for budget control, and only when each split still gets enough data (section 5's "Enough data for a split"; none set: about 30 conversions a week for each match type, inside target). A new keyword that is no search term takes the ADD rule's match type too. Exact campaign not on file: mark the list "check against the exact campaign before upload".

**New campaigns.** A new campaign's wait, however it is set, covers whole-campaign calls only, and these skills make none. It never holds a keyword cut, a negative or an ad pause.

**Pending drafts.** Before drafting, collect other pack skills' drafts for the same campaigns and slot. In every conflict check, a drafted keyword is live and a drafted pause is done. A negative that would block a drafted keyword: draft neither; ASK. One batch per campaign, in order: pauses, negatives, new keywords.

**Go-live:** the first change slot (section 8) on which the campaign has gone one change cadence unchanged. Check each batch against section 4 hard limits and name the approver. None on file: write "to confirm".

**A pause that broad match or AI Max would cover.** Prune lists the poor search terms behind the keyword. Triage drafts the exact negative in the broad ad group only for a term that is ruled out or losing. Otherwise the spend counts as moved, not saved.

**Winner test.** Put the item with more spend first; k = first spend ÷ second spend; scaled second = second's qualified conversions × k. They tie unless the gap clears 2 × √(first + scaled second × k). Example: 1,000 for 20 against 250 for 1: k = 4, scaled second 4, gap 16, bar 12, so the first wins.

**Return target only.** Cost bar = value per qualified conversion ÷ return target; value from section 4 (value per paying customer × rate from qualified conversion to paying), on the target's basis. With conversion value per row, judge each row's return against the target.

**Campaigns spanning markets.** Segment by user location where the data allows and judge each market on its own bar; a cut or negative on cost needs a fail in every market served. No segment: section 4's "Bar for a campaign that spans markets", else Σ(qualified in market × market bar) ÷ total qualified, marked provisional.

**Unknowns and untrusted counts.** An unknown in the profile or the files switches off only the calls that need it: name those in one line and make the rest. Calls on meaning need no cost figure. A set-up nobody has checked is no fault: say so. An untrusted set-up (two primary actions for one stage, or "every" counting on leads) stops only calls that rest on conversion counts, and only while the fault is live today. A fault that has ended is a section 9 entry. While one is live, these go on: labels; negatives, routes and cuts for ruled-out items with no qualified conversions (with platform conversions: ASK); the ADD rule's groups, group 1 marked "check against internal data before upload"; and a ranking of ad groups and themes on the window's figures, caveat stated, with no cut resting on it alone. **Value signalling** (an event section 5 records as firing extra times for a higher-value group) is no fault: take the extra fires out of any rate, and judge cost on internal data.

**Data rules.** Before any read: check near-identical rows for repeats, how much of the report the join or tracking field fills, and which conversion action the counts measure. Rates are totals over totals, never averages of row rates. Do every sum, count and rate in code or a sheet; read a file too big to open in full by script, and say so. Missing is never zero: hidden terms and rows with no down-funnel match are their own row; every share names its denominator. Every listed row names its campaign and ad group, in the row or its list's heading. In a download, find the header, drop repeated headers and totals rows, and report skipped rows. A derived figure is labelled derived, with how; where two sources differ, show both and say which you used.

## Workflow

### Phase 1: Route, scope and checks

**Two routes.** The full read is the main route. The quick read is for thin data (shared definition), or a buyer who objects to the full read's length or rigour. The buyer picks: asked now, else section 8's "Default route"; not set: full read. Buyer away with thin data: quick read, whatever the default. Say which ran and offer the other.

- **Quick read.** From the search terms report alone: the shared ADD rule over clicked terms, and impressions-only terms as ideas. Phases 2, 4 and 6 apply. Page one is headed "Quick read".
- **Full read.** Every phase below.

One market at a time, each list built from that market's own data.

- **Source and goal.** Use the source section 6 names for search. Seeds count only campaigns built for the qualified conversion (section 5), each against its own market's bar.
- **After the click.** Read any quality column by theme (shared rule) and name the weak themes before gathering.
- **Section 9.** A seed resting on a metric it distorts is judged on the stage before.

*Done when:* route, market, evidence window, today, the bar with its source, and any call an unknown switches off are stated.

### Phase 2: Build the covered set

Normalise live keywords, negatives and drafted keywords to close variants, from the exports or the shared stand-in. Keep paused and removed keywords apart.

*Done when:* the covered, paused and negative sets are counted in distinct phrases, not rows.

### Phase 3: Gather candidates

**Seen** means in the search terms report. A term with impressions and no clicks is weak evidence. Quick read: draft none; give the count and the top ten by impressions as "ideas, not drafted". Full read: draft one only when it is a close relative of a group 1 add (it shares its theme), or the buyer asks.

Work each source that exists; tag each phrase's source and angle.

1. **Clicked search terms.** Every on-intent clicked term that is not a keyword, by the shared ADD rule and its three groups.
2. **Impressions-only terms,** as above.
3. **Seeds.** Proven keywords or terms, themes ranked by qualified conversions (a theme that does not clear the winner test against the next is tied; volume breaks the tie). Expand each seed, and any recurring word in on-intent terms that no live exact keyword carries, into unseen siblings, tagged "invented (from seed)".
4. **Customer research.** Filter to the section 2 good customer. Pull phrases people would type into a search box, tagged quoted or inferred. Describe volume in words ("most", "a handful"), never made-up percentages.
5. **BUSINESS.md.** Section 2's exact words and section 7's search phrases. Illustrative ones count as invented.
6. **Organic data.** Non-branded only, the branded flag confirmed first. Drop ruled-out themes; cluster by intent group. It keeps its own 90 days (default), with position weighted by impressions.
7. **A competitor's site,** if the buyer asks: ideas only, tagged invented.

Widen through the angles that fit section 1: the symptom; the workaround used now; the alternative being weighed; the trigger event; who it is for; what it is bought or used with. For ecommerce add attribute, size, occasion and gift; for services, place and urgency.

An unseen phrase that opens a keyword domain the account does not cover is the one case for broad beside exact (shared ADD rule).

*Done when:* each source is used or marked missing, with distinct candidate counts per source.

### Phase 4: Label and clear against the covered set

Label each unique phrase once, in the shared order. Candidates that are close variants of each other fold into the one with the most clicks.

*Done when:* every candidate has one label and one lane, and lane counts sum to the candidate total.

### Phase 5: Volume and mix (full read)

Attach volume from the planner or research export with its pull date; never mix two tools in one column. Mix long and short tail: head terms alone are contested, long tail alone may never serve.

Organic priority (defaults, on the account's own non-branded queries): top quarter by impressions at weighted position over 10 is a paid gap, first; position 3 or better with click-through above that position's median is lower priority, "incrementality unknown".

*Done when:* each DRAFT phrase has volume and source, or "unknown" with the reason.

### Phase 6: Place and batch

- **Ad group:** the one the shared ADD rule picks, for every draft. Drafts that fit no live ad group: propose a new one, named in the searcher's own word for the job, and ASK.
- **Budget:** in a campaign losing 10% or more of impression share to budget (default), the draft stays, ranked last, and goes live once the buyer settles the budget.
- **Batch** by campaign, in the shared order, with the shared go-live and readable date.

*Done when:* every DRAFT has a campaign, ad group, page, match type, go-live and readable date, or "to confirm".

### Phase 7: Self-checks

1. Rogue entries: the brand as a competitor, a phrase in two lanes, a draft matching a negative or pending draft or in a weak theme, an impressions-only draft with no group 1 relative.
2. Read by hand (defaults) the top 20 DRAFT phrases, 20 under a flag label, and five inside each label; fix and re-run.
3. Size check. If most candidates sit in ASK, say so as a finding, after the call.

*Done when:* all pass, or the failure is stated in the answer.

## Decision rules

Lanes, first that fits wins:

| # | Situation | Lane |
|---|---|---|
| 1 | A section 10 rule names the phrase or theme | As the rule says |
| 2 | Enabled keyword or close variant in this market | DROP (count only): prune owns it |
| 3 | Paused or removed keyword | ASK, "a past cut" |
| 4 | Has clicks, and is not on-intent or is losing | Hand to `search-term-triage` |
| 5 | Matches a negative, existing (status Excluded counts) or drafted for the same slot | ASK: a negative was a decision |
| 6 | On-intent, in a theme weak after the click | ASK, "weak after the click" |
| 7 | Has clicks, on-intent, not a keyword | Group 1: DRAFT, "Add from search terms", first on the list. Group 2: not drafted, listed by theme; a theme that meets the shared test is a LANDING PAGE TEST CANDIDATE. Group 3: SEEN ONCE, appendix only |
| 8 | Impressions only, on-intent | IDEA, not drafted; full read: DRAFT a close relative of a group 1 add |
| 9 | Ruled out, or information only | PARK |
| 10 | Competitor or "named tool, not checked", with no clicks or unseen | No draft: one ASK for the list (shared rules) |
| 11 | Outside existing intents, or no fitting page | ASK; flag the page |
| 12 | Too generic | PARK; ASK if section 5 has a generic ad group |
| 13 | In no data file (anything invented or inferred), no volume source | CHECK VOLUME |
| 14 | Volume source shows it under section 8's "Volume floor for a new keyword" | PARK, "low volume". No floor set: keep it, ranked last; ASK once for a floor |
| 15 | Volume source shows no data | CHECK VOLUME, "no data in [tool]"; a quoted customer phrase may be DRAFT, "volume unknown" |
| 16 | On-intent, or own brand misspelt (brand campaign only) | DRAFT |

**Neighbouring themes** (lane 11): while the market's existing intent groups run over target, the ASK recommends waiting (default): a journey that does not yet convert the core search will not convert a harder neighbour.

Rank DRAFT: "Add from search terms" in the shared order; then close relatives; then unseen phrases, those with a volume source first. "How-to" phrases come last in each.

## Output format

**Page one is a hard rule, in both routes: 700 words at most.** Everything else goes to appendix files; if you cannot write files, offer them and print one only when asked. The cap wins: cut rows first (top six, default).

```
ANSWER (150 words or fewer)
[Main finding first, even when it is no keyword. Yes or no
first, if asked.]
Add from search terms: [n in group 1; n seen once, in the file]
Landing page test candidates: [n themes from group 2; top two]
Other drafts: [n close relatives; n unseen, volume or "unknown"]
Ideas, not drafted: [n impressions only]
Ask: [n; the top question] | Check volume: [n] | To triage: [n]
Sources missing: [list and what each blocked]. Bar: [figure and
  source; or "off", and the unknown that switched it off]
Next: [approver, go-live, checks before upload, other route]

THE CALLS, NAMED (550 words or fewer)
Add from search terms: up to eight rows (default). Other drafts:
  up to five. Ask: up to five, one yes or no line each. Then
  "n more in the file". Match type, campaign and ad group go in a
  list's heading where its rows share them. Each row: keyword,
  clicks, cost, conversions (or volume and its source).
Ideas, not drafted: the top ten by impressions, in one line.

APPENDIX (files)
Drafts, upload-ready: keyword, match type, campaign, ad group,
  intent group, page, group, source, angle, volume and pull date,
  go-live, readable date
Seen once | Ideas | Check volume | Ask | Parked (with reason) |
  Handed to triage
Read notes: rules applied; facts, hypotheses, missing data;
  evidence for each call; undo (remove the listed keywords)
```

## Never

- Draft a paused keyword or any negative.
- Park or cut a candidate at a number that is neither the buyer's nor a labelled default.
- Present an idea as observed demand: a DRAFT phrase appears in a data file (the search terms report, organic data, a volume export or quoted research).

## Hand-offs

- **search-term-triage:** clicked terms that are not on-intent, and any negative idea.
- **keyword-prune:** paused keyword questions; new keywords after their readable date; a live keyword that is losing, named once.
- **learn-the-business:** no intent map or customer words.
- **learn-from-corrections:** ASK answers, competitor decisions, new intent groups, a floor to save.

No skill covers these yet. Say so, check by hand, and put what you find in the reply: **tracking** (primary flags and counting on each conversion action); **page fit** (intent groups with no page that leads with their ask); **budgets** (impression share lost to budget; each campaign's cost against target).
