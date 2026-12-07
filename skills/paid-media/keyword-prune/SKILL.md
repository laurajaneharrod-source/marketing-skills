---
name: keyword-prune
description: Decides keep, cut, hold or fix for keywords already live in Google Ads search campaigns (or Microsoft Advertising), on down-funnel quality, and offers two cut lines with the size and cost of each. Use when the buyer says "prune keywords", "which keywords should I pause", "review my keywords", "did the last cut cost us volume" or "should we drop this market"; to review search terms or find negatives, use search-term-triage; to find new keywords, use keyword-expansion.
---

# Keyword prune

Written by Laura Harrod, from judgement and mental models built over a 10-year career in paid media.

This skill puts every enabled keyword in a search campaign, and every theme of them, in one lane: keep, cut, hold or fix. It drafts a pause list for the buyer to upload. It never drafts negatives, adds keywords, moves budgets or changes the account.

## Hard rules

1. **Judge on what happens after the click, over a long window.**
2. **Never cut on cost on a metric section 9 bends, alone.**
3. **Before any cut, ask whether the keyword or its ad and page is at fault.**
4. **Offer two cut lines,** tighter and looser, sized on recent data, unless Phase 0 or 1 leaves one.
5. **Enough data before a cut.**
6. **One prune per change cadence per campaign.** Cuts on meaning (lane 2) may land at any change slot.
7. **Pause, never delete,** and judge a keyword only on events tracked at the time (section 5).

When rules clash: a section 10 rule, then a section 9 entry, the settle rule, the lane list, defaults.

## Before you start

Read `BUSINESS.md` (sections 1 to 10). Missing: stop, point to `learn-the-business`, and offer a quick-start: the qualified conversion, its target per market, allowable cost, live tests. A profile marked "draft, unconfirmed" is read as it stands, said in one line; lines marked "provisional, to confirm" are used, and never override a confirmed line.

A shared rule's "bar" is the tighter bar (Phase 1) unless a line is named.

Data stocktake. List what you read and what each gap does:

- **Keyword report, evidence window:** campaign, ad group, keyword, match type, status, final URL, clicks, cost, conversions. Missing: stop. A missing column switches off only the calls that need it (no final URL: no FIX).
- **Same report, recent window** (default last 30 days). Missing: size on the evidence window and say so.
- **Down-funnel join** by keyword. Missing: a quality share column (shared rule). Neither: platform conversions, provisional.
- **Change history, live tests, impression share lost to budget, broad match or AI Max.** Missing: state the assumption; size every cut as "may move to broad".
- **Strays** (enabled in a paused ad group or campaign): one count, no call.

"Today" is the date the buyer gives, else the last complete day in the data. Buyer away: treat profile values as confirmed and state each assumption in one line.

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

### Phase 0: Timing and route

1. **Is now the time?** Per campaign, read section 9's "Spend-up or 'spend first' period" line, section 4 and the change log for a live spend-up, or a bid target set above the section 4 target on purpose (unclear: ASK; buyer away: assume so). Found: say so first. The live bid target is then that campaign's one bar, and a keyword over it is CUT (next round). Lanes 2 and 5 still run.
2. **Target or allowable cost raised since a prune:** run the past cut check first.
3. **Route.** The full read (Phases 1 to 5) is the main route. The quick read is for thin data (shared definition), or a buyer who objects to the full read's length or rigour. The buyer picks: asked now, else section 8's "Default route"; not set: full read. Buyer away with thin data: quick read, whatever the default. Say which ran and offer the other.

**Quick read.** Step 1 applies. Past readable spend, compare each keyword and theme with the rest of its ad group on cost per qualified conversion and quality share. **Pause** ruled-out keywords with no qualified conversions, and the worst in an ad group if it is over the tighter bar and loses the winner test. **Ask** lane 5's question. **Keep** the rest. Then run Phase 5.

### Phase 1: Set the bars

One market at a time, brand and non-brand apart. Only lane 2 cuts a brand keyword; any other cut on brand is HOLD (brand), incrementality unknown (default). Use section 10 pass-test numbers if set; else:

- **Tighter bar:** the buyer's efficiency target (section 4 target cost per qualified conversion). A figure given only as a maximum is the looser bar. No target: ASK; buyer away: the shared bar rule's figure, cuts on it provisional.
- **Looser bar:** allowable cost per paying customer × the market's mature rate from qualified conversion to paying customer. Either missing: the profile's maximum; else 1.25 × the tighter bar (default).
- **Paying bar,** per line: the line's bar ÷ that mature rate. Rate unknown: tiers 1 and 2 are unknown.

