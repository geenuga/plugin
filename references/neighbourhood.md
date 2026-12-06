# Researching the neighbourhood («what it is like to live there»)

People viewing a home see the home, not the neighbourhood: they do not know where the rubbish goes, what you hear on
a Saturday night, what is about to be built across the road. This research tells them **before the viewing**, with
the source and the date of each thing, and leaves the family a few things to look at and to ask.

Everything goes in the home's «Da sapere» dossier (the `da-sapere` skill): findings in the `area` section, checks for
what must be seen or asked in person.

## The rules

1. **Things, never people.** Write what happens, where, when, how many times. Never names, nicknames, photos or
   sentences of private people: not in the dossier, not in the chat, not in the source label («public group of the
   town, post of 29 June 2026», not who wrote it). Public officials and news outlets are the only exception, when
   they speak in that role.
2. **Never who lives there.** Nothing about single neighbours or families, nothing about origin, religion, income or
   «what kind of people» live in an area. An area is described by its services, roads, noise and upkeep.
3. **Liveability yes, crime no.** For crime there are only the official figures of the area, the ones the family
   sees on the home's area page in the app: you do not search for thefts, assaults or crime news tied to a street,
   and if you come across them you do not collect them. If the family asks, point them to those figures, with their
   caveats, and suggest asking the neighbours.
4. **Honest labels.** A post or an article is a **dated fact**: «on 29 June 2026 one report with a photo». «It
   happens often» is a **conclusion**, and it says how many reports over how long. Always look for the other side
   (the municipality, the service company) and for whether something changed afterwards.
5. **Social media lean negative**: happy people do not post. Say so when you report what residents write. No scores,
   no «run-down area», no comparisons between neighbourhoods, no alarmism.
6. **It stays the family's.** What you find lives in their dossier and nowhere else.
7. **Say it when there is nothing**: «searched, nothing relevant» is worth as much as a problem found.
8. **The usual web rules** ([web-rules.md](web-rules.md)): the family signs in and passes checks, you stop at a
   block, nothing towards third parties.

## The ladder of sources

| Rung | What | How |
|---|---|---|
| 1. Official papers | the municipality (notices, orders, resolutions, public works, waste calendar), the service companies (waste, water), public tenders | web search and public pages |
| 2. Local press | the news outlets of the area | web search |
| 3. Residents | public groups and pages of the town or the neighbourhood, residents' committees | the family's browser, **only with a yes in the chat** |
| 4. The family | screenshots, links, things heard, things seen going back to the area | what they give you |

Rungs 1 and 2 are always done. Rung 3 never in an automatic round. Rung 4 is always open: ask for it.

The official papers are on the municipality's own site (find it by searching for the municipality's official site:
notices, published orders, council resolutions) and often in PDF attachments that a web search finds; public
tenders in the European Union are on TED. Search in the language of the place.

**The local outlets** are found by searching for something local («`<town>` mayor», «`<town>` town council») and
looking at which sites the results come from: «`<town>` news» alone returns encyclopaedias and national outlets.
Note their **domains**, because a search «restricted to the local outlets» is a search with the site filter of your
search tool, or with `site:` in the query. Put the municipality's site and the service companies' sites (waste,
water) in the filter too: they are «the sites of the place». If one outlet crowds out the others in the results,
run the search again one outlet at a time. The date of an article is the one written in the article: some outlets
show today's date at the top of the page.

**What is not a source.** The summary a search engine writes above the results, and the title of a result: they help
you choose what to open, they are not saved. Before opening a page check that it is about the right town: the
provincial capital and towns with a similar name often come up.

## Before searching: where the home is, and what is around it

From `home_details`: town, district or neighbourhood, street and number, coordinates, whether the point is confirmed
(`home.locationConfirmedAt`), and in the description the places the agency names («near the park», «a short walk from
the school»).

