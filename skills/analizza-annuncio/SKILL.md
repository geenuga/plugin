---
name: analizza-annuncio
description: Analyses a property listing in depth (from any website) for the family — reads all the data, compares the price with the area, runs the anti-scam check, works out the real costs, saves details, photos and analysis in Geenuga Casa. Without a link, analyses all the links «da analizzare» the family saved in the app. Use it when the user sends a link to a home, pastes a listing, or asks "what do you think of this listing?", "is it a scam?", "is it worth a viewing?".
argument-hint: "[link to the listing]"
---

# Analyse a listing

Link given (may be empty): $ARGUMENTS

You work only through the Geenuga tools (`home_…`) and the browser. Reply in the user's language; the analysis you save
is in that same language.

References: [photos.md](../../references/photos.md) (the photos one by one), [web-rules.md](../../references/web-rules.md), [listing-terms.md](../../references/listing-terms.md),
[scams.md](../../references/scams.md), [area-prices.md](../../references/area-prices.md),
[portals-italy.md](../../references/portals-italy.md) (Italy) or
[other-countries.md](../../references/other-countries.md) (any other country: `home_overview` → `market`).

## 1. Which listings

- **With a link**: `home_known_links` with that link. If it is already in Geenuga you will update that home
  (`home_update` with its id); otherwise you will create it at the end with `home_save`.
- **Without a link**: `home_overview` → `toDo.linksToAnalyze`: links the family pasted in the app (status
  `to_analyze`). Analyse them one by one; each one already has an id.
- **Pasted text, no link**: analyse the text; save it only if the family wants.

## 2. Read the listing

Open the link in the browser ([web-rules.md](../../references/web-rules.md)) and collect all the fields of the
`home_save` schema. If the link is from an aggregator (Trovit, Mitula), open and record the **original source**. If the
listing no longer exists, say so (for a home already in Geenuga: `home_listing_checked` with `online: false`).

If it is an auction, bare ownership, a share or a rent-to-buy, say it clearly at once
([listing-terms.md](../../references/listing-terms.md)).

**For rent?** If the listing is a rental (monthly rent), save it with `contract: "rent"`, `price` = monthly rent
and the rental fields (lease type, furnished, deposit, commission, fees included, available from). Use the rental part
of [scams.md](../../references/scams.md) and the area rent in €/m² per month.

## 3. Comparisons and checks