### Phase 2: Run the pass test

Over the evidence window, an enabled keyword or a theme passes a line if it meets any tier (counts default):

```
Tier 1: 5 or more paying customers, cost each at or under the paying bar
Tier 2: 1 to 4 paying customers, same cost test
Tier 3: 10 or more qualified conversions, cost each at or under the line's bar
Tier 4: 3 to 9 qualified conversions, cost each at or under 0.7 × the line's bar
```

With 5 or more paying customers, tier 1 alone decides. The 0.7 factor decides only KEEP against HOLD.

**Themes.** Group every enabled keyword into a theme and sum each theme's spend, qualified conversions and quality share. Run the pass test on the theme as one item. A theme's call comes before its keywords'.

**Zero-conversion spend.** Sum the spend of enabled keywords with no qualified conversions in the evidence window, for the answer.

**Quality share** (shared rule). With no join, the pass test runs on the derived cost per qualified conversion; a pass on platform cost alone is never a KEEP. Neither join nor share: say first that every KEEP rests on platform counts.

### Phase 3: Sort into lanes

Label each keyword in the shared order. Then, per line, the first that fits wins:

```
1. Buyer's rule. A section 10 rule names it or its theme: follow it.
2. Meaning. Ruled out, or information only. No qualified
   conversions in any source covering this campaign and window:
   CUT on both lines; an older or wider pull is a side note,
   never a shield. Any: HOLD (maybe), one question with its spend
   and quality share; released by the answer. The same HOLD for a
   competitor or "named tool, not checked" outside a competitor
   ad group (one ASK: route to a competitor campaign, or pause?)
   and for too generic or outside existing intents (ASK: cut on
   meaning?, with spend and conversions).
3. Settling. Campaign pruned inside section 8's "Change cadence"
   (none: two weeks, default): HOLD (settling), with the judge-by
   date. Only a prune holds keyword calls.
4. New. Added by triage or expansion (no log: under 30 days old),
   readable date not reached: HOLD (new).
5. Poor after the click (below).
6. Bent. A section 9 entry bends the line's event (below).
7. Passes the line on cost per qualified conversion: KEEP. On
   derived counts: KEEP (provisional).
8. Under the bar. Fails only on tier counts: HOLD (thin), dated
   when it reaches 10 at its last-30-day rate.
9. Paying, by estimate. No paying data by keyword, and cost per
   qualified conversion ÷ its campaign's mature paying rate is at
   or under the paying bar: HOLD (pays), for 90 days.
10. Too thin. Readable date not reached: HOLD (thin), to that
   date.
11. Within noise. n + 2 × √n ≥ spend ÷ bar (n is qualified
   conversions; with 5 or more paying customers, those against
   the paying bar): KEEP (dear) with 5 or more paying customers,
   else HOLD (thin), re-judged next round.
12. Fails the tighter line only: CUT tighter, KEEP looser.
13. Fails both. Wrong ad or page: FIX. Best of a bad bunch: HOLD
   (left this round). Otherwise: CUT on both lines.
```

- **Lane 5.** A theme of three or more keywords, read across ad groups, or one keyword past its readable spend, with quality share under half the rest of the campaign's (default) and cost per qualified conversion at least half as much again as the rest's (default). Where that cost rests on bent or derived counts, or on a share column nobody has defined, the share decides alone, marked "on share alone". One question, "pause or bid down?", with spend, both shares and both costs. Buyer away: CUT (next round) for the single keyword, or the worst keyword in the theme.
- **Inside-campaign read:** the keyword against the rest of its ad group (a lone keyword: the rest of the campaign), same days, on cost per qualified conversion, by the winner test. A cut on cost across a bid, target or budget change must also lose this read.
- **Lane 6.** Use the entry's review or end date. None: ASK for it; buyer away: set it yourself (Never, below). Run the inside-campaign read. Loses it, is past its readable spend and is over the bar: CUT (next round), released on that date. Passes the line on the bent counts: KEEP (provisional). The rest: HOLD (maybe) to that date. If the entry bends keywords unevenly, say so and read on quality share.
- **HOLD (thin), date over 90 days out** (default): "low volume"; no date, one ASK.
- **CUT (next round):** a nomination: no pause drafted, what releases it named.
- **KEEP (dear):** no pause; list it with its excess cost (spend − the tighter bar × qualified conversions).
- **Wrong ad or page:** an on-intent keyword whose final URL is not the section 7 page for its intent group. Draft no pause; name the page owner or "owner to confirm".
- **Best of a bad bunch:** every keyword in the group fails, so the page or offer is the likelier fault. Leave the cheapest.
- **Whole market:** nothing passes the looser line on spend of 10 × the tighter bar (default). That is a budget call: draft nothing; report spend, qualified conversions and both lines for the budget approver.

