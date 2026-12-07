---
name: search-ad-refresh
description: Reads responsive search ads by ad and by line, says which ads to keep, pause or replace, finds tired lines and ads that promise something other than what the searcher asked for or the page delivers, then writes the next headlines and descriptions from the account's strong lines, checked and ready to upload. Use when the buyer says "refresh my search ads", "rewrite these RSAs", "new headlines", "which headlines are working", "are my search ads tired", "which ads to pause" or "the ads don't say what the page says". It owns every search ad call. For social, video, Demand Gen or display creative use upper-funnel-weekly; for negatives use search-term-triage. It does not fix or test pages.
---

# Search ad refresh

Written by Laura Harrod, from judgement and mental models built over a 10-year career in paid media.

**Who owns which call.** One owner per call; this table sits word for word in upper-funnel-weekly and search-ad-refresh. A call that differs from the owner's on the same ad and window is wrong.

| Item | Owner | The others |
|---|---|---|
| Search ads and lines: tags, fatigue, new lines | search-ad-refresh | report its tags and verdicts unchanged, or "not read: run search-ad-refresh" (default) |
| Other ads (social, video, Demand Gen, display): tags, fatigue | upper-funnel-weekly, by its shared creative rules | search-ad-refresh never tags them |
| Pause and replace drafts on those ads | upper-funnel-weekly's weekly batch (default) | one change per campaign per change slot |
| Campaign buckets, signals, placements | upper-funnel-weekly | none |
| ChatGPT ads: every call | chatgpt-ads-weekly | never tag, bucket or draft on them |
| The next brief for those ads | the buyer, by hand | upper-funnel-weekly lists brief seeds |

## Hard rules

1. **Start from what runs.** Carry Strong lines unchanged unless one breaks a rule below; keep copy close to the live ads, with a small change for the intent. Strong lines carry knowledge a fresh draft throws away.
2. **Rank only inside one conversion event.** Compare ads only within campaigns bidding to the same conversion action and attribution setting.
3. **An ad's result is not one headline's.** Every asset in a serve shares the credit: read assets on serve share and the combinations report, never on asset cost per click, which mostly shows which auctions a line won.
4. **Define "top performing" with the buyer before ranking.** Click-through, qualified conversions and serve share crown different lines. Buyer away: state the definition used.
5. **Customer words come from customers:** reviews, surveys, interviews, section 2 and the search terms report. Never the internal brief: positioning language is often a phrase no buyer types.
6. **Meet the search, never pose as something the business does not sell.** A search for a neighbouring kind of product or service gets an honest answer, never a borrowed name, by keyword insertion or by hand.
7. **Check every line before printing it:** characters, house style, approved claims, upload format.
8. **Draft only.** The buyer approves and uploads every batch; this skill never changes an account.

## Before you start

Read `BUSINESS.md`. If it is missing, stop, point to `learn-the-business`, and offer a quick-start: how the product name is written, the qualified conversion and its target, intent groups with their pages, customers' own words, any live test. A profile marked "draft, unconfirmed" is read as it stands, said in one line; an unknown switches off only the calls that need it; lines marked "provisional, to confirm" are used, and never override a confirmed line.

Sections used:

- **1** approved claims for ads, house style.
- **2** customers' words, the good customer marker.
- **3, 4** qualified conversion, lag, target and its grain.
- **5** goal, bid event, conversion actions, search shape.
- **6** source, currency, attribution window, date basis. Counts inside the latest window are provisional.
- **7** intent groups, pages, competitors, out-of-scope uses.
- **8** approver, cadence, change slot, change log, read table, default route. **9** holds only what it names.
- **10** a buyer's rule beats every default and row, a Strong tag included; name any watch rule applied.

"Today" is the date the buyer gives, else the last complete day in the data. A partial day never drives a call. Buyer away: treat values stated in the profile as confirmed, state each assumption in one line, and carry on.