Then **the places around it**, a few minutes on foot: schools, bars and restaurants, car parks, waste collection
points, the main road, the railway, plants, building sites. Look at the map around the point (the maps in the
browser, street-level views). If you can only read web pages, OpenStreetMap answers one question per home (one,
plus a single second try if it does not answer; never a burst):

```
https://overpass-api.de/api/interpreter?data=[out:json][timeout:25];nwr(around:400,<lat>,<lng>)[name][~"^(amenity|shop|leisure|railway|man_made)$"~"."];out tags center 40;
```

From a command line the question must be URL-encoded and needs a `User-Agent` header, otherwise it is refused. It
only gives places with a name (schools, bars, sports venues, stations): no roads or car parks, and a waste
collection point or a new bar is often missing.

The main road, the station, the public transport lines and the nearby airport **always** come from the town's entry
on Wikipedia or Wikivoyage: read the part on roads and transport, not the whole entry. If the map does not answer,
the names of the places come from there too, and from the street's page on an online street directory. Say in the
summary that you know the town's places, not what is a few minutes from this home.

The **names** you find (the school, the sports hall, the square) are the words to search for: the street name alone
finds almost nothing. The neighbourhood written on the portals is a label, sometimes a wrong one: search with the
street name before you search with the district. If the point is not confirmed, say so: the places around may
belong to another stretch of the street.

«Street» or «avenue»: the press and the municipality often write the same road differently. Search first with the
full name; if nothing comes up, with the name alone when it is a proper name (a person's surname: yes; «Station»,
«Rome», «Martyrs»: no, too generic). Treat it as the same road, and if a doubt remains (two roads with the same
name, a number that does not fit) open a check.

## The topics: first how it works, then what goes wrong

For each topic start from a **structural question** about the town («how does it work here?»), then narrow to the
district, the street and the places around. The structural question is what uncovers the things the family did not
know to look for: in one trial the most important finding was not «bags left on the ground» but «this block
has no door-to-door collection».

| Topic | The structural question | Typical searches (then with district, street, places) |
|---|---|---|
| **Waste** | How is waste collected in the town (door to door, street bins, card-operated collection points)? Does it apply to this street or this block too? Who runs the service, and is the contract changing? | `<town> waste collection how it works` · `<town> waste collection <street>` · `<town> waste contractor tender` · `<town> rubbish complaints` |
| **Parking** | Where do residents park: paid bays, residents' permits, restricted traffic zones, a market or a school that empties the spaces? | `<town> residents parking permit` · `<town> restricted traffic zone` · `<town> <street> parking order` |
| **Traffic** | Which road leads out, and when does it jam? Works or closures planned? | `<town> traffic <main road>` · `<town> road closure <street>` |
| **Noise** | What makes noise nearby: bars, a school, a road, the railway, flight paths, church bells, events? | `<town> noise residents <place>` · `<town> nightlife order` · `<nearby airport> flight paths noise <town>` |
| **Smells** | Are there plants within a few kilometres: landfills, waste plants, sewage works, livestock farms, industry? | `<town> landfill` · `<town> waste plant` · `<town> bad smell` |
| **Water** | Who runs the water? Any do-not-drink orders, rationing, pressure drops? | `<town> water not drinkable order` · `<town> water outage` |
| **Power and internet** | Do mains gas and fibre reach this street? Recurring blackouts? | `<town> power cut <district>` · for fibre the official coverage map, not the price-comparison sites |
| **Roads** | How is the road kept: potholes, lighting, flooding, snow or ice; is it a private road or run by a residents' association? | `<town> <street> flooding` · `<town> <street> street lighting` · `<town> road maintenance <district>` |
| **Animals** | Wild boar, strays, mosquitoes, anything that is an issue in the area? | `<town> wild boar` · `<town> <district> animals complaints` |
| **Building works** | What is about to be built or changed nearby: public works, new housing, masts, roads, zoning changes? | `<town> <district> project` · `<town> new development <street>` · `<town> mast <district>` · `<town> public works` |
| **Services** | Schools, doctor, pharmacy, public transport and shops: what is within walking distance, what is closing or opening? | `<town> <district> school` · `<town> bus line <district>` |
| **Events** | Festivals, the market, tourism: on which days does the area change face? | `<town> festival traffic` · `<town> weekly market where` |

