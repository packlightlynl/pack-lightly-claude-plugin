---
name: choose-destination
description: Help someone decide where and when to travel. Use for questions like "where should I go in February", "somewhere warm and cheap in winter", "Peru or Bolivia in July", "Vietnam or Thailand for food and beaches", "when is the best time to visit Japan", or "is November a good month for Morocco".
---

# Choose where and when to go

Most travel questions start before there is a destination. This skill narrows the world down to a shortlist, compares the finalists honestly, and checks that the month makes sense.

## Pick the right tool

| The traveller says | Tool |
|---|---|
| "Where should I go in March?", "somewhere warm with diving" | `find_destination` |
| "X or Y?", "which of these three" | `compare_destinations` |
| "When is the best time for X?", "is May good for X?" | `get_travel_climate` |

## Shortlist

`find_destination` ranks the 146 countries on four points, weighted:
- weather in the month: 40%;
- interests: 30%;
- visa ease for the passport: 15%;
- budget for the travel style: 15%.

Any filter the traveller did not give is left out, not guessed. Ask for the month and the passport when they matter for the question. Interest keys include beaches, diving_snorkeling, wildlife, volcanoes_hiking, temples_culture, food_drink, nightlife, islands, waterfalls, surfing and wellness_yoga.

Present the top picks with the reasons the tool gives. Then offer to compare two or three of them side by side.

## Compare finalists

`compare_destinations` takes 2 to 4 countries and a month. It returns:
- the weather;
- visa for the passport;
- the safety level;
- holidays and festivals in that month;
- interest coverage;
- the typical daily budget.

It names the strongest country per point and does not crown a winner. Explain the trade-off in one or two sentences. For example: "Peru has the better weather in July, Bolivia is cheaper but colder at night and has a higher safety level". Then let the traveller choose.

## Check the month

`get_travel_climate` shows the month-by-month climate with a verdict:
- If the month is less ideal, say why (rain days, heat, cold) and name the nearest better month.
- Mention holidays and festivals in the month. They can be a reason to go, or a reason to expect closed shops and full transport.

## Keep it honest

- Climate comes from one reference point per country. In countries with highlands, deserts or rainforest, the weather can differ a lot by region.
- Visa status is indicative and general travel information, not legal or immigration advice. For anything beyond a first impression, run the `check-entry` flow.
- Budgets are typical daily costs per travel style, not prices for a specific trip.
