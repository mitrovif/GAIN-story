# GAIN 2026 submissions tracker

A one-page dashboard that follows GAIN 2026 responses as they arrive (collection 3–22 November 2026).
It is a single static page (`index.html`, d3 from a CDN, no build step), so it can be hosted on
GitHub Pages and added to a Teams channel as a tab.

**Right now it runs on demo data**: `data/gain2026_DEMO.csv` is a simulated 2026 round made from
GAIN 2024–2025 answers (`tools/make_demo_data.py`); every title starts with "[demo]" and a red banner says so.

## What is on the page

| Panel | What it shows |
|---|---|
| Headline tiles | Examples, responses, countries, country-led · institution-led, share using the Recommendations, days to deadline, progress against GAIN 2025 (117 examples) |
| Globe / map | Examples per country (drag to turn, Ctrl/⌘ + scroll to zoom, click a country to filter everything); red pulses mark countries with a response in the last 24 hours |
| Timeline | Cumulative examples by lead, with campaign milestones and the GAIN 2025 total; responses per day below. **Click** the chart to see the round as of that moment, **Replay** to watch it fill up |
| Examples using the Recommendations | The story's double donut: every example using them is a dot, grouped into IRRS, IRIS, undetermined, mixed use (dot split, combinations listed) and IROSS, with the inner ring split by lead. **By lead** swaps the two. Below: the three Recommendations covers (`assets/recs/`), each with the examples applying it, alone or in mixed use; hover a cover to light up its examples, click to open its EGRISS page |
| By region, top countries, top organisations | Country-led and institution-led side by side |
| Data sources, population groups | Multi-answer tallies |
| Latest submissions | Searchable feed, newest first |

Filters (lead, Recommendation, region, country) apply to every panel.

## Run it locally

```bash
python3 -m http.server 8123
```

Then open http://localhost:8123/dashboard/

## Connecting the live data

The page reads, in order: `?src=<url>` from the address, else `data/gain2026.csv` next to the page,
else the demo file. It re-reads the feed every 5 minutes (`?refresh=2` for every 2) and shows when it last read it.

The feed is one row per **example** (CSV, or JSON as an array of the same objects):

| Column | Example | Notes |
|---|---|---|
| `response_id` | `R26-014` | Same id for all examples in one questionnaire |
| `submitted_at` | `2026-11-04T09:30:00Z` | ISO date-time |
| `country` | `Kenya` | Empty for regional or global examples |
| `organisation` | `Kenya National Bureau of Statistics` | |
| `lead` | `Country-led` / `Institution-led` | |
| `title` | | Short title of the example |
| `recommendations` | `IRRS;IRIS`, `IROSS`, `Used, undetermined`, `Not used`, `Don't know` | Two or more codes count as mixed use; "undetermined" means used, which one not said |
| `data_source` | `Survey;Administrative data` | `;`-separated |
| `population_groups` | `Refugees;IDPs` | `;`-separated |
| `phase` | `Completed` | Phase of implementation (PRO06) |
| `coverage` | `The national population, including displaced people` | Whether the example covers only displaced people or the whole population (PRO08C) |
| `description` | | The respondent's description (PRO13), cleaned: email addresses, phone numbers and web addresses removed, cut to 600 characters. Published since 3 December 2026 |
| `region` | *(optional)* | Filled from the country when empty |

Kobo-style names (`_submission_time`, `_uuid`) are also understood.

### From Kobo

`tools/kobo_to_csv.py` reads the GAIN 2026 form through the Kobo API and writes `data/gain2026.csv`.