**Data stocktake.** Confirm each file is the report the job needs (line work needs ad IDs; search-term lines need a search term column); name every ask the files cannot support. Check the date range inside each file against the window. Drop totals and subtotal rows; report skipped or malformed rows. Map each metric to a field; label a proxy as a proxy. A name the buyer gives must exist in the data before you filter on it. A truncated, paged or size-cut export is partial: say how much loaded and fetch the rest. Rates are totals over totals, never an average of row rates. A missing value is never zero: its spend is its own row, and every share names its denominator. Label platform or vendor advice as the vendor's.

**Reporting figures.** Absolute move beside any relative lift; a guardrail that fell beside the win. A disputed cause is "contested". Immature cohorts: direction only, labelled. Never compare different denominators or windows. Label a derived figure and show how. Two sources differ: show both and say which you used.

**Other advertisers' ads** (auction insights, an ad library): their figures are their claims; absence in a tool is not absence in the market; a lookup matching the wrong advertiser failed (say so, never zero).

List what you read and what each gap does:

- **Asset report** per ad, by week: headline, description and path text, impressions, clicks where given, pinned position, status, policy status. Missing: "line read not run: no asset report"; no serve share, no Strong, Replace or Steady tags. The ad-level read, fault tags (where the ad report shows ad text) and the test verdict go on. Whole-window only: Strong on top third over the window, labelled "one-window read". No asset clicks: Replace on serve share alone, labelled directional.
- **Ad report by week:** impressions, clicks, cost, conversions by exact action. Missing weeks: no fatigue call. Missing conversions: no ranking.
- **Conversion set-up:** each action by exact name, primary or secondary, counting, window, duplicates. Double counted or wrongly set: untrusted; read serve share and click-through only, labelled. Value signalling the profile records (an event set to fire extra times for a higher-value group) is no fault: rank on internal counts, or take the recorded extra fires out before any rate or qualified share.
- **Combinations report.** Missing: untested pairings "unknown".
- **Keywords** with match types, and the **search terms report**, same window. Missing: no intent check, no search-term lines.
- **Landing page** per ad group. Missing: page match "unknown".
- **Qualified conversions by ad,** or a quality share column. Missing: every call provisional. Under the floor on section 6's "Tracking-field coverage" line: quality share by ad "unknown".
- **Reviews, surveys or interview notes.** Missing: Strong lines and search terms only.
- **House style and approved claims:** section 1's "Approved claims for ads" and "House style" lines first; one not set: ask. Still missing: no figures or claims in new lines; live ones "claim unverified", once (Line tags); "house style unchecked", said once.
- **Upload template.** Missing: default columns, marked "check against your template".
- **Change history and auction insights.** Missing: go-live "next change slot, date to confirm"; fatigue reads "competitor entry not ruled out".

## Workflow

### Phase 1: Scope and judged-on event

Take one campaign, or the ad groups named; a test that runs across campaigns is one test, read arm by arm, bid-test arms apart. **Window:** four complete weeks to the last complete day, starting no earlier than the day after the last change to any ad or asset in the ad group; trend: the four weeks before, cut the same way, or "no trend". **Settled:** an ad group changed within section 8's "Change cadence" (default two weeks) is in transition: read it, draft only fault fixes. A change means one to the ad group's own ads or assets. A campaign-level bid, target or budget change hits every ad alike: reads between ads stand, and go-live and read dates do not move; only before-and-after reads fall. A new campaign's three-week wait never holds an ad pause. Name the judged-on event (section 5) and its definition; if it is defined two ways, settle it first. Run the set-up check. Agree or state "top performing" (rule 4): a section 10 rule or section 8's "Buyer's bars" (looks first at) answers it; else ask.

*Done when:* scope, dated windows, judged-on event, set-up result and "top performing" are stated.

### Phase 2: Faults, then lines and angles