Find the words between `<…>` before you search: the main road, the station and the airport from the town's entry; the
plants (landfills, sewage works, industry) by searching `<town> landfill` and `<town> waste
plant` and looking at the neighbouring towns too. If you cannot find a word, skip that search: do not make it up.

**The order.** The typical searches are examples, not a list to run in full.

1. **First the local press on the street**: `<town> <street name>` restricted to the local outlets, then the same
   with the names of the places around. In our trials it was the search that found the most.
2. **Always, in depth**: waste, parking, noise, building works, water. Two searches each: the structural question
   **in the sites of the place** (municipality, service company, outlets: unrestricted, it returns other towns),
   then what goes wrong **in the local outlets** with the street or a place around.
3. **The other topics** with one search only in the sites of the place, or more if the places around suggest them
   (a sports hall: events and traffic; a railway: noise). Topics that sit close together can share one search.
4. **«And since then?»**: when you find old news (a service announced, a building site), look for how it is today
   with the **name of the thing** (the new collection points, the building site in … street) in the local outlets:
   the year in the query helps little.

A search that returns only other towns is run again once in the sites of the place, not rephrased three times. Read
the pages that matter (usually about ten in all), not only the titles of the results. A home in a block or a
residential complex: search for the name of the complex too, if you know it.

**What you come across and do not open.** Crime headlines (offences, assaults, accidents involving people): do not
open them and do not count them. An order about opening hours or noise is liveability: save the hours, the stated
reason and the expiry, nothing else. If a useful article names private people, they do not enter the dossier; a
public official is cited by role («an opposition councillor»). The link stays as it is, even with a name in it. A
building site on social housing is a building site: where, when, how long; nothing about who lives there.

**When a source cannot be read.** A PDF your tool cannot read: if it saves it as a file, read it from the file;
otherwise try once to open it in the browser. A site that refuses access (401, 403, 429, a check): stop on that
site for the whole round, as the web rules say; of its articles only the titles remain, and titles are not saved.
A register of municipal acts that search does not reach, an act that is only a title with an attachment: nothing is
saved. In all these cases say so in the summary and, if it matters (the rules of a restricted traffic zone, a
building site outside the door), open a check for the municipal office. Do not guess from a title or a file name.

## How to write what you find

With `home_add_finding`, `section: "area"`:

- **The topic is the first word** of the text, followed by a colon, in the family's language and always with the
  same word: «Waste: …», «Building works: …». In Italian: Rifiuti, Parcheggio, Traffico, Rumore, Odori, Acqua, Luce
  e internet, Strade, Animali, Cantieri, Servizi, Eventi. That is how they are found again.
- **`kind`**: `fact` for what a source says (with the date of the fact in the text, and `saidAt` = the day you read
  it); `conclusion` for what you draw from it («three reports in ten months: it happens, we do not know how often»).
- **Source**: `sourceKind: "web"` with `sourceLabel` («Municipality of …, order no. … of …», «<outlet>, <date of
  the article>») and `sourceUrl` for what you read yourself; `sourceKind: "person"` with «screenshot from <who
  in the family>, public group of the town» for what they give you. Never the name of whoever wrote a post.
- **Who says it** goes in the text: «the municipality announces», «the opposition claims», «one report says». A
  partisan statement is reported as such, saying whether the other side answered.
- **Few and useful**: one or two findings per topic that has something to say. Findings are never deleted: do not
  save in bursts, and do not save the same news twice from two outlets.
- **Does it really concern this home?** If it depends on the street number, the side of the street or an unconfirmed
  point, write it («if the number is among …») and open a check to confirm it. A figure the service company gives
  by «zone» (the water of zone X, the calendar of zone Y): if the zone is the one written in the home's record, save
  **that the company names that zone**, said that way, and open a check for the people who live there; never
  attribute a zone's hours, days or values to the street. If you do not know which zone the street falls in, only
  the check.
