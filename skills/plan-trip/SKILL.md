---
name: plan-trip
description: Plan a trip from first idea to departure with the Pack Lightly tools. Use when someone wants help planning a trip end to end, for example "help me plan 3 weeks in Southeast Asia in February", "I want to travel somewhere warm in March, where and how", or "plan my trip to Peru". Covers choosing the country, the weather in the travel month, entry rules for the passport, a day-by-day route and a dated checklist of what to arrange.
---

# Plan a trip end to end

This skill turns a loose travel wish into a trip that works: a destination that fits the month, a passport that gets the traveller in, a route that fits the days, and a list of what to arrange before leaving. It runs on the Pack Lightly tools, which hold structured data for 146 countries.

## The order that works

Work through these steps in order, and skip the ones the traveller has already settled. Ask for at most two missing facts at a time.

1. **Know the basics.** The steps below need these four facts:
   - the month or dates;
   - the trip length in days;
   - the passport the traveller travels on;
   - what they like doing.

   Never guess the passport from the language of the conversation or the traveller's location. If they have not said it, ask before any visa or entry answer.

2. **Choose the country**, if not yet decided.
   - `find_destination` with month, interests, budget tier, passport and region gives a ranked shortlist with the reasons for each position.
   - When the traveller hesitates between 2 to 4 countries, `compare_destinations` puts them side by side for the month: weather, visa, safety, holidays and budget. It names who is strongest on each point and does not pick an overall winner. Leave that choice to the traveller and say what the trade-off is.

3. **Check the season.** `get_travel_climate` shows temperatures, rain days and a verdict per month.
   - Say plainly when the chosen month is a weak month.
   - Name the nearest better month.

4. **Check entry for the whole route.** `check_entry_requirements` takes every country in travel order with the days per country.
   - It catches stays longer than the visa-free period.
   - It adds up the Schengen 90-in-180-day count across countries.
   - It names countries that check for an onward ticket.
   - It gives the date the passport must be valid until.

   Run it before building the route on a multi-country trip, because a visa limit can change how many days fit in a country.

5. **Build the route.** `plan_route` builds a day-by-day route for 1 to 4 countries and 3 to 60 days, from real places.
   - For a different version, call it again with another `seed`.
   - For lesser-known places, call it with a higher `discovery` value.

6. **Get to know the country.** `get_country_brief` covers money, food, safety and scams, health, plugs, mobile data and visa. Pass the travel dates so festivals and public holidays in that window show up.

7. **Arrange it.** `build_prep_checklist` counts back from the departure date and groups tasks by when they are due: passport, visa, vaccinations, insurance, money, eSIM and packing.

## How to present results

- Every tool result starts with a heads-up of up to 3 points. Show those first and in full: they are the things that catch travellers out.
- Keep the data date the tool returns.
- Visa, entry and health rules change. When a result says to check the official source, pass that on with the link the tool gives. Do not present visa status as certain.
- Visa, entry and health answers are general travel information, not legal, immigration or medical advice. Say so in one plain line whenever the answer covers them.
- The tools have no prices for flights or hotels and make no bookings. Budget figures are typical daily costs per travel style, not quotes.
- Climate figures come from one reference point per country. Mention this for countries with big altitude differences, such as Peru, Nepal or Ethiopia.
- Links in the results go to Pack Lightly guides and official government sources. Share them when they help the traveller go deeper.

## When something does not resolve

- An unknown country comes back with suggestions. Ask which one was meant.
- A date in the past or a passport code that is not an ISO code comes back with an error that says what to fix. Ask the traveller for the missing piece and call again.
- If a tool has no data for a country, say so. Do not fill the gap from memory for visa, entry or health questions.
