---
name: search-term-triage
description: Reviews a Google Ads search terms report (or Microsoft Advertising) against the business's intent map and returns negatives, routing fixes, keywords to add and short questions for the buyer, as a quick read or a full read. Use when the buyer says "check my search terms", "search query report", "find negatives", "negative keywords", "junk leads from search", "search term sweep" or "full-history review"; to cut or keep keywords already live, use keyword-prune; for wider keyword ideas, use keyword-expansion.
---

# Search term triage

Written by Laura Harrod, from judgement and mental models built over a 10-year career in paid media.

This skill reads a search terms report against `BUSINESS.md` and puts every clicked term in one lane: negate, route, add, ask, keep, watch or maybe. It drafts short lists for the buyer to upload. It never changes the account.

## Hard rules

1. **No search terms report, no negatives.** No other missing file stops the draft.
2. **Say how much the report shows.** Platforms hide terms: compare disclosed clicks and cost with campaign totals (missing: share unknown).
3. **Judge by meaning, against the profile.** Word patterns misfire on brand names and generic words.
4. **Clicks earn a row.** A term nobody clicked gets no negative, route or add of its own.
5. **A negative must never block a live or drafted keyword** or clash with an existing negative.
6. **Negatives route as well as block, by ad group,** but only where someone has written down what each ad group is for.
7. **Draft only, and keep page one short.** The buyer uploads.

When rules clash: a section 10 rule, then a section 9 entry, the lane tree, defaults.

## Before you start

Read `BUSINESS.md` (sections 1 to 10). Missing: stop, point to `learn-the-business`, and offer a quick-start: intent groups and their pages, the good and poor customer marker, target cost per qualified conversion, markets, and any live test. A profile marked "draft, unconfirmed" is read as it stands, said in one line; lines marked "provisional, to confirm" are used, and never override a confirmed line.

**No intent map?** Propose one group per ad group or theme, marked assumed; offer to save it through `learn-the-business`.

Data stocktake. Open every file in full or by script, never a preview. List what you read and what each gap does:

- **Search terms report:** search term, ad group, match type, status (Added or Excluded), clicks, cost, conversions. Missing, or a keyword report in its place: stop; name each ask the files cannot support.
- **Live keywords and negatives,** every status and level, with shared lists (section 7's "Existing negatives" line says where they live). Missing or partial: the shared stand-in.
- **Ads per ad group.** Missing: each ad group's purpose is read from its name and keywords, marked assumed.
- **Down-funnel data** and any quality column. Missing: platform conversions; say so once.
- **Change history and other skills' drafts.** Missing: go-live "to confirm".
- **Performance Max** set-up (brand exclusions, account-level negatives). Missing: PMax terms go to ASK.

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

### Phase 1: Set the route and the windows

**Two routes.** The full read is the main route. The quick read is for thin data (shared definition), or a buyer who objects to the full read's length or rigour. The buyer picks: asked now, else section 8's "Default route"; not set: full read. Buyer away with thin data: quick read, whatever the default. Say which ran and offer the other.

- **Quick read.** Phases 2 and 3 on meaning, the roll-up, one-word and level rules of Phase 4, and a hand-read of the 20 dearest rows (default). No readable dates, batching or maybe list; watched terms get one count line. It returns page one, the two upload files and a short read-notes file, headed "Quick read".
- **Full read.** Every phase below. A full-history review is a full read over 12 months, campaigns of every status, judging a term only on events tracked at the time.

One market at a time. The **triage window** sets which terms are listed and sized: the buyer's; none: the report's own dates; pulling it yourself: one review period (section 8's "Review cadence"; none set: seven complete days, default). The shared **evidence window** decides every lane.

Check: windows end on the last complete day; each conversion column is the stage section 3 says; costs and the bar share a currency. Judge each campaign on its section 5 goal.

*Done when:* route, windows, market, today, the bar with its source, and any call an unknown switches off are stated.

### Phase 2: Label the clicked terms

Total each query across campaigns, keeping clicks and cost per ad group. Count two groups and give them no rows: rows with status Excluded (the term's other ad groups still get a lane), and terms with no clicks in the evidence window. Label every clicked term in the shared order. A word pattern may sort the long tail only once you have read what it swallows. Note what each ad group is for, and whether that is stated (section 7 or the buyer) or assumed. Read any quality column by theme (shared rule).

*Done when:* every clicked term has one label and every ad group a purpose.

### Phase 3: Sort into lanes

Use each term's evidence-window conversions and cost. The first test that fits wins.

```
0. No row. Status Excluded: one count line (rows, clicks, cost,
   conversions). No clicks: one count line (terms). A zero-click
   term gets a negative only when it matches a ruled-out theme
   the buyer named (section 7 or 10, or now), and then one phrase
   negative for the theme, never a row per term.
1. Buyer's rule. A section 10 rule names the term or theme: do as
   it says. If it only keeps a theme in scope, never NEGATE; walk
   on. Data cuts against the rule: keep it and ASK.
2. Named tool, not checked: one ASK for the whole list.
3. Ruled out. An enabled keyword or close variant: KEEP; hand to
   keyword-prune, which asks. Else:
     section 7 or 10 names the theme: NEGATE
     any conversion, qualified or platform, on the term or on any
       term with the same company's name: ASK, never NEGATE
     label unsure, first seen in the last review period: MAYBE
     none: NEGATE
4. Information only, not an enabled keyword: ASK, once per theme.
   Never NEGATE a how-to theme the account bids on.
5. On-intent, has clicks, not a keyword of any status, not
   losing: ADD (shared rule, three groups). Its theme weak after
   the click: ASK.
6. Wrong ad group, and no enabled keyword there: ROUTE, within
   the limits below.
7. Enabled keyword or close variant: KEEP. Paused or removed
   keyword: ASK, "a past cut".
8. Unclear scope: ASK, once per theme; flag any missing page.
     competitor, profile silent
     outside existing intents
     too generic, any conversion: add as exact, or leave to broad?
     poor after the click: 2 or more platform conversions, at
       under half its intent group's qualified rate (default)
     losing (shared); first seen in the last review period: MAYBE
9. Everything else: WATCH.
```

**First seen in the last review period:** no clicks in the evidence window before then. A file with no dates cannot show this: skip the MAYBE tests and say so. **Section 9:** a call resting on a metric section 9 distorts is judged on the stage before; none: MAYBE. An add stays; a ruled-out term is never held.

- **ROUTE.** A negative in each ad group that should not serve the term, so the ad group built for it does; never where the term is a live keyword. Route between sibling ad groups only when section 7 or the buyer says what each ad group is for. Not written down: route own brand, rivals, and terms with 2 or more clicks (default) in an ad group whose name is for another task. List the rest once as "ad groups overlap: write the intent map first". Own brand gets its negative in every non-brand campaign in the market. No broad match on a rival's bare name unless the buyer asks. Name the live keyword that will catch the term; none: pair with a group 1 ADD in the ad group the shared ADD rule picks; no group 1 ADD, or unsure: mark "catch unverified", and draft no negative on an on-intent term so marked.
- **KEEP.** No draft, unless prune pauses the keyword in the same batch (shared pause rule).
- **ADD.** If broad catches the term now, pair an exact negative there only if the new ad group can take the clicks. A theme with live keywords, many non-keyword terms and no conversions outside the keywords: one ASK, "negate the non-keyword tail?", with terms, clicks and cost.
- **ASK, losing.** Check the ad and page fit first. NEGATE (exact, in that ad group) only if prune pauses its matched keyword in the same batch, or it is still losing one cadence after an unanswered ASK (default).
- **WATCH.** Dearest first, with the shared readable date where one exists. **MAYBE.** Revisit next review.

*Done when:* every clicked term has one lane; lane clicks and cost, with the two count lines, sum to the report.

### Phase 4: Negative hygiene and batching

- **Roll up first.** Sum clicks, cost and conversions by word and two-word phrase across ruled-out terms. Where one carries many junk terms, propose a phrase negative, showing every live keyword and converting term it would also block. The buyer picks: the phrase, or the exact list.
- **Match type.** Exact when one query is wrong and its near relatives are wanted. Phrase when a word sequence is wrong in every query containing it; add its plural or singular.
- **One-word negatives.** As exact: fine for a company or tool the business does not sell, or a bare word with clicks and no conversions. As phrase or broad: only for a theme section 7 or 10 rules out, a ruled-out company's name, a rival's name (shared rule) or own-brand routing; show what else it would block first.
- **Level.** Wrong for one ad group only: ad-group level. Ruled out for the whole business: campaign level, or the shared list when wrong in every campaign.
- **Performance Max** terms are reached only through brand exclusions and account-level negatives; use one, or ASK where it would also block search.
- **Conflict check.** Test every negative against every live or drafted keyword at or below its level, or the stand-in. Narrow or drop one that would block a keyword or repeats an existing negative.
- **Group by theme** for approval; **batch by campaign** in the shared order, with the shared go-live. A shared-list change counts as a change for every campaign it touches.

*Done when:* the conflict check returns none, and each draft has a level, ad group, match type, theme and go-live date.

### Phase 5: Self-checks

1. Read by hand (defaults) the top 20 clicked terms by spend, 20 under a flag label, and five inside each label. Fix wrong labels and re-run. Say what you did not read. Anything the buyer names must exist in the data before you filter on it.
2. Rogue rows: the brand in the negatives, a competitor added outside its own group, a term in two lists, a negative for a term with no clicks.
3. Size check. A large share of cost in NEGATE, or most terms in ASK, is a finding: lead the answer with it.
4. Hidden terms. Where the report hides a large share of cost, say so first and name what the buyer can check: broad keywords, AI Max settings, brand lists.

*Done when:* all pass, or the failure is stated in the answer.

## Output format

**Page one is a hard rule, in both routes: 700 words at most.** Everything else goes to appendix files; if you cannot write files, offer them and print one only when asked. The cap wins: cut rows first (top six, default).

```
ANSWER (150 words or fewer)
[Main finding first, even when it is no negative or add. Yes or
no first, if asked.]
Negate: [n rows, cost in triage window, top two themes]
Move: [n rows, cost, from which ad groups to which]
Add: [n in group 1; n seen once, in the file]
Landing page test candidates: [n themes from group 2; the top two]
Ask: [n questions; the dearest in a line]
No row: [excluded: n rows, clicks, cost, conversions; no clicks:
  n terms]
Report shows [x]% of clicks and [y]% of cost. Bar: [figure and
  source; or "off", and the unknown that switched it off]
Calls switched off: [which, and why; or none]
Next: [approver, go-live date, checks before upload, other route]

THE CALLS, NAMED (550 words or fewer)
Negate | Move | Add: up to six rows each (default), dearest
  first, then "n more in the file". Campaign, ad group and match
  type go in a list's heading where its rows share them. Each row:
  term or theme, clicks, cost, conversions. A Move row names the
  ad group the term moves to. Ask: five at most, one yes or no
  line each.

APPENDIX (files)
Negatives: term, match type, level, campaign, ad groups served in
  with clicks and cost in each, theme, conversions, go-live
Additions: keyword, match type, campaign, ad group, page, group
  (1), paired negative. Group 2 by theme: landing page test
  candidates, not drafted. Seen once: its own list, not drafted
Every clicked term with label and lane. Full read: Maybe and Watch
Read notes: windows; rules applied; lane totals, with hidden terms
  and the two count lines; facts, hypotheses, missing data;
  evidence for each call; undo
```

## Never

- Negate an on-intent term for low volume.
- Put the business's own brand, or a misspelling of it, in a negative outside the routing rule.
- Ask what section 10 already answers.
- Invent an owner or a date: write "to confirm".

## Hand-offs

- **learn-from-corrections:** every ASK answer and correction; a floor or ruled-out theme to save.
- **learn-the-business:** an intent map to save.
- **keyword-prune:** a live keyword matching poor terms or ruled out; a paused keyword question.
- **keyword-expansion:** keyword ideas beyond the report.

No skill covers these yet. Say so, check by hand, and put what you find in the reply: **tracking** (the primary flags and counting on each conversion action); **customer quality** (the rate to paying by campaign, on mature cohorts); **page fit** (does the page lead with what the search asks for?).
