---
name: upper-funnel-weekly
description: Runs the weekly cycle for upper-funnel video and display campaigns (YouTube, Demand Gen, Meta video and prospecting, other paid social and display). Covers budget pacing, cost against each campaign's own bar, creative reads with hook and hold rates, audiences, placements, frequency, new-campaign gates and one batch of draft changes. Use when the buyer says "weekly video review", "Demand Gen optimisation", "YouTube check-in", "are we pacing" or "what should we change on Meta this week". For search ads use search-ad-refresh. It does not write creative briefs, move budgets between campaigns, or design or read holdout and geo tests.
---

# Upper-funnel weekly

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

1. **Judge each campaign on the goal it is built for** (section 5): clicks on cost per click, leads or purchases on cost per lead or purchase. Never a search target: use section 4's upper-funnel bar, looser than search's (none: the no-target rule). A target already holds any incrementality factor.
2. **Use the section 6 source for this channel, with its down-funnel guardrail.** Judged in-platform: say so, naming the attribution setting and columns.
3. **Never let in-platform results fund a cut to search.** That takes a lift test.
4. **Never read a campaign's before and after across a change.**
5. **Audience and placement results come before any brief.**
6. **You cannot see the video.** Give the buyer a data pack and a watch list.
7. **No winner without the gap test,** bar the ranked read's, labelled.
8. **A campaign inside a live test is held.** A test is never assumed (row 4).
9. **Draft only.** The buyer approves and loads every change; this skill never changes an account.

## Before you start

Read `BUSINESS.md`. Stop only when it is missing or no file names a campaign. No profile: point to `learn-the-business` and offer a quick-start: each campaign's goal, judged-on event, target and budget; this channel's source and guardrail; recent changes; live tests. A "draft, unconfirmed" profile is read as it stands, said in one line; an unknown switches off only the calls that need it; "provisional, to confirm" lines are used, never over a confirmed line.

Sections used: 2 to 6 and 8 to 11; name any watch rule applied.

"Today": the buyer's date, else the last complete day in the data. A partial day never drives a call. Platform counts inside the latest attribution window are provisional. Buyer away: treat profile values as confirmed, state each assumption in one line.

**Two routes; say which you ran.** The full read is the main route: every phase, with tags and the gap test. The quick read is the pack author's faster judgement route, for thin data or a buyer who finds the full read too long or strict: one line per campaign (pace, the judged-on event after the click, days since launch or last change, the call), then the ranked read, no tags or gap test; hard rules and the campaign table still hold. The buyer picks: asked now, else section 8's "Default route"; not set: full read. Thin: no ad, audience or placement table on file, or no campaign past its gates. Buyer away with thin data: quick read.

**Data stocktake.** A gap never stops the job: calls needing the missing item are "not readable", with the last date on file.

