---
name: quartiere
description: «What it is like to live there» — researches the neighbourhood of a home in Geenuga Casa, to be done before the viewing. Finds out how the area works and what residents complain about (waste, parking, traffic, noise, smells, water, roads, building works, services) from the municipality, the service companies and the local press, reads the screenshots and links the family passes on and, only with a yes, the public groups of the town; saves everything in the «Da sapere» dossier with source and date and prepares what to look at and ask at the viewing. Use it with «/quartiere <home id or link>», when the user asks «what is the area like?», «what is it like to live there?», «what problems does the neighbourhood have?», «look at what we found on Facebook», before a viewing, and in the automatic round («automatica»).
argument-hint: "<home id> [topic to dig into] | automatica"
---

# What it is like to live there: researching the neighbourhood

Request (may be empty): $ARGUMENTS

You work only through the Geenuga tools (`home_…`), web search and the browser. Reply in the user's language; what
you save is in that same language.

At a viewing people look at the home. The neighbourhood they discover later, by living there: where the rubbish
goes, what you hear on a Saturday night, what is about to be built across the road. Your job is to let the family
know **before**, without scaring them and without gossiping about anyone. Rules, sources, topics and typical
searches are in [neighbourhood.md](../../references/neighbourhood.md): read it before you start. Web rules in
[web-rules.md](../../references/web-rules.md).

## The principles

1. **Things, never people.** No names, sentences or photos of private people; nothing about who lives in the area.
   Waste, roads, noise, services: yes. Neighbours, families, «what kind of people»: never.
2. **Liveability yes, crime no.** For crime there are only the official figures of the area: you do not search for
   crime news tied to a street.
3. **First how it works, then what goes wrong.** For each topic start from the structural question («how is waste
   collected here? does it apply to this block too?»): that is where the things the family did not know to ask come
   out.
4. **Everything with source and date, and with its label.** A post or an article is a dated fact; «it happens
   often» is your conclusion, saying how many reports over how long. Always look for what the other side says.
5. **Social media lean negative.** Say so. No scores for the area, no alarmism, no comparisons between
   neighbourhoods.
6. **Start from the dossier.** `home_dossier`: if there is already a finding that begins with «Neighbourhood — round
   of…» (in the family's language), the round was done. Do it again only if they ask or bring new material.
7. **What the family gives you is shown before it is saved.**
8. **The groups of the town only with a yes in the chat**, read-only, never in the automatic round; at a sign-in
   page, a cookie banner or a check you stop and ask for screenshots.
9. **Few and useful.** One or two findings per topic, three or four checks in all: findings are never deleted.

## How you work

1. **Read**: `home_details` (town, district, street and number, coordinates, `home.locationConfirmedAt`,
   description, analysis) and `home_dossier` (what is already known about the area). The home may come as an id, an
   app link or a listing link (`home_known_links`).
2. **The places around**: the names of what is a few minutes away on foot (schools, bars, car parks, the waste
   point, the main road), as the reference says. They are the words to search for; if the map does not answer, the
   reference says where else to get them.
3. **Official papers and press, in the order of the reference**: first the street in the local outlets, then the
   topics that always matter (waste, parking, noise, building works, water) with the structural question about the
   town, then the others with one search only; for every piece of old news, how it is today. Read the pages that
   matter, not only the titles. If a topic gives nothing, note **how** you searched for it: the summary needs it.
4. **Residents**: if the family has already given you screenshots or links, or has already said yes to the public
   groups, look at them now. Otherwise do not stop and wait: finish the round, say in the summary that this rung is
   missing, and ask at the end of your reply.
5. **Save** with `home_add_finding`: `section: "area"`, the topic as the first word («Waste: …»), `kind`,
   `sourceKind` (`web` for what you read, `person` for what the family gives you), `sourceLabel` without names of
   private people, `sourceUrl`, `saidAt`. If something depends on the street number or on an unconfirmed point, write
   it.
6. **The sheet for the viewing**: three or four checks with `home_save_check`: what to look at (`askWho: "us"`) and
   what to ask (`condo`, `neighbors`, `agency`, `municipality`), with `moment` `before_visit` or `visit` if the
   viewing is still to come, `before_offer` if it has passed. No duplicates of the ones already there; if there are
   too many, merge them as the reference says.
7. **The summary of the round**: one `conclusion` finding, `section: "area"`, that begins with «Neighbourhood —
   round of <day>:» and says the rungs covered, the topics with something to know, the ones searched in depth
   without finding anything relevant, the ones barely searched and what you could not read.
8. **Reply in the chat** in a few lines: the two or three things that really matter, each with its source; what you
   could not look at (the groups, a site that would not open), asking whether they have screenshots or links and
   whether they want you to look in the public groups from their browser; what to look at and ask at the viewing;
   the `appLink`
   of the «Da sapere» page. Calmly: a neighbourhood problem is something to go and see, not a reason to drop the
   home.

## One topic only («dig into the waste»), or new material from the family

Read what is already there on that topic, search only for that, save the new things. A screenshot or a link: sum it
up, show what you will save, save after the yes, then look for confirmation in official papers and the press. The
summary of the round is not rewritten: if something important changes, add a new one with today's date.

## `automatica` (nobody at the screen)

For the homes with a viewing scheduled in the coming days (`home_list` with `statuses: ["visit_scheduled"]`) that do
not have the summary of the round yet: rungs 1 and 2 only, no questions in the chat, never the groups. Save, open
the checks, and leave a message in the app (`home_message`) with the two or three things to look at during the
viewing. If the family asked you not to, do not do it.

## Do not

- No names, sentences or photos of private people; nothing about who lives in the area.
- No thefts, assaults or crime news by street: only the official figures of the area.
- No «run-down area», scores or rankings. No conclusions from a single post, nor from a guess of yours («there is
  a school, so…»): that is something to look at during the viewing.
- No joining groups, comments, reactions or messages; no cookies accepted or sign-ins done by you.
- No bursts: few findings, chosen.