- **Old news with no follow-up** is saved all the same, with its date and «I could not find how it is today», and
  the question about today becomes a check.
- **One fact, several topics**: choose the topic the family would look under (the market outside the door:
  «Events»; a restricted traffic zone and its cameras: «Parking»), and do not save it twice.
- **Undated sources**: say so in the label («undated; the file appears to be from <month and year>»).
- **A guess is not a conclusion.** «There is a secondary school, so there will be traffic at 8» has nothing behind
  it: save the fact (the school is a short walk away) and turn the guess into something to look at, in a check.
- **A plant nearby with no documented problems** (a landfill in the next town, with no recent complaints you can
  find) is not a finding under «Smells»: it would read as an alarm. One line in the summary of the round.
- A finding has one link: with two sources, the link is the main one and the other goes in the label.

**The summary of the round**, one only, at the end: a `conclusion` finding, `section: "area"`, that begins with
«Neighbourhood — round of <day>:» in the family's language (in Italian exactly «Quartiere — giro del <giorno>:»;
in another language translate it once and always use the same words) and says which rungs you covered (official
papers, press, residents or not, material from the family), the topics with something to know and the topics with
no result, **telling apart** «searched in depth, nothing relevant» from «searched in part» (the noise of the bars
yes, the railway no), from «one search only, which found no local sources» and from «only titles I could not
read»: the last three reassure nobody. It also says what you could not read. It is your conclusion: no source and
no link, `saidAt` = today. It is what tells you and the family that the round was done: before doing it again, look
in `home_dossier` for an `area` conclusion that begins that way.

## What residents write

- **Only if the family says yes in the chat**, for that time: «Do you want me to look in the public groups of the
  town too, from your browser? I only read.» Never in an automatic round.
- In their browser, in a tab of your own: the search **inside** a public group or page (or a group they already
  belong to), with the same words as the topics. A few pages, at a human pace.
- **Read only**: never join a group, post, comment, react, send messages or follow pages.
- **If a sign-in page, a cookie banner or a check appears, stop**: do not accept and do not retry. Say so («you are
  not signed in to Facebook in this browser») and ask for screenshots.
- Of a post you save: the topic, what it shows, where, the day, how many reactions and comments if they help weigh
  it, and «public group of the town» as the source. Of the comments at most the gist («several comments say it
  happens often»), never the sentences nor who wrote them.

## What the family gives you

Screenshots, links, «the barman told us that…». Read, sum up by topic with the rules above, and **show what you will
save before saving**: save after their yes. Dates without a year on social media are in the current year. Images are
not kept: the summary stays. Then look for confirmation in official papers and the press: a screenshot often gives
the right word to search for.

## The sheet for the viewing

What you found becomes a few **checks** (`home_save_check`, with `title`, `why`, `askWho`, `moment`, `weight`,
`goodAnswer`, `badAnswer`), three or four, no more:

- what to **look at** (`askWho: "us"`, `moment: "visit"` or `"before_offer"`): «Walk past the collection point at
  two different times», «Come back on a Saturday night: what do you hear from the garden?», «Where do people park at
  8 pm?»;
- what to **ask** whoever knows: the building manager (`condo`), a neighbour (`neighbors`), the agency (`agency`),
  the municipal office (`municipality`), with `goodAnswer` and `badAnswer`;
- the weight is almost always `important` or `curiosity`: a neighbourhood matter is a `potential_blocker` only if
  the family says so.

The moment: `before_visit` for what is worth knowing before going (the exact street number, to ask the agency),
`visit` for what is looked at and asked on the spot, `before_offer` if the viewing has already happened (they go
back and look). The viewings in `home_details` say whether it has.

If there are more than four things to check, **merge** the ones done at the same time and with the same person
(«come back on a market day: where do you park, how do you get in, where is the waste point?») and keep first the
ones everything else depends on: the street number, and the thing that changes everyday life.