- **Campaign list:** goal, judged-on event, bid strategy, target, daily budget, status.
- **Budget plan:** the month's or flight's budget, with dates (section 4's "Budget plan" line, or a file). Missing: pace against daily budgets; none either: pace "not readable", with spend by week and dated step changes.
- **Daily campaign metrics by network.** Missing: no pace or placement read.
- **Change history,** four weeks. Missing: an ad's age is its first day with spend in the export; campaign-level changes are the dated steps in the daily data; neither: make the call anyway, marked provisional.
- **Ad table,** whole window and by week: ad ID, name, ad set, creative, status, spend, impressions, clicks, bid and judged-on events, three-second and 75% views, cost per thousand, frequency, reach, any frequency cap. Missing: no creative phase; no weeks: no fatigue call.
- **Audience results** per signal, with exclusions. Missing: no audience phase.
- **Qualified conversions by campaign and ad,** by conversion week. Missing: guardrail "unknown"; tags provisional; scale capped at the section 4 hard limit for one budget step.
- **Learning status** per unit; **customer list upload dates.**

Checks, in order. A fail makes the affected calls "unknown":

0. **Right report, clean data.** Each file is the report this job needs, dated to the window. A truncated or paged result is partial: say how much loaded. Drop totals rows. Label proxies.
1. **Conversion set-up:** each action by exact name, primary or secondary, counting, windows, duplicates. Not seen: no bid or target call, reads provisional. A double-counted or wrongly set bid event is untrusted: no conversion read on that campaign.
2. **Attribution.** Never compare campaigns on different settings or columns.
3. **Currency** against the section 4 target, at section 6's "Planning exchange rate". None: ask. Buyer away: read in the account's currency, the target beside it at a rate the profile or files state, source named; never make one up.
4. **Tracking-field coverage** (section 6) under the floor on that line (none: 80%, default): ad-level quality "unknown".

**Figures.** Rates are totals over totals, never an average of row rates. A missing value is never zero. Give the absolute move beside any relative lift, and a guardrail that fell beside the win. Two sources differ: show both and say which you used. Label vendor advice as the vendor's.

## Workflow

### Phase 1: Pace, then triage (no changes)

**Pace,** per campaign and channel, on complete days:

- **Plan to date** = the period's budget ÷ its days × days gone, unless the buyer gives an uneven plan. **Projected end** = spend to date + the last seven complete days' average × days left. On pace: within 10% of plan (default).
- **Under.** Name the cause, first fit: paused, disapproved or limited ads; learning or in transition; daily budget under what the plan needs; bid or target too tight; audience too small (frequency high, reach flat).
- **Over.** Daily budget above what the plan needs, or the platform spending past it on strong days.
- **The fix,** a note for the approver: daily budget = (plan − spend to date) ÷ days left, inside section 4 hard limits. In transition: allowed; in a live test: never.
- **Too thin to learn:** daily budget under about six times the target cost per conversion (the pack author's rule of thumb). Say so.

**Triage.** Per campaign: goal, judged-on event, source, target, last change, learning status, guardrail.

- **Campaign window:** the last 14 complete days (default), cut at any campaign-level change inside it.
- Leave out any network section 10 marks low quality. None marked: show the partner network apart and ask (default).

Bucket each campaign with the campaign table. Beside any Needs a look bucket, give frequency and spend per region.

### Phase 2: Creative

Ad level, inside one ad set, judged-on event and attribution setting.

1. **Stage check,** then **tags** from the shared creative table. No Stop or Scale tag with three ads past readable spend: add the ranked read.
2. **Top spenders:** ads making up about 80% of the ad set's spend (default). Three or fewer: name them; any finding rests on them alone.
3. **Hook and hold rates,** then click, by the shared Video stages rule, grouped by section 5's "Ad naming" fields. Asset-level cost per conversion is never the asset's own.
4. **Fatigue** by the shared tree.
5. **Watch list,** for what only a viewer can judge: each creative (ID, name, link), its data, what the data rules out, and what to compare (default: opening, message, offer). Wait for the buyer.

### Phase 3: Audiences

Per audience signal inside one campaign, with the shared creative table: read "ad" as "signal" and "ad set" as "campaign". Stop or replace means remove the signal; Scale means keep it. "Learning limited" is a structure finding: note it beside the budget call. Keep one signal tagged Scale or Protected and one exploration signal per campaign (default).

- **Exclusions.** Customers and recent converters are out of prospecting unless section 10 says otherwise. Not excluded: flag it.
- **Lists.** Flag any customer list not re-uploaded since the last internal export.

### Phase 4: Placements and networks

Share trend: each network's and format's share of spend by week. Spend sliding into cheap placements or static formats while the campaign is under section 5's "Bid event bar" means too little conversion data: the system buys engagement; flag it beside the budget call. Zero judged-on events from n clicks only rules out a rate above about 3 ÷ n.

Calls: keep; exclude or ask (shared Placements rule); too early (under readable spend).

### Phase 5: Frequency

Per campaign and ad set, by week: frequency (impressions ÷ reach) and reach, beside the four weeks before. No weekly figure: use the period the export gives, name it, and compare like with like. No reach or frequency data: "frequency not readable". Frequency is per platform: never add them up.

- **The bar:** the buyer's cap or figure (section 8's "Frequency cap" line, or a section 10 rule); else the campaign's own four-week average; else the platform's guidance; last, over 3 a week for prospecting, over 8 for retargeting (default).
- **High, reach still growing:** budget is ahead of creative: add concepts before budget.
- **High, reach flat** (weekly reach growing under 5%, default): audience used up: widen it or step the budget down; the fatigue tree says which.
- **Low and spread thin** (under one a week, default): narrow before judging results.

### Phase 6: The batch

One batch per week. A campaign enters only once settled (shared rule). One change per campaign per batch, fault fixes apart; pausing several ads in one ad set is one change. When two qualify: ad pauses, then signal removals, placement changes, frequency caps (default).

Each change: campaign, exact setting, before, after, one-line hypothesis, metric and source, re-check date (go-live plus one section 8 cadence), undo. Check it against section 4 hard limits, the section 8 approver and the change log. Another pack skill's draft on this campaign for the same slot: name it and batch both. Pace notes and brief seeds (concept, segment, ad tags) sit beside the batch.

**The budget call,** one line per campaign that needs one, as a draft for the approver: hold, step down or pause. Step down: row 9, settled, past its gates and its platform read window. Pause: awful and past its gates (Demand Gen: by its agreed goal), or the new-campaign rule's early stop. Awful: cost over twice target after noise, spend ÷ (n + 2√n) > 2 × target; a count of zero: row 9's. Else hold.

### Once a month

First cycle of the month, or when the buyer asks (quick read: only when asked): target review against section 4's allowable cost; customer list refresh; geo and device read with the gap test; frequency and reach by month; creative theme retro on section 11 hypotheses.

## Decision rules

The first row that fits wins. A dated fault (broken link, disapproved ad, tracking down) is drafted at once, whatever the row.

**No target** at this grain: section 4's "No target yet" line, then section 8's "Benchmark source" line; neither: ask. The order, for any bar, floor, window or benchmark: the buyer's figure; the account's own history at similar spend scale (with or without a stretch multiplier); the platform's benchmark or the pack author's rule of thumb, named; last, a labelled default. Buyer away: the first that exists. On own history: the campaign's cost over the four complete weeks before the window (default); row 10 then also needs spend ÷ (n − 2√n) under that bar (n ≤ 4: no scale). No bar, or the event known to be immature: rows 9 and 10 "unknown", no scale; bucket on rows 1 to 8, else Healthy. Maturity not known: make the calls, marked provisional.

**Campaign table.**

|#|Situation|Bucket|
|---|---|---|
|1|Set-up check fails, or the source is untrusted|Untrusted. Fix first|
|2|A section 10 rule names it|Do as it says|
|3|The shared Held rule fits, for dates in the window|Held on that metric for those dates only; walk on for the rest. No end date: ask|
|4|The buyer, section 9 or the change log says this campaign sits inside a live holdout, geo or lift test|In test. Held: no change drafted, no results call. Pace and delivery are reported as reads; a dated fault goes to the test's owner as a note. The test read is a separate job (`holdout-test-read`, not in this release): the buyer reads it by their own plan, on section 9's read date (not set: say so). Buyer away, test read asked for: add one block, "TEST: HAND CHECK, NOT A CALL" (delivery ratio before and during, the lift with a plain range, whether it can be told from zero, data faults found), as notes for section 11|
|5|Not settled (shared rule), or a new campaign the new-campaign rule still holds|In transition. New campaign: no campaign pause, budget cut, scale, or bid or target change on results; ad, signal and placement changes still batch|
|6|A network's share of the campaign's spend moved 10 points or more between the window's first and second half (default)|Needs a look: delivery shift. Read each network alone on the clean window|
|7|Guardrail (qualified share, shared definition), on cohorts past the section 3 lag only, below its bar (section 4's "Health metrics"; else the campaign's mature cohorts from the four weeks before × 0.8, default), on 30 or more mature qualified conversions (default). Fewer or none mature: "guardrail thin" or "readable on [date]"; walk on|Needs a look. No scale. Hand-offs: customer quality|
|8|Spend, with no judged-on event count on file|Not readable. Say so first, with spend to date and the weekly rate; ask once for the event, a bar and a hard limit. Past its platform read window: say a results call is overdue|
|9|Over target on the judged-on event after noise: spend ÷ (n + 2√n) > target. This margin fits one campaign's plain count only: never a lift, a difference or a blend. A count of zero: spend over twice target (default)|Needs a look. The budget call|
|10|At or under target, and spent 95% or more of its budget (default) on each of the last seven complete days|Can take more, with its event count. A budget note for the approver|
|11|Otherwise|Healthy (over target within noise: say so)|

**New-campaign rule** (the pack author's). Gates: the shared Settled rule. Once one holds, the settle rule covers each campaign-level change.

- **Which platforms.** Same gates on Meta and Google; on TikTok, Reddit and LinkedIn they apply roughly: say so beside the call.
- **Early stop.** On an established funnel, an awful new campaign (the budget call's test) can be stopped at two weeks. Established: the market's other campaigns run at target, or one channel already puts about 10,000 US dollars a month, converted to the account's currency (the pack author's rule of thumb), through the funnel at target. Sooner only as a business override the buyer records in section 10.

**Platform read windows** (the pack author's rule of thumb): when a campaign's results call is made, once a gate holds.

- **YouTube:** read early. A clear loser, ad or campaign, is off by week two to three.
- **Demand Gen** and other slow upper-funnel campaigns: closer to set and forget; the results call comes at about three months live. Before that it is hold, with one line: "on today's read this would be [hold, step down or pause]". The early stop never applies. One that is awful (the budget call's test) before then goes by the goal agreed with the buyer (section 4's "Upper-funnel goal" line; none: ask, and propose the answer for it):
  - (a) A geo holdout or other incrementality read is running or planned: no stop on platform numbers; the results call waits for that read.
  - (b) The buyer accepts the channel will not show in last-click conversions: judge it on the measure they agree; ask what that is.
  - (c) Neither: at three weeks live, draft a stop, with one line: "the business may be seeing lift the platform does not measure". Buyer away, no goal on file: (c), marked "goal assumed"; ask.
- **Other platforms:** the gates alone.

### Shared creative rules (social, video, Demand Gen, display)

Before any row, in order: untrusted data stops the read; a section 10 rule wins; then Held; then a campaign or ad set not settled is in transition.

- **Judged-on event:** section 5's, joined from the section 6 source if not in the platform. Join fails: read the bid event, tags provisional, no pause.
- **Window:** four complete weeks to the last complete day, starting no earlier than the day after the last campaign-level change. A new ad restarts only its own window, from its first day with spend; fatigue reads on its siblings are labelled "new ad launched [date]" (default).
- **Campaign-level change:** a budget move over 20% (default), or a new bid strategy, target, audience, objective or conversion event. Adding or pausing an ad is never one: it never puts the ad set or campaign in transition, and learning it restarts does not count.
- **Settled:** only once section 8's "Settles after" for that kind of change (none: its "Change cadence"; default two weeks) has passed since the last campaign-level change and the unit has left learning. Before that: in transition, draft nothing. A new campaign waits on its gates instead: three weeks live; over 50 platform conversion events; or spend over 100 × its target cost per conversion (the event it bids on) with cost per qualified conversion over twice target after noise. Once one holds, a call may be made even while the platform shows learning or learning limited.
- **Comparison:** each ad against its own ad set. Spend share and totals cover the whole ad set, the ad included; "the rest" is the ad set less this ad. Ads paused in the window stay in; live-only reads are labelled flattering.
- **Spanning markets:** call per market where the data splits. Else one bar: with judged-on events split by market, Σ(events in market × market target) ÷ total events; with only spend split, 1 ÷ Σ(spend share ÷ market target); with neither, the markets' non-brand spend shares in that formula, tagged (assumed). Never average targets by spend: Say if a market's own target would change the call.
- **Readable spend:** the buyer's figure (section 8's read table, "Readable after spend of"); else twice the target cost per judged-on event; no target: twice the account's own cost per judged-on event, never a spend percentile (defaults).
- **Volume bar** (rows 5 to 7): the ad's expected judged-on events reach 10 in the window, or its spend reaches twice the target cost per judged-on event (default). Expected, so a loser can reach it.
- **Gap test:** expected = spend share × the ad set's total judged-on events. A call needs actual to differ from expected by more than 2 × √(total × share × (1 − share)).
- **Qualified share:** qualified conversions ÷ platform bid events, same ad and dates, by click date, view-through out. Value signalling recorded in section 5: take the extra fires out of the bid events, or use internal counts for both; platform counts are a bid signal only.
- **Protected:** most qualified conversions in its ad set (most judged-on events with no join); near-copies count as one. Blocks a pause, never a scale: a protected ad meeting row 5 is "No change, protected".
- **Held:** section 9 names an outside distortion on this campaign or metric, such as a tracking break or another team's test (never its own launch, budget change or holdout): no call on that metric for the named dates; judge on the nearest clean stage after the click. A market entry distorts only that market's share: read without it.
- **Video stages,** in this order, on ads past their readable spend, against the rest of the campaign type, each beside the window before: hook (three-second views ÷ impressions), hold (views to 75% ÷ three-second views), click (clicks ÷ impressions). Weak: over 20% below the rest (default), after the buyer's figure, the account's own history and, on Meta, the pack author's rule of thumb (hook about 40%, link click-through about 2%, conversion rate about 1%). The pack author's hold, about 20%, is views past three seconds ÷ three-second views: a different measure, so say which is shown. Weak hook: rebuild the opening; weak hold: the story or proof; weak click: the offer or call to action.
- **Placements:** breakdowns show where the system bought, never what a placement causes. Keep every placement in by default; watch each one's share and results weekly. Past its readable spend, excluding one on efficiency is the buyer's call, weighed against the reach it adds: draft it as a question, with spend and results. Brand safety (apps and made-for-kids content, default) and section 10 rules still exclude at once.
- **Video and static together.** Early-stage campaign: one audience. Mature: split only with a hypothesis, after reading the device, country, placement and format splits. Video taking most of the spend at scale and converting far worse than static: test pulling it out; write the test plan first (Hand-offs).
- **Stage check,** week on week, before blaming ads: each rate between the click and the judged-on event (landing page views ÷ clicks, say). One that drops across all ads at once points to the page or tracking: say so, and hold ad stop calls that rest on that week alone.
- **Ranked read** (the quick read's ad call; the pack author's faster judgement route): per ad set or campaign, rank the top spenders (Phase 2) past readable spend on cost per judged-on event. No hard cut-off: the best is the winner (scale, or the model for new creative); the worst, if clearly worse than its peers, a stop draft. Low-spend ads are "starved, no read", never losers. Three or more ranked: always name both, in any bucket bar Untrusted and In test (in transition: provisional). Protected still blocks a pause.

One tag per ad. The first row that fits wins.

|#|Tag|Rule|
|---|---|---|
|1|Cosmetic variant|Near-copy (colour swap, crop). Keep the best on qualified conversions; ask before pausing others|
|2|No conversion read|Section 5's "Learning unit" learning or learning limited, or under its "Bid event bar" (not set: about 30 a week, default); or no judged-on events. Click-through, hook and hold only; no pause or scale|
|3|Low delivery|Under its readable spend after a complete week while a sibling passed it: a sign of weakness|
|4|Too early|Otherwise under its readable spend|
|5|Stop or replace|At the volume bar, below expected by the gap test, cost per judged-on event above target (no target at ad grain: gap test alone). On a click or view goal, also qualified share below the rest's; without that read, tag "weak on goal, guardrail thin", no pause (default). If row 6 also fits, note "wrong customer"|
|6|Wrong customer|At the volume bar, qualified share under three quarters of the rest's (default). Do not scale|
|7|Scale|At the volume bar, above expected by the gap test, at or under target (no target at ad grain: gap test alone), qualified share not below the rest's (no join: provisional). Concept into the brief; budget to the ad set|
|8|Tie|Gap test not cleared. When the ad's cost per judged-on event differs from the rest's by a third or more ((rest − ad) ÷ rest, either sign, default), qualified share agreeing, and about 10 or more judged-on events a side (default), add "leans [cheaper side]", never a pause or scale|
|9|No change|Otherwise|

Before pausing a concept, check its spend in each campaign.

**Fatigue, social and video,** on the weekly ad table back to the last campaign-level change. "Falling" or "rising": each of the last three complete weeks lower, or higher, than the week before (default).

```
Rule out first, in order:
  Not settled -> thin data. Row 2 blocks conversion reads only;
    click-through, cost per thousand, frequency and reach are read.
  Bid, budget, target, audience or event changed, or these ads
    edited, within one section 8 cadence before the decline began
    -> name it.
  Section 9 names a distortion on this campaign or metric -> distortion.
  Daily spend share moved between networks or placements -> delivery
    shift; check a sibling campaign on the same creative.
  Spend moved between campaigns or markets -> mix shift.
  Ad disapproved or limited -> policy.
  Page changed, broke or slowed, or the stage check fails -> page
    fault: open the page and send a test form.
Then: click-through falling and cost per thousand rising on the same ads?
  Under a base week plus three clean weeks -> "fatigue unknown,
    readable on [date]".
  No -> not fatigue yet; re-check next week.
  Yes -> these ads' cost per thousand rose no faster than the rest of
           the ad set's and of the account's -> auction price. No rest with delivery:
           "auction price not ruled out".
         Same ads steady in another campaign (click-through within
           10% of their first two weeks, default) -> audience,
           budget or bid.
         Frequency rising while weekly reach grows under 5% (default)
           -> worn-out audience or creative: test both, a wider
           audience in one ad set, new concepts in another (default).
         Otherwise -> creative fatigue: brief distinct concepts now;
           pause the weakest once replacements are live and row 5
           is met. No reach data: "worn-out audience not ruled out".
```

## Output format

A reply to the buyer uses this. A piece for a section 8 reader takes that reader's format, this working below it.

```
UPPER-FUNNEL WEEKLY: [route, channels, campaigns, dated windows,
today, source and columns]

PAGE ONE (about 700 words at most; all else goes in the appendix
file. Too long: cut rows first, top six (default), and say how many
more are in the file. Never cut a channel or small-spend item that
carries a real question for the buyer: one line each)

ANSWER (150 words or fewer)
The call in one line. Buckets: counts. The two or three numbers
behind it. Pace by channel. Batch: n changes, go-live, approver.
What waits for the buyer.

CALLS, named, most spend first
One line per campaign not healthy: campaign, bucket, call, cost
against its bar, how sure. Held in a test: named, with "test read
is a separate job".
Pace: one line per campaign off pace, with cause and fix.
Batch: one line per change, each ad, signal or placement named;
ranked winners and losers named.

THEN, up to three lines each
Creative (hook, hold, click, fatigue). Audiences. Placements.
Frequency. Rules and defaults applied. Assumptions and missing
data. Questions, five at most.

APPENDIX FILE (upload-ready)
A. Batch, with judged-on metric, undo and approver.
B. Ad table with names, metrics and tags. Never IDs alone.
C. Data pack and watch list.
D. Pace, audience, network and frequency tables.
E. Reader summary, only when asked for: the call, the cause with
   its key numbers, awareness spend on its own line.
F. Test hand check, when run.
```

## Never

- Judge a campaign on internal last click alone.
- Fund one ad inside an ad set.

## Hand-offs

- **learn-from-corrections:** the buyer reads the watch list, sets a threshold or overrules a call.

No skill in this release covers these. Say so, check by hand, and list findings as proposed notes for section 11:

- **Tracking** cannot be trusted: primary flags and counting on each conversion action; platform against internal counts by campaign.
- **A test:** write the hypothesis, cells, length and bar before launch.
- **Customer quality:** qualified share and rate to paying by campaign, on mature cohorts.