1. Tag faults first (Policy-limited, Rule break): they need no sample. Then write the theme tags down before tagging. Use the buyer's categories; else keyword-led against benefit-led, and four angles (proposition, trust and authority, problem, transformation).
2. Group repeated text across ads as one line. Headlines and descriptions apart; brand against brand; inside one intent group. **Serve share** = the line's impressions ÷ its ad's impressions; for a grouped line, its impressions summed across ads ÷ the impressions of the ads that carry it. Several lines serve at once, so shares add to more than 100%.
3. Trends from ads past minimum spend only, fixed at ad level before splitting into line rows; no conclusion from a group of one to four ads. Under five ads in each ad group: read themes across the campaign (default). Ads paused in the window stay in; a live-only read is labelled flattering. The same ad (same asset set) live in several ad groups or campaigns on the same judged-on event: pool it as one ad, labelled pooled: sum each ad group's own expected count (spend share × its total) against the pooled actual, never raw totals. A line's evidence is its ad's: "associated", never "driven"; its spend overlaps other lines and is never summed.
4. One segment dominates (say ads naming one product line): take it out, checking every text field, and read the rest again.
5. Tag each line from the table below. Compare ads with the gap test. Lines whose serve shares sit within 10 points of each other (default) show no contrast: claim no winning theme. List untested pairings of strong lines from the combinations report, or "none".
6. **Starved ads.** Show each live ad's share of its ad group's spend. Starved: under minimum spend, live the whole window on under section 8's "Starved share" of ad group spend (not set: a tenth, default), while another ad there is past minimum spend. It will never earn a read: its verb is replace. Never rate it on a handful of events; a low cost there is luck. Past minimum spend, an ad is read on cost like any other, whatever its share. **Old test ads.** A starved ad from a test that has ended (its label, the change log or the buyer says so; a label dated over 90 days back, default, counts, with one question to confirm) is listed "pause, old test ad, nothing owed", never replace. Where the test ad itself was starved, the test never ran: verdict "not ready", and the fair rerun is a 50/50 split (Phase 6).

*Done when:* every line has one tag, every live ad a spend share, and every theme a read, "too early" or "untagged".

### Phase 3: Tired ads and unmet searches

**Fatigue, search, per ad group.** Cost per thousand is not a search signal: search is bought per click. "Falling": each of the last three complete weeks lower than the week before it (default).

```
Under a base week plus three complete weeks -> "fatigue unknown,
  readable on [date]".
Click-through falling?
  No -> not fatigue.
  Yes -> rule out first, in order:
    change in bid, target, budget, keywords, match type or the ad's
      assets -> name it
    query mix moved: under 7 of the top 10 terms by impressions match
      the earlier window (default) -> mix shift
    impression share or top-of-page rate moved 5 points or more
      (default), or a new name in auction insights -> auction change
    policy limit on a line -> policy, not the angle
    section 9 names it -> distortion
    same weeks last year fell the same way -> season; read against last year
  Nothing fits -> fatigue: the same lines have served too long.
```

Misfit, per ad group. A break when:

- No headline answers the intent group's ask (section 7): a searcher could not tell this is the place.
- A search weighing what the product does gets headlines that lead on feeling.
- A task-style query ("book a repair today") meets no line saying they are in the right place and can start now.
- Keyword insertion or a search term would break rule 6.
- The ad promises what the page does not lead with, or more than it shows. The ad fix is yours; the page fix is the buyer's: name it.

Fix a break: a line tagged Misfit is replaced in place (Line tags); a break with no such line gets an added line (Phase 4). Trust, proof and call-to-action lines are never replaced for it. Quality Score components are diagnostics; never add their "savings".

*Done when:* each ad group has a fatigue call and every break has quoted evidence.

### Phase 4: Write two variants

Replace only lines tagged Policy-limited, Rule break, Misfit or Replace. Write two variants as an A/B, same core, differing in one theme only, so the result teaches one thing. Variant A is the live ad (several: the one with most spend) with its tagged lines replaced (the change-size cap applies); variant B is a new ad in the same ad group (default). Replace verbs: one replacement brief per ad group for those on page one; the rest listed as owed. Fatigue: Replace lines go first; with none, variant B tests a new angle beside the core. Angles not yet tested against each other: the variants are two angles. One has won: both go deeper inside it.