*Done when:* every keyword has one lane per line, every theme a call, and lane spend sums to the enabled rows.

### Phase 4: Size both lines

On the recent window, per campaign and line: keywords cut, with their spend and qualified conversions as shares of the campaign's enabled total; and the kept set's cost per qualified conversion against the line's bar. Recommend one line per campaign (defaults; first that fits):

```
Broad or AI Max would absorb the cut, no paired negative: looser
Limited by budget (10%+ impression share lost to budget): looser
Not limited, cost over the tighter bar: tighter
Not limited, at or under it: looser (a cut only removes volume)
Budget status unknown: looser (the smaller step)
```

### Phase 5: Self-checks and the draft

1. Read the top 20 cuts by excess cost by hand (default); recheck any with paying customers.
2. Tripwire (default): the line removes over 15% of a campaign's recent qualified conversions or 30% of its spend: check the totals; if they hold, split over two rounds, worst cost first.
3. Twin rows (one keyword and match type enabled in several ad groups): list each with its spend, and ASK before pausing.
4. Go-live as in the shared rules. Settle date: one change cadence after.

### Past cut check, or a paused keyword question

Compare the 28 mature days (default) before and after the prune: the cut set before, the kept set before and after, and other causes (change log, section 9, tracking, calendar). The cut cost volume only if its keywords converted at or under the line used, and the kept set's qualified conversions rose by less than half (default) of what the cut set delivered. Then draft re-enabling them as one change. Otherwise name the likelier cause, or say unknown.

**Target or allowable cost raised since a prune.** Re-run Phases 2 and 3 on the new bars for each keyword cut on cost, and draft re-enabling those that now land in any lane but CUT.

## Output format

**Page one is a hard rule, in both routes: 700 words at most.** Everything else goes to appendix files; if none can be written, offer them, never paste. Name a keyword on page one only for a call other than KEEP or a dated HOLD, or inside a question. The cap wins: cut rows first (top six, default).

```
ANSWER (150 words or fewer)
[Call in one line; yes or no first if asked. Flags: quick read;
  spend-up; whole campaign over the buyer's ceiling, whatever its
  own average shows; KEEPs on platform counts; calls an unknown
  switched off]
Tighter line: cut [n]; removes [spend], [clicks], [qualified
  conversions] recent; kept set at [cost] against [bar]
Looser line: the same. Recommended: [line], because [reason]
  (both lines the same: "One line: ..." once)
Zero-conversion spend: [spend, share of enabled spend, n keywords]
Kept: [n; n provisional]. Held: [n]. Fix: [n]. Next round: [n].
  Dear: [n, excess cost; only with paying data]
Next: [approver, go-live, settle date]

THE CALLS, NAMED (550 words or fewer; a quick read uses pause,
ask and keep in place of the two lines)
Theme calls first: theme, call, spend, both shares, both costs
Cuts, next-round nominations and fixes: up to ten rows in all
  (default), worst excess cost first, then "n more in the file".
  Each row: keyword, match type, ad group, spend, qualified
  conversions, cost, reason
Holds: one count per kind, with its date or release
Questions: five at most, one line each

APPENDIX (files)
One row per keyword: campaign, ad group, theme, keyword, match
  type, call per line, lane, tier, spend, qualified conversions,
  quality share, excess, hold date
Pause list, upload-ready. Fix list: keyword, page, what looks wrong
Read notes: windows, bars and sources; rules applied; sizing;
  undo; strays; poor terms for triage; facts, missing data
```

## Never

- Cut on platform conversions alone without the word provisional, or on one week.
- Hold a keyword with no date and nothing named that releases it. No rule gives one: one change cadence from today, said as set by you.
- Invent an owner, or a date no rule here sets: write "to confirm".

## Hand-offs

- **search-term-triage:** poor terms behind a kept or cut keyword.
- **learn-from-corrections:** pass-test numbers, chosen line, answers and overrules.

No skill covers these yet. Say so, check by hand, and report what you find: **tracking** (primary flags and counting on each conversion action); **page fit**, for every FIX; **customer quality**, where a group passes on qualified conversions and fails on paying customers; **budgets** after the prune settles.