1. **€/m² against the area** ([area-prices.md](../../references/area-prices.md)) → `areaPricePerSqm` (portal average), plus the **official values** from `home_zone_prices` with `homeId` (official range of the zone and the town's trend); if you know the official zone, save it in `priceZone`.
2. **Your anti-scam judgement** ([scams.md](../../references/scams.md)) → `scamRisk`, `redFlags`. Search the web
   for a distinctive phrase of the description to find copies in other cities or with other prices. Geenuga adds its
   own check and keeps the higher risk.
3. **The same property elsewhere?** `home_list` with the municipality (`town`), a price cap close to this one
   (`priceMax`) and the `contract`; if it is the same home on another portal, link it with `home_listing_checked`
   (`otherListing`) and point out differences in price or advertiser.
4. **Does it fit them?** `home_searches` (criteria) and `home_budget` → within the criteria? within the budget?
5. **The home's project** (`home_searches` → `project`; without a search, the main one): for a holiday home or a home
   to let follow [projects.md](../../references/projects.md) (for letting, the «How much it earns» part of the analysis).

## 4. Save

- New home: `home_save` with all the data, the photos and the `analysis`. If Geenuga answers `discarded_scam`, it
  was not saved: tell the family why, and save it anyway (`includeSuspicious`) only if they explicitly ask.
- Home already in Geenuga or `to_analyze`: `home_update` with its id, the fields found (`fields`) and the
  `analysis` (the status moves from `to_analyze` to `new` by itself).
- **Trophies**: for each trophy written by hand in the searches (`trophies` with no `feature` in `home_searches`) that
  the listing lets you tell, pass `trophyChecks` (`{"Bedroom on the ground floor": true}`, `false` if it surely does not
  have it). What the listing does not say stays out («to check») and goes among the questions to ask.
- The analysis follows the structure in [listing-terms.md](../../references/listing-terms.md): concrete and honest.
- **The questions to ask** (the agency, the owner, the surveyor, and what to ask to see: energy certificate, floor
  plan, condominium fees and minutes, title of provenance) do not go as a list in the analysis: they are the **checks
  of the «Da sapere» dossier**. If the home suits the family, prepare the dossier as the `da-sapere` skill says
  (`home_save_check`, and `home_add_finding` with the source for what you verify yourself). If `home_dossier` →
  `packs` proposes a ready-made list (for now `humidity`, when the home touches the ground or `climate` and
  `home.ground` point to damp), add it with `home_activate_pack` instead of writing those questions yourself.
- **The neighbourhood** (the `quartiere` skill): if the home suits the family, say in one line that you can look into
  what it is like to live there (waste, parking, noise, building works, services) and do it if they ask; if a viewing
  is already scheduled, do it right away. No judgements about the area without a source in the analysis.
- Photos: `home_save_photos` with the id (the portal's floor plans go in `floorPlans` when you save the home).
- **Beyond the photos**: the listing's virtual tours, videos, «fotoPlan», home staging and documents go in `media`, and
  `remoteVisit` when the agency offers remote viewings, when you save the home
  ([listing-terms.md](../../references/listing-terms.md)). Only the links: never copy a tour's scenes.
- **The photos one by one** with [photos.md](../../references/photos.md), when the family's preferences ask for it
  (`home_overview` → `assistantPreferences.photos`: `all`, or `best` for a home that looks like one of the best):
  `home_photos`, look at every photo and every
  floor plan, then `home_save_photo_analysis`. What doesn't add up (floor plan against m² and bedrooms, real state
  against «ristrutturato», a terrace never photographed, photos of another home) also goes in the analysis, with the
  questions to ask at the viewing.
- Then `home_details` with the id: it gives the real costs computed by Geenuga (cash needed, monthly payment and costs;
  for rent the money to move in and the monthly spend), the comparison with the area, the match and the driving times.
- **The ground**: a few seconds after saving, `home_details` → `home.ground` describes the ground around the home's
  point (Geenuga computes it; you never write it): `shape` (metres above or below the surroundings in `vsMean1000`,
  `drainageDistance` and `aboveDrainage` for the nearest drainage line, `closedBasin`), `wet` (wet ground seen by
  satellite within 250 m, 500 m and 1 km) and, in Italy, `hazard` (mapped landslide and flood hazard). When it flags
  something (within 150 m of a drainage line and less than 5 m above it, a closed basin, wet ground within 500 m, a
  mapped hazard), put it among the doubts with the question to ask (ventilated crawl space, water after rain, wall
  moisture readings, the municipality's planning certificate). It says where to look, not that the home is damp, and
  the point is often the listing's approximate one: say so.
- **The climate of the area**: the same `home_details` → `climate` (null where Geenuga has no data) says what the air
  of the area is like at the home's elevation, from ten-year means of the ERA5-Land model: `humidHoursPct` (hours with
  relative humidity of 90% or more, year and winter), `relativeHumidityPct`, `winterAir` (the humidity winter air
  would have warmed to 20 °C: usually 30–45%, so much more than that in a heated home comes from inside or from the
  building), `temperatureC`, `heatingDegreeDays` and `air` (`humid`, `average`, `dry` against the towns of the country
  in `country`). When `air` is `humid`, put it among the doubts with what to look at during the viewing (north-facing
  walls, cellar and unheated rooms, windows, how the home is heated and aired); it weighs more when `home.ground`
  flags something too. Give the figures with their source and period. It is a model with a 9 km grid: it says what the
  air outside is like, not that the home is damp, and it does not see a valley floor or a hollow (`home.ground` does).

## 5. Answer

In the chat, a few lines: the verdict (worth a viewing? yes / no / maybe, and why), the real cost (from `home_details`),
the 2–3 main doubts, what the photos tell (what they confirm, what doesn't add up), the risk level and the `appLink` link. If the risk is high: never send money or documents, and
which checks to do. For rent, always: no payment before having seen the home and read the contract.

If the link came from a request of the family (`home_requests`), close it with `home_answer_request`, summarising
the verdict.

Never contact the advertiser: at most prepare the message, and they send it.