Every new ad or line from the last round lost: find why first (learning restarted, pins, too far from the Strong lines, a misfit) and name it before drafting the next round.

For each new line:

- Anchor each ad to its intent group: one headline or more (default, buyer to confirm) answers the intent group's ask in searchers' own words, from the search terms report.
- Start new headlines with a verb (default). Lead with a result the business can keep, tied to the searcher's problem, not with how it is made, and never with a claim competitors can also make. A transformation beats a negative command; shorter beats explanatory.
- Plain words over corporate words. A clever line the reader has to decode is a bad line. Show the benefit. Give a reason to act now. Use the same words for the same idea across the campaign.
- Wrong-customer flag, or the campaign's lowest qualified share: at least one new headline names the section 2 good customer marker (default) so others pass by. Read qualified share after.
- Give a range of headline options, bold to safe, and pick one. Keep everything outside the brief unchanged.
- Customer phrases only if the sources hold them; count how often. Never quote your own summary.
- Figures and claims only from section 1's "Approved claims for ads"; never lead with a claim the business marks unproven. An outside figure: check what it measures and for whom, use the source's own wording and cite the report (page and section). Competitor searches: neutral comparison only.
- Avoid wording section 10 or past policy flags mark as risky (a "free" line read as spam).
- Pin only what brand, legal or the buyer requires; each pin cuts the combinations the system can try.
- Keyword insertion: default text fits the limit and keeps rule 6. A variation of a live line keeps its promise and adds nothing the offer does not include.

*Done when:* each variant has a full asset set and every line a source tag: carried, search term, customer words or new.

### Phase 5: Check every line

1. **Characters.** Count in code and show each count, never by eye, against the buyer's template or editor limits. Default: headline 30, description 90, path 15; up to 15 headlines and 4 descriptions. Wide characters (Chinese, Japanese, Korean) count as two.
2. **Asset counts.** At least 8 headlines and 3 descriptions per ad (default).
3. **House style** (section 1). Product name form, capitals, banned words, spelling.
4. **Platform rules.** No exclamation mark in headlines; no repeated punctuation, symbols for words, or duplicate lines in one ad.
5. **Upload file.** Parse every cell with a real parser: headers against the template, curly quotes, trailing spaces, merged entries, cut-off endings, duplicates. Report each failure by row with the fix. Offer a corrected copy; never overwrite the buyer's file. After the buyer edits the copy sheet or file, re-read the whole current version before reporting on it or changing it.

6. **Other languages.** Write from that market's own search terms and intents, never word for word from another language. A native reader checks every line before upload; until then the status reads "native read pending" and the line stays out of the upload file.

Limits and platform rules are Google's and Microsoft's at the time of writing (default; confirm).

*Done when:* every line passes, or its failure shows in the status column and it is left out of the upload file.

### Phase 6: Batch and read plan

- **Method.** Two ads under optimised rotation are not a random split. Default: a 50/50 ad variation or campaign experiment; otherwise two ads side by side, labelled "directional".
- **Change size.** Replace no more than a third of an ad's assets per change slot (default); replacing restarts learning. Rule breaks and policy fixes do not count. If more qualify, replace Misfit first, then Replace by lowest serve share; the rest wait.
- **Go-live.** The first change slot (section 8; none: next review day) after the ad group has gone one section 8 cadence unchanged. Name the approver. Another skill's draft on this campaign for the same slot: name it and batch both, in order.
- **Read date.** When the pair holds enough judged-on events for the gap test to call a one-third difference at equal spend (about 200 in total, default; about 100 if one is a third worse), at the current rate. Over 90 days away (default), or the buyer objects: say so; the buyer chooses a directional A/B called by the quick read, or a before-and-after read: the refreshed ad against its own four weeks before. Buyer away: directional A/B, labelled.
- **Before and after.** A before-and-after read on ad copy is fine when nothing else changed in either window: the funnel (page, offer, sign-up flow), the media buying strategy (bids, targets, budgets, keywords, match types) and the campaign set-up. Name what you checked.
- **Relevance fixes** are read on click-through and click share too; impression share follows bids, never copy.
- **Undo.** Restore variant A's asset set from the copy sheet and pause variant B.
- **Close.** Ending a read pauses only the gap test's loser or the quick read's clear or lean pick; the others stay live until the next round goes in.
- **Early steer.** Before the read date, tell the buyer which angle leads on pooled spend and results, labelled early and directional, so the next round can be briefed.

