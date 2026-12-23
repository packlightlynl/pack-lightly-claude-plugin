---
name: trip-prep
description: Prepare for a trip that is already chosen, with a dated checklist and a country briefing. Use when someone asks "what do I need to arrange before Japan", "make me a checklist for my trip", "what should I know before going to Vietnam", "do I need vaccinations for Kenya", or "what plug do they use in Thailand".
---

# Prepare for a trip

The destination is chosen; now the trip needs to happen without surprises. This skill turns the departure date into a schedule of tasks and briefs the traveller on the country.

## The checklist

`build_prep_checklist` needs three things:
- the countries;
- the departure date (today or later);
- the trip length in days.

Add the passport nationality when the traveller has given it, so the visa task is specific. The tool counts back from the departure date and groups tasks by when they are due. The tasks cover:
- passport validity and the visa;
- vaccinations and a travel clinic visit;
- insurance and flights;
- money and an eSIM;
- packing;
- the first 24 hours after landing.

Present it as a timeline, starting with what is already urgent given today's date. If the departure is close and a high-priority task has a window that has passed (a visa or a vaccination series), say so directly and say what can still be done.

For multi-country trips, run `check_entry_requirements` as well. It checks visa limits and Schengen days across the whole route, which a per-country checklist cannot.

## The briefing

`get_country_brief` covers:
- money: cash, cards, ATMs and tipping;
- food and drinks to try;
- safety, common scams and areas with travel advice;
- health: required and recommended vaccines, and malaria;
- plug type and voltage;
- mobile data;
- visa for the passport.

Add these inputs when you have them:
- **the travel dates**, so festivals and public holidays in that window appear;
- **the traveller's home country**, so the plug and driving-side warnings compare against home.

## Health and safety answers

- Vaccination and malaria information is a starting point for a conversation with a travel clinic, not a replacement for it. Say so when health comes up.
- The visa task and the entry check are general travel information, not legal or immigration advice. Say so in one plain line when the checklist covers a visa.
- Safety summaries come from government travel advice. Pass on the official source link the result gives, and the date the data was last updated.
- When a result says to check the official source because the data is over a year old, put that sentence in the answer.
