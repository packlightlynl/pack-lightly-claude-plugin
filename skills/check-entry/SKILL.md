---
name: check-entry
description: Check visa and entry rules for a trip on a specific passport, including multi-country routes. Use when someone asks "do I need a visa for Vietnam", "how long can I stay in Thailand", "does my Schengen trip fit the 90 days", "can I do 2 months in Europe on a US passport", "how long must my passport be valid", or wants to know if an itinerary works for their passport.
---

# Check entry rules for a route

Entry questions are where a wrong answer costs the most: a refused boarding, an overstay fine, a missed trip. This skill answers them from data and sends the traveller to the official source for the final word.

## What to ask first

- **The passport.** This is required. Use the two-letter ISO code of the passport country (GB for the United Kingdom, US, NL, DE). Never infer it from the language, the name or the location of the traveller. Someone writing in Dutch can hold a Belgian or a Moroccan passport.
- **The countries in travel order.** List a country twice if the route returns to it.
- **Days per country.** These are needed to check stay limits.
- **Arrival date in the first country.** This is optional. With it, the tool gives the date the passport must be valid until.

## Run the check

Call `check_entry_requirements` with the stops, the passport and, if known, the start date. The result has five parts:

- **Per country:**
  - the visa status and the visa-free stay;
  - whether the planned days fit;
  - the passport validity and blank pages;
  - whether proof of onward travel is commonly checked;
  - the official source or application portal.
- **Schengen:** the days in all Schengen countries added up against the 90-in-180-day limit. EU, EEA and Swiss passports have free movement, so they have no limit.
- **Passport valid until:** the strictest reading of the rules on the route, counted from the day the traveller leaves each country.
- **Heads-up:** the most important problems first, at most three.
- **Notes:** the caveats that apply to this route.

## How to explain the result

- Lead with problems. A stay over the limit, a visa that must be arranged ahead, or an entry ban comes before anything else.
- **For a Schengen overstay**, show the fix in numbers. For example: "Cut 5 days from Spain or Portugal". Another option is to move part of the trip outside the Schengen area, to Morocco, Albania or the UK. Leaving and re-entering does not reset the count.
- **For an e-visa or travel authorisation**, give the official portal link from the result. Warn that look-alike agency sites charge extra fees.
- **For onward-ticket countries**, say that airlines often check at check-in, not only at the border.
- **On passport validity**, airlines often refuse boarding below 6 months left, even where the country itself asks for less.
- **Days already spent in Schengen** in the 180 days before the trip count too. Ask about recent trips to Europe if the total is close to 90.

## Limits to state honestly

- **Not legal or immigration advice.** The result is general travel information, not professional advice about the traveller's own status. Say so in every answer about visas or entry, in one plain line in the traveller's language, for example: "This is general travel information, not legal or immigration advice."
- Visa status is indicative. Rules change, sometimes at short notice. Every answer should point to the official source from the result before the traveller books.
- The data does not cover work, study or long-stay visas, and it does not cover dual nationality cases. Say so and point to the embassy of the destination.
- When the tool has no data for a passport and country, say that plainly. Do not answer from memory.
