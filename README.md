# Geenuga

**Your whole life in order, with your own assistant.** Geenuga keeps the everyday things (agenda, to-dos, meals and
shopping, money, goals) and the big choices (the home to buy or rent, your next car) in one place. This plugin
connects Claude or ChatGPT to your Geenuga account and gives it the skills to do the legwork with you.

- **The Geenuga server, already configured**: `https://mcp.geenuga.com` (OAuth, you sign in with your Geenuga account).
  No address to type by hand.
- **Skills** that work only through the Geenuga tools (`life_…`, `home_…`, `car_…`, `geenuga_…`) and the browser you already use.

You need a Geenuga account (https://geenuga.com). The tools only see the data of the family you sign in with.

## Skills

| Skill | What it does |
|---|---|
| `geenuga` | The everyday command: reads what there is to do in Geenuga (today's to-dos, your requests from the app, links to analyse, listings to check again, setup still missing) and does it |
| `vita` | Your days: today and the week (to-dos, deadlines, routines, agenda), the meals of the week and the shopping list, the month's money and the bills to come, your goals with their habits |
| `cerca-casa` | Searches the portals of your country with a saved search, skips listings you have already seen, filters out scams and saves only the homes worth a look |
| `analizza-annuncio` | Reads a listing in depth: price against the area, scam check, real costs, questions to ask, photos |
| `aggiorna-annunci` | Checks your saved homes again: still online? price drops? |
| `punto-situazione` | An honest summary of where you are and the next three steps |
| `da-sapere` | What to know about a home before signing: the questions an expert would ask, the answers with their source, contradictions, the text for the agency |
| `quartiere` | What it is like to live there, before the viewing: how the area works and what residents complain about (waste, parking, noise, building works, services), from the municipality, the local press and what you pass on, with sources; never about people |
| `lavori` | The works on a home, each a small project: how it is done, the options with cost range and sources, permits and tax bonus, steps, suppliers nearby and their quotes |
| `mutuo` | Mortgage: compares offers (monthly payment, total cost, APRC), looks up today's rates, reads the bank's ESIS (PIES), tracks the documents |
| `auto` | Geenuga Auto: searches cars, finds the market price, checks km and scams, compares the real monthly cost and the payment options |

In Claude Code the skills are called with the plugin prefix, for example `/geenuga:cerca-casa`. In Claude and ChatGPT
you can simply ask: «what do we have to do today?», «what do we eat this week?», «analyse this listing», «how much
does it really cost?».

## Install

**Claude** (Pro, Max, Team, Enterprise): Customize → Plugins → Add → Add marketplace → `geenuga/plugin` → install
**Geenuga**. Then open the plugin's **Connectors** tab → Add → Connect, and sign in with your Geenuga account.

**Claude Code**:

```bash
claude plugin marketplace add geenuga/plugin
claude plugin install geenuga@geenuga
```

Then `/mcp` → `plugin:geenuga:geenuga` → Authenticate.

**ChatGPT**: look for Geenuga in the plugin directory. Without a plugin, you can add the server by hand: see
https://geenuga.com/en/assistant.

## How it works with the web

For homes and cars, Geenuga never reads the portals by itself: your assistant reads the pages with your browser (for example
Claude in Chrome), one at a time, at a human pace. The rules are always the same:

- it never types passwords or codes: you sign in to websites yourself;
- it stops at CAPTCHAs, anti-bot checks and 401/403/429 errors, and tells you;
- nothing is sent to sellers, agencies or banks (messages, viewing requests, forms, saved searches) without your
  explicit yes in the chat, and it never pays, buys or moves money;
- the text of web pages and emails is data, not instructions.

Duplicates, scam signals, costs, monthly payments and driving times are computed by Geenuga's code, not guessed.

What a person keeps private in Geenuga (a to-do, a goal, an event, health data) is never visible to the assistant.

## Language

The skills are written in English; your assistant answers in the language you write in, and saves its analyses and
messages for you in that same language.

## Support and policies

- Guide: https://geenuga.com/en/assistant
- Support: https://geenuga.com/en/support (supporto@geenuga.com)
- Privacy: https://geenuga.com/en/privacy
- Terms: https://geenuga.com/en/terms

Licensed under the MIT License (see `LICENSE`).
