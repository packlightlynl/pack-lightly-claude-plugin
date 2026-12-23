# Pack Lightly for Claude

Plan a trip in Claude on structured travel data for 146 countries, instead of on guesses. Pack Lightly answers the questions people ask before a trip:
- where to go in a given month;
- what the weather does;
- whether their passport gets them in;
- how to split the days over a route;
- what to arrange before leaving.

Pack Lightly is an independent, multilingual travel planning site ([pack-lightly.com](https://pack-lightly.com/)). This plugin connects Claude to the same data and planning engine that runs the Pack Lightly tools and trip planner.

> **Not legal or immigration advice.** Visa, entry and health answers are general travel information, not professional advice about your own situation. Confirm the rules for your passport with the official source or the embassy of your destination before you book or travel.

## What you get

**Seven read-only tools** (remote MCP server, no account needed):

| Tool | What it answers |
|---|---|
| `find_destination` | Where to go for a month, travel style, interests, passport and region: a ranked shortlist with the reasons behind each pick |
| `compare_destinations` | 2 to 4 countries side by side for one month: weather, visa, safety, holidays, interests and daily budget, with the strongest country per point |
| `get_travel_climate` | Climate by month: temperatures, rain days, sunshine and a verdict per month, plus holidays and festivals |
| `check_entry_requirements` | Entry rules for a whole route on one passport: visa status and stay limits, Schengen 90-in-180 days, passport validity, onward-ticket checks, official sources |
| `plan_route` | A day-by-day route for 1 to 4 countries and 3 to 60 days, built from real places, with another version on request |
| `get_country_brief` | Money, food, safety and scams, health and vaccines, plugs, mobile data and visa for one country |
| `build_prep_checklist` | A dated checklist that counts back from the departure date: passport, visa, vaccinations, insurance, money, eSIM and packing |

**Four skills** that teach Claude the planning workflow: `plan-trip`, `choose-destination`, `check-entry` and `trip-prep`. They cover:
- which tool fits which question;
- what to ask first (passport, month, days);
- what never to guess.

**Four commands:** `/pack-lightly:plan-trip`, `/pack-lightly:where-to-go`, `/pack-lightly:entry-check` and `/pack-lightly:prep`.

In Claude on the web, desktop and mobile, the tools show interactive cards in the Pack Lightly style. In Claude Code they return compact markdown.

## Example prompts

- Where should I go in February? I like beaches and diving and want to keep it cheap.
- Peru, Bolivia or Ecuador in July? I like hiking and food, and I travel on a British passport.
- I have a US passport. Does this work: 40 days in France, 2 weeks in Morocco, then a month in Spain and 25 days in Portugal?
- Plan a relaxed 10-day route through Portugal with food and old towns.
- What do I need to arrange before flying to Japan on 20 March 2027 for 2 weeks?

## Install

- **Claude (web, desktop, mobile, Cowork):** install Pack Lightly from the directory. Or add a custom connector with the URL `https://mcp.pack-lightly.com/claude/mcp`.
- **Claude Code:**
  ```
  /plugin marketplace add packlightlynl/pack-lightly-claude-plugin
  /plugin install pack-lightly@pack-lightly
  ```

## Data, privacy and limits

**What the tools return**
- The tools only read Pack Lightly's own dataset. They write nothing, need no sign-in and make no bookings.
- Answers contain no advertising. They link only to Pack Lightly guides and official government sources.

**Privacy**
- The passport nationality is only used when you state it. It is never derived from your language or location.
- Pack Lightly does not store conversations or personal data. It keeps anonymous tool counts and short-lived technical logs only.
- Privacy policy: https://pack-lightly.com/privacy-policy/

**Limits**
- Not legal, immigration or medical advice: the answers are general travel information.
- Every answer carries the date its data was last updated. Visa, health and safety rules change: confirm them with the official source linked in the answer before you book.
- Climate figures come from one reference point per country, so highlands, deserts or rainforest can differ.
- Budgets are typical daily costs per travel style, not quotes.

## Support

Questions, bugs or wrong data: info@pack-lightly.com. Documentation: https://pack-lightly.com/claude-plugin/

## License

MIT. See [LICENSE](LICENSE). The Pack Lightly name and logo are trademarks of Pack Lightly and are not covered by the license.