*Done when:* each batch has a method, go-live date, approver, read date and undo.

## Decision rules

**The call,** first fit wins: set-up untrusted -> data cannot be trusted; any Policy-limited or Rule break line, any Misfit line or Phase 3 break -> fix faults; ad group in transition -> hold; a fatigue call, a Replace line or a replace verb -> refresh; else hold.

**Ad verbs and test verdict.** One verb per ad: **keep** (past minimum spend, not the pause), **pause** (the gap test's loser or the quick read's pick, with its strength label; or an old test ad), **replace** (starved, Phase 2) or **too early** (under minimum spend, not starved; give the date it passes). One verdict per test: **winner** (named; gap test only), **no difference** (read date passed, gap test says tie) or **not ready** (what is missing, and by when). A test spanning ad groups with different test ads: sum expected and actual per ad group; "winner" only under an even split, else "directional"; write the split down. They open the answer; fault fixes sit beside them, never in their place.

**Minimum live ads,** both routes. No pause may leave the ad group under section 5's "Minimum live ads per ad group" (or a section 10 rule; not set: ask; buyer away: two, default); at the minimum, the pause waits for a new ad.

**Minimum spend** (spent before an ad is rated). The buyer's figure (section 8's "Minimum spend before an ad is read" line, which fills the read table's ad row, or asked), or the source its "Benchmark source" line names; else 2 times the target cost per judged-on event (default), converted at section 6's "Planning exchange rate"; no target or no rate: 2 times the scope's own cost per event, said so. The target already holds any incrementality factor; inside a holdout or other incrementality test, platform cost flags nothing. Never a rate from recollection. Never the median spend of the ads.

**Two routes; say which you ran.** The full read is the main route: the gap test below; where it can call, its call stands. The quick read is the pack author's faster judgement route, for little data, a read date too far off (Phase 6), or a buyer who objects to the full read's length or rigour. The route is picked per ad group. The buyer picks: asked now, else section 8's "Default route"; not set: full read. Little data: no pair of ads in the ad group holds the events the gap test needs (Phase 6); that ad group gets the quick read, whatever the default. Say the split in one line. On the quick read, still run the gap test on each pick and print it beside the call: it sets the label. Mark each call "quick read". Section 8's "Buyer's bars" weigh a close call only. The quick read, per ad group:

