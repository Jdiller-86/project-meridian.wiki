## Income

The header shows your treasury and, in brackets, your net change per turn.

**Net gold per turn = Σ city gold + interest**

Each city's gold is its trade (after trade bonuses and the difficulty yield bonus) plus your government's gold modifier, minus the upkeep of its buildings. See [Cities and Growth](Cities-and-Growth#city-yields-step-by-step).

### One-off gold

| Source | Amount |
| --- | --- |
| Starting treasury | 25 + difficulty bonus |
| Ancient ruins / village / camp | 35 / 25 / 25 (see [Map and Terrain](Map-and-Terrain#exploration-sites)) |
| Capturing a city | 10 × its population (+50% for Mongolia from the Industrial era) |
| Defeating a Settler | 30 |
| Trade Fair | 72 |
| Foreign caravan returning home | 6 + 3 per tile of distance (the host gets 2 + 1 per tile) |
| Tribute, deals and spy payroll | See [Diplomacy and Espionage](Diplomacy-and-Espionage) |

## Interest

Your treasury earns interest every turn once you qualify.

| Source | Rate | Maximum per turn |
| --- | --- | --- |
| Banking (technology) | 1% of the treasury | 150 gold |
| America (from the start) | 2% of the treasury | 240 gold |

America uses its own 2% rate and 240 cap; Banking doesn't add to it.

## Upkeep and bankruptcy

Most buildings cost 1–3 gold per turn (see [Building Reference](Building-Reference)). Wonders, modules and projects cost nothing to keep.

If paying the turn's upkeep would leave the treasury below zero, the **most expensive building in your empire is sold** (ties go to the smallest city), and the treasury is set to 0. Only one building is sold per turn, so a large deficit can cost you a building every turn until you fix it.

## Spending gold

* **Buy units and rush-buy production** (see [Cities and Growth](Cities-and-Growth#buying)).
* **Upgrade units** (see [Units and Combat](Units-and-Combat#upgrades)).
* **Earthworks:** 400 to turn a Mountain into Hills, 200 to turn Hills into Plains.
* **Railways:** 8 gold per tile of track.
* **Diplomacy:** delegations (10 gold), deals, peace payments.
* **Espionage:** 10 gold per operation.

## Governments

You start with no government. Researching each **civic** offers three governments; you can adopt any one you have unlocked at any time, and switch back and forth freely.

Every government gives each of your cities a flat bonus to one yield and a flat penalty to another, every turn.

| Government | Unlocked by | Per city each turn |
| --- | --- | --- |
| Republic | Code of Laws (Ancient) | +2 gold, −1 production |
| Oligarchy | Code of Laws | +2 production, −1 science |
| Citizens’ Assembly | Code of Laws | +2 science, −1 gold |
| Monarchy | Monarchy (Medieval) | +3 production, −1 gold |
| Merchant League | Monarchy | +3 gold, −1 science |
| Scholastic Council | Monarchy | +3 science, −1 production |
| Democracy | Democracy (Industrial) | +4 science, −1 production |
| Customs Union | Democracy | +4 gold, −1 production |
| Workers’ Council | Democracy | +4 production, −1 science |
| Federal Republic | Radio (Modern) | +5 gold, −1 science |
| Technocracy | Radio | +5 science, −1 gold |
| Planned Economy | Radio | +5 production, −1 gold |

* The science and production modifiers are added before the difficulty yield bonus, so they scale with it. The gold modifier isn't scaled.
* Because the effect is per city, governments are worth more the more cities you have. With 8 cities, Technocracy is +40 science and −8 gold a turn.
* A city's production can't drop below 1, and its science can't drop below 0.

How the AI picks its government is described in [How the AI Thinks](How-the-AI-Thinks#government-and-city-management).
