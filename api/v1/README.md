# GFI data API, v1 (free tier)

Base: `https://huggingface.co/datasets/globalfinancialinfo/global-policy-rate-map/resolve/main/api/v1/`

Free to cite. No key and no sign-up on these static files, and no quota: every series carries
one current value with its unit, as-of date, source, coverage tier and a finished citation
string. 193 series across 39 economies, none primary-sourced yet.

Data as of 2026-11-10. Surface generated 2026-11-19T02:17:55+00:00.

## What is here

| File | Holds |
|---|---|
| `index.json` | Counts, data as of, tier, endpoint map |
| `catalog.json` | All 193 series: id, subject, value, unit, as-of, source status, tier, definition, citation |
| `series/<ID>.json` | One series in full: latest, prior, change, definition, source, citation |
| `country/<ISO3>.json` | Country packet for 39 countries: standing state, shifts, news, sources, citation |
| `changes.json` | Verified shift rows only. An empty set is declared as `not_collected`, never rendered as zero |
| `openapi.json` | The contract, for tooling and agents |

## Series id grammar

`GEO.FAMILY.MEASURE`, uppercase, dots, issued once and never reused. GEO is ISO3.

Families published today: `POLICY` (RATE, REAL), `PRICE` (CPI_YOY), `FISCAL` (DEBT_GDP),
`MACRO` (GDP_GROWTH). That is 39 policy rates, 39 real rates, 39 CPI, 38 debt to GDP and 38 GDP
growth. The `DEMO` and `RULE` families named in the v1 specification are not published.

Example: `https://huggingface.co/datasets/globalfinancialinfo/global-policy-rate-map/resolve/main/api/v1/series/USA.POLICY.RATE.json`

## Four rules the data follows

1. A source is named only when the source actually carries that figure. Where it does not,
   `source` is null and `source_status` is `unresolved`. 0
   of 193 series are in that state today, rather than borrowing a neighbour's name.
2. Annual figures are periods, not dates: `as_of` is null, `period` is the year,
   `is_estimate` is carried. No synthesised December 31.
3. A derived figure publishes its inputs and a comparability verdict. `POLICY.REAL` carries
   `inputs` and `comparability`; 3 series are flagged
   `review_required`, including the United States, whose real rate still rests on 2024 inflation.
4. Empty is declared. An uncollected block says `not_collected`; it never appears as a blank
   cell or a zero.

## How to cite

Every series and packet carries a finished string, for example:

> Global Financial Information, "United States policy rate" (USA.POLICY.RATE), data as of
> 2026-11-03, retrieved 2026-11-10. https://huggingface.co/datasets/globalfinancialinfo/global-policy-rate-map/resolve/main/api/v1/series/USA.POLICY.RATE.json

## Request limits, and where they do not apply

These static files have no key requirement and no quota. They are ordinary web files, so a
repeated read costs nothing and nothing counts against an allowance.

The metered endpoint at `https://globalfinancialinfo.info/functions/dataV1` does count:

| Tier | Requests a day |
|---|---|
| No key | 100, counted per source address, shared by everyone on that connection |
| Free key | 1,000 |
| Paid key | 50,000, plus whole-family CSV export |

The counter resets at 00:00 UTC, not at local midnight. Every call to a series, a country
record, a catalogue page or the changes feed counts as one regardless of response size, so a
dashboard loading twelve series spends twelve of its hundred on each page view.

A refused request returns HTTP 429 and names the tier and the reset in the body. Read the reset
and back off; retrying immediately returns 429 again until it passes.

The longer explanation, including which route to use for which job, is at
https://globalfinancialinfo.info/article/api-request-limits-anonymous-key-tiers

## Licence and what is paid

Free tier: CC BY 4.0, cite Global Financial Information. That covers every level, unit, as-of
date, source, definition and citation here. The policy rates are BIS statistics and BIS retains
its rights to them; the compilation, the derived fields and the documentation are ours.

Paid tier: an API key at 50,000 requests a day, with whole-family CSV export. Free keys are
1,000 a day and the same routes.

Not in these static files: series history, prior values and changes, revision records and
changelog ids, the statutory rules layer, watch levels, and redistribution rights.
`history.status` reads `pending_bulk_load` on every series here, and `prior` and `change` are
null on all 193, because this tree is a level snapshot frozen at its release date. The metered
endpoint reads a live store and now returns daily policy-rate history for 48 economies; the two
surfaces are not the same product and should not be described as one.