1. Take the live ads past minimum spend; fewer than two: no call. For each: cost per acquisition on the judged-on event, and click-through. No events: cost is at least the ad's whole spend.
2. Cost decides, as it is what happens after the click. Compare the worst ad with the rest (the other ads past minimum spend, total over total). Gap plain: draft one pause with its strength label (Gap test). Near-tie: leave alone, whatever click-through says. Between: show both figures; the buyer's call. "Plain" and "near-tie" are the buyer's figures (section 8's "Ad gap sizes" line; not set: ask). Buyer away (defaults, to confirm): at least half as much again as the rest; within a tenth.
3. Click-through never decides alone. Where the pick's click-through beats the rest's, the pause stands (the ad wins clicks that do not convert): flag "click-through disagrees" and check it for Misfit.

**Gap test** (ads only). An ad's expected judged-on events = its spend share × the ad group's total, the ad included; "the rest" is the ad group less this ad. A call needs actual to differ from expected by more than 2 × √(total × share × (1 − share)). Below it: tie. **Strength labels,** both routes. "Clear": the gap test calls it, and the ad group holds at least 20 judged-on events in the window (default). "Lean": it calls on fewer, or the quick read's pick is short of expected by more than half the bar. Else "thin: buyer's call", listed apart. Where the report holds a quality share per ad (qualified ÷ judged-on events), show it beside every ad call; under three quarters of the rest's (default), flag "wrong customer" (Hand-offs: customer quality); the call stands.

- **Spanning markets:** call per market where the data splits. Else one bar: with judged-on events split by market, Σ(events in market × market target) ÷ total events; with only spend split, 1 ÷ Σ(spend share ÷ market target); with neither, the markets' non-brand spend shares in that formula, tagged (assumed). Never average targets by spend: Say if a market's own target would change the call.

**Line tags.** One each; the first row that fits wins.

| Tag | Rule |
|---|---|
| Policy-limited | Line disapproved or limited: fix the wording, keep the angle |
| Rule break | Breaks rule 6, a claim off section 1's "Approved claims for ads", house style or limit fails. No approved list: "claim unverified", no Rule break: list such lines once with their ads' spend, ask once, change nothing; never tag every ad |
| Misfit | A line written to answer the intent group's ask that does not, in searchers' words; or one that promises what the page does not lead with. In an ad at or under target the change is a test: variant B only, the live ad untouched |
| Too early | Its ad under minimum spend, or the line live for less of the window than its ad |
| Strong | The buyer's definition; default: top third of serve share in its ad in three of the last four weeks (window under four weeks: one-window read), in an ad at or under target on the judged-on event (no target at ad grain: not losing on the gap test) |
| Replace | Lowest serve share in an ad past minimum spend, click-through below the rest (directional) |
| Steady | Anything else: keep |

## Output format

A reply to the buyer uses this. A piece for a section 8 reader takes that reader's format, this working below it.

```
SEARCH AD REFRESH: [campaign, ad groups, window, today, judged-on
event, route per ad group]

PAGE ONE (about 700 words at most; all else goes in the appendix file)

ANSWER (150 words or fewer)
Yes or no first if asked. Test verdict, or "no test in scope". The
call: refresh, fix faults, hold, or data cannot be trusted. Ad verbs
by count; thin picks apart.

ADS TO PAUSE AND REPLACE, named, most spend first
One line each: the ad (ad group, plus a headline that tells it
apart), verb, strength label (clear, lean, starved or old test ad),
spend, spend share, cost per judged-on event against the rest's.
Page one too long: cut rows first, to the top six of each verb
(default), then "n more, spend x, in Appendix C". Thin picks follow.

THEN, a line or two each
1. Lines carried, replaced, added; the theme the A/B tests.
2. Fatigue: yes, no, or ruled out by what. Misfit breaks, quoted.
3. Minimum spend, its source, how many ads pass; "top performing"
   as defined; set-up check; provisional flags.
4. Next: approver, go-live, read date.
5. Rules applied, watch rules and owner defaults named;
   assumptions; missing data.
6. Questions, five at most.

APPENDIX FILE (upload-ready)
A. Copy sheet: campaign, ad group, variant, field, current, new,
   source tag, theme, pin, length, limit, status.
B. Upload file in the buyer's template, or default editor columns.
C. Ad table: verb, strength label, route, spend, spend share, cost
   per acquisition, click-through, gap test figures, quality share.
D. Line tag table with serve share, click-through and sample.
E. Themes, with sample; facts, hypotheses; read plan: method,
   go-live, read date, undo.
```

## Never

- Pause an ad on a near-tie, or count a thin pick as a pause.

## Hand-offs

- **search-term-triage:** the ad group catches terms it should not.
- **learn-from-corrections:** the buyer defines "top performing", sets house style or overrules a tag or a default.

No skill in this release covers the jobs below. Say so, check by hand, and list what you find as proposed notes for section 11:

- **Tracking** cannot be trusted: check primary flags and counting on each conversion action; platform against internal counts by campaign.
- **The page** is the break: open it; does it lead with what the ad promises?
- **Customer quality** (a wrong-customer flag): quality share and rate to paying by ad group, on mature cohorts.
- **Test design:** write the hypothesis, split, read date and bar before launch.
- **A full creative brief:** brief from this read's themes and Strong lines.