1. In `kobo_config.json`, set the Kobo `server` (e.g. `https://kf.kobotoolbox.org`, `https://eu.kobotoolbox.org`
   or your organisation's own Kobo), the form's `asset_uid` (in the form's URL in Kobo), the repeat group
   that holds the examples, and the question **names** from the XLSForm for each column.
2. Get an API key: Kobo → Account settings → Security → API key. Use an account that can only *view*
   the GAIN 2026 form.
3. Run it once locally:
   ```bash
   KOBO_TOKEN=<your key> python3 dashboard/tools/kobo_to_csv.py
   ```
   Select answers come out as their labels (read from the form), so country names and IRRS/IRIS/IROSS
   match what the page expects. Submissions marked "Not approved" in Kobo (e.g. tests) are skipped.

**Keeping it live.** The publish workflow (`.github/workflows/pages.yml`) runs every 30 minutes from November to
January (collection, then the Secretariat's review), runs the script with the `KOBO_TOKEN` repository secret and puts the fresh file straight into
the published site. The Kobo data is never committed (`dashboard/data/gain2026.csv` is in `.gitignore`).
The page re-reads it every 5 minutes, so a new response shows within about 20 minutes. Until the secret
and `kobo_config.json` are in place, the step skips and the page shows demo data.

To switch it on: GitHub repo → Settings → Secrets and variables → Actions → New repository secret,
name `KOBO_TOKEN`, value the Kobo API key. Add it to the repository whose Pages link goes in Teams
(`mitrovif/GAIN-story` or the EGRISS copy).

### Updating within minutes of a submission

GitHub's 15-minute schedule often starts late, so the GAIN 2026 form also tells GitHub directly when a
submission arrives (a Kobo REST Service). It sends **no submission data**: the body is only
`{"ref":"main"}`, which starts the publish workflow; the workflow then pulls from Kobo as usual. The
page re-checks every 2 minutes, so a new response shows within about 3 minutes.

Only the mitrovif copy is notified (the egrisstats organisation does not allow fine-grained tokens), and
GitHub's schedule has in practice not run at all. So each copy of the page reads the `_meta.json` of both
published copies and loads whichever pull is newest: the EGRISS link shows the data the mitrovif copy
took from Kobo seconds after the submission. The list is `CONFIG.mirrors` in `index.html`.

Set up on the EGRISS copy (the Teams link):
- GitHub fine-grained token "Kobo - GAIN tracker": resource owner `egrisstats`, only the `GAIN-story`
  repository, permission **Actions: read and write** only (it can start the workflow, not change code),
  expiry 30 days.
- Kobo, the form, Settings, REST Services, Register a new service: endpoint
  `https://api.github.com/repos/egrisstats/GAIN-story/actions/workflows/pages.yml/dispatches`, type JSON,
  no authorization, headers `Authorization: Bearer <token>` and `Accept: application/vnd.github+json`,
  custom wrapper `{"ref":"main"}`, fields subset `INT02` (nothing else is sent anyway).
- Kobo project managers can see the token in the REST Service settings; revoke it after collection.

## Hosting and personal data

Decided 4 Nov 2026: **public GitHub Pages link, with example titles, without any personal data on the
people who submitted.** The page is not linked from anywhere public; anyone with the link can open it.

Published, per example: country, organisation, lead, title, Recommendations, data sources, population
groups and submission time. Never leaves Kobo:
- respondent name, email, phone, position or any other contact question: the script reads only the
  mapped questions and refuses to run if one of them is named like a contact field
  (`respondent`, `email`, `phone`, `contact`, `focal`…);
- Kobo metadata: the Kobo username (`_submitted_by`), device id, location;
- the Kobo submission id: replaced by a one-way hash, so the examples of one questionnaire still group
  together without exposing it;
- email addresses and phone numbers typed into a title: blanked out.

If the round needs to go fully private later: a private repository with Pages access control (GitHub
Enterprise Cloud) or Azure Static Web Apps with Microsoft sign-in. Both work, but sign-in pages usually
open in the browser rather than inside a Teams tab.

## Add it to Teams

Yes, it can be a tab. In the channel: **+** (Add a tab) → **Website** → name it "GAIN 2026 tracker" →
paste the page URL → Save. It shows inside the tab in Teams desktop, web and mobile, and fits the tab width.

What decides whether it works:
- The URL must be `https` and the host must allow being shown inside another page. GitHub Pages does.
- The public Pages link has no sign-in, so it displays inside the tab. (Sign-in protected pages usually
  don't: the sign-in page refuses to load inside Teams and the tab offers to open the browser instead.)
- Tab link: `https://egrisstats.github.io/GAIN-story/dashboard/` (or the EGRISS copy's Pages address).
- Anyone in the channel can open the tab; Teams does not add its own access control to a Website tab.

## Prompt for a dashboard platform

To try the same thing elsewhere (claude.ai Dashboard, Power BI Copilot, etc.), attach a sample of the feed
(`data/gain2026_DEMO.csv`) and use:

> Build a one-page, interactive dashboard tracking GAIN 2026 survey submissions in real time (collection
> 3–22 November 2026, EGRISS Secretariat, internal). Data: one row per example with response_id,
> submitted_at, country, organisation, lead (Country-led / Institution-led), title, recommendations
> (IRRS, IRIS, IROSS, several = mixed use, or Not used / Don't know), data_source and population_groups
> (both `;`-separated). Refresh from the source every 5 minutes and show the last refresh time.
> Layout, dark navy theme: (1) headline tiles: examples, responses, countries, country-led vs
> institution-led, % using the Recommendations, days to the 22 Nov deadline, progress against GAIN 2025
> (117 examples: 63 country-led, 54 institution-led); (2) a large rotating globe shaded by examples per
> country, click a country to filter the page, pulse countries with a response in the last 24 hours;
> (3) a timeline of cumulative examples stacked by lead with campaign milestones (launch 3 Nov, mid-way
> 11 Nov, one week left 16 Nov, deadline 22 Nov), a GAIN 2025 reference line, responses per day, and a
> replay control; (4) use of the Recommendations as a double donut: each example a dot in the outer ring,
> grouped IRRS / IRIS / undetermined / mixed use / IROSS with leader-line labels, inner ring split by lead,
> total in the centre, plus the three Recommendations cover images with how many examples apply each; (5) country-led and institution-led by region, top countries, top organisations;
> (6) data sources and population groups; (7) a searchable feed of the latest submissions.
> Global filters: lead, Recommendation, region, country. Colour-blind-safe colours, one consistent
> colour per lead and per Recommendation across all charts, tooltips on every mark.

## Possible repeats

Each Kobo pull runs `tools/repeats.py`, which adds two columns to `gain2026.csv`:
- `reported_before`: the example looks like one in GAIN 2023–2025 (`pipeline/data/gain_examples.csv`, the
  analysis-ready roster): same country (or same organisation for regional/global examples) and titles
  sharing most of their distinctive words. Rare words count more than common ones ("census", "survey",
  "press release" count for little), and titles naming different years (Census 2015 vs Census 2026) are
  taken as another round, not a repeat.
- `possible_duplicate`: the same check against the examples of *other* 2026 responses.

A third column, `repeat_reason`, says why in plain words (same country or organisation, which key title
words are shared, whether the earlier one was reported as planned), and `repeat_checked` gives how many
past examples from that country were compared, so unflagged examples read "No match among the 9 GAIN
2023–2025 examples from Kenya".

**Years and stage.** `repeat_caveat` reads the years and stages: GAIN <year> reports that year's work, so
a match in GAIN 2025 is last year's round. It says, and `repeat_suggested` proposes, one of: *update* (the
earlier one was reported as planned or ongoing, the 2026 title says it was published or disseminated, or
both titles name the same or adjacent years), *new_round* (a recurring activity such as a training,
press release or annual statistic, or last reported more than a year ago), or *repeat* (reported in GAIN
2025 with nothing pointing to a new stage, or given by two 2026 responses). The 2026 stage comes from
PRO06 (design/planning, implementation, completed, ongoing). The page shows the suggestion until a decision
is recorded.

**It runs by itself.** All of this happens inside the Kobo pull (`tools/kobo_to_csv.py` calls
`tools/repeats.py`), which runs on every submission (Kobo notifies GitHub) and on every publish, so new
examples are checked within minutes. Nothing needs to be run by hand. The only manual step is recording
decisions in `data/repeat_review.csv`. If the analysis-ready roster gets a `phase` column, the check uses
the earlier stage too.

**Decisions.** `data/repeat_review.csv` records what the team concluded, one row per checked example:
`response_id` and the first words of the title (`title_start`) as shown on the page, `decision`, `note`,
`reviewed_on`. Decisions: `repeat` (same example reported again), `update` (follow-up: new stage or
output of an earlier example), `new_round` (another edition of a recurring activity), `not_repeat`
(checked: a different example). Edit it on GitHub in both copies, or ask Claude to; the page reads it on
every refresh and shows the decision in place of "not checked yet".

The page shows all this under the title in *Latest submissions*, with a "Possible repeats" button that
lists only those (and anything with a decision). They are hints to check by hand: a recurring training or an annual release can rightly be
reported again. Run `python3 dashboard/tools/repeats.py <gain2026.csv> -v` to see matches and near misses.

The day-by-day comparison counts day 1 from each round's first submission after launch: 20 Sep 2023,
18 Nov 2024, 3 Nov 2025 (the launch email; two test submissions came on 30 Oct) and 3 Nov 2026 (tests on
29 Oct). Test submissions before day 1 count on day 1.

## Alignment review (No and Don't know answers)

Examples whose respondent said the recommendations were not used, or did not know, go to the
Secretariat's alignment review. The rules are in `alignment/spec/decision_tree.json` (thresholds,
points, criteria and paragraph references); `alignment/src/alignment_rules.py` and `.js` implement
them, and both pass the 15 cases in `alignment/tests` (`python3 alignment/tests/test_rules.py`,
`node alignment/tests/test_rules.js`).

The work happens in two places, because the review needs the respondents' descriptions and partners
and both repositories are public:

- **Private reviewer page** (claude.ai, shared only with the Secretariat): the queue grouped by
  organisation, the decision tree for each example with suggested answers and the reason for each,
  saved decisions with reviewer and date, email drafts per organisation, and the summary figures.
  Built from `alignment/review/review.html` (`python3 alignment/review/build.py <out.html>` inlines the
  rules). The queue is loaded by `dashboard/tools/alignment_queue.py`, which reads Kobo and writes a
  JSON file **outside** this repository (it refuses a path inside it); Claude loads that file into the
  page's store. Ask Claude to "refresh the review queue" when new No or Don't know answers come in.
- **Public tracker**: the "Answers to review" button in Latest examples, a line on each such example,
  and three figures under the recommendations chart (use as reported, after review, alignment).
  It reads only `dashboard/data/alignment_review.csv`: response id, title start, outcome, score and
  date, never a description. Ask Claude to "sync the review decisions" to update it from the page.

Suggestions are hints, never decisions: every tick is confirmed by the reviewer, PRO09 as reported is
never overwritten, and decisions go to the `*_reviewed` and `review_*` fields at the close of collection.

### A second survey (UNESCWA)

GAIN 2026 also runs as "GAIN 2026 + ESCWA regional module", a second Kobo form with the same GAIN questions plus a
regional module. It is listed under `extra_forms` in `kobo_config.json`; `kobo_to_csv.py` reads its examples into the
same columns and sets `survey` to `UNESCWA` (empty for the main survey). The regional questions (`ESC_…`) are not read.
On the page those examples carry a coloured line and a UNESCWA tag, and a Survey filter appears once the first one
arrives. If the extra form cannot be read, the main feed is still published and the job log says why.
