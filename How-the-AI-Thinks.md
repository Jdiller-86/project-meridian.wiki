The computer players run the same rules you do. Every action they take is an ordinary game command, just like your clicks. This page explains how they decide what to do, so you can predict them and use that against them.

The short version: each computer civilization picks a **victory path**, shapes its research, government and building around that path, judges every neighbour for a possible **war**, and runs its armies with a set of tactical rules.

## Fair play

* **Difficulty doesn't change how the AI thinks.** It changes the AI's economy (see [Starting a Campaign](Starting-a-Campaign#difficulty)), not its decisions.
* **The AI respects fog of war for troops.** Every AI decision is made from its own view: your units exist for it only where its sight reaches, so troops hidden in the fog don't change its plans. It judges your army from the troops it has seen plus a likely garrison for each of your cities it has charted. A hidden unit can still block its moves, just as one can block yours. It does know the terrain of the whole map, and when it looks for culture opportunities near its cities it checks the current owner of tiles it has explored, even ones it can't see right now.
* **Ties are random but repeatable.** When two options score the same, the AI picks one with the game's seeded random number generator. The same seed and the same moves give the same game.

## A computer turn, in order

1. **Pick a victory path** (below), then choose a **government**.
2. **Launch the spaceship** if it can.
3. **Choose research** toward its path.
4. **Send one spy**, if one is ready.
5. **Diplomacy** with each civilization it knows: alliances, war, peace, tribute, delegations, friendship, trade.
6. **Manage every city**: production, focus, rush-buys, caravans, railways.
7. **Upgrade units**.
8. **Move the military**: operations, then each unit's tactics.
9. **End the turn.**

## Temperament

Each computer civilization gets a hidden **temperament** at the start of the game. It's seeded from the map seed and the civilization, so the same game always produces the same temperaments, but Rome in one game won't behave exactly like Rome in the next.

| Trait | Range | Effect |
| --- | --- | --- |
| Boldness | −1.5 to +1.5 | Added straight to its war desire against everyone. |
| Lean toward each victory path | −0.12 to +0.12 each | Added to that path's score when it chooses a plan. |

On top of that, its civilization's **personality** (see [Civilizations](Civilizations)) scales how much it values soldiers, Settlers and buildings.

## Choosing a victory path

Every turn, the AI scores the four paths from 0 upward and follows the best. The score starts with **how close it already is**:

| Path | Closeness is based on |
| --- | --- |
| Domination | Progress toward the original capitals domination needs, plus a little for out-muscling its rivals |
| Spaceflight | Progress toward Space Flight, the Apollo Program and modules |
| Economic | Treasury against 11,000 gold, Economics, Banking |
| Cultural | Milestones against 15, Democracy, the United Nations |

Then it adds:

| Modifier | Effect |
| --- | --- |
| Style affinity | +0.16 to one path: Aggressive → Domination, Scholar → Spaceflight, Builder → Cultural, Maritime or Expansionist → Economic. An Aggressive court that holds at most one foreign capital by the Industrial era has stalled and loses this bonus, so its other strengths can pick a path. |
| Temperament lean | ±0.12 per path |
| Infrastructure in place | +0.02 per building, up to +0.12: Library/University/Research Lab for Spaceflight, Temple/Library/Broadcast Tower for Cultural, Market/Bank/Harbor for Economic |
| No neighbour within 7 tiles | Domination −0.08, Spaceflight +0.03, Economic +0.02 |
| 3 or more neighbours | Domination +0.06 |
| Strategic resources | +0.02 each to Domination, up to +0.06 |
| Luxury resources | Cultural +0.01 each (up to +0.04), Economic +0.01 each (up to +0.03) |
| Mostly coastal empire (over half its cities) | Economic +0.04 |
| Wars, and a rival close to winning a path | Shift weight toward military paths, or toward protecting its own engine |

**Commitment:** once it has picked a path, it switches only when another path beats the current one by **more than 0.12**. Plans change slowly, so a civilization's early direction is a good guide to its late game.

### What each plan changes

| | Domination | Spaceflight | Economic | Cultural |
| --- | --- | --- | --- | --- |
| Research goal | Bronze Working → Iron Working → Mathematics → Horseback Riding → Chivalry → Gunpowder → Rifling → Combustion → Mass Production | Space Flight | Currency → Banking → Economics → Industrialization → Railroads | Democracy → Radio |
| War | +2 war desire | −3 war desire | −3 war desire | −3 war desire |
| Wonders it rushes | — | Apollo Program, modules | World Bank | United Nations, other wonders |

**Research choice:** it takes the cheapest available technology on the path to its goal. If none is available, it takes the cheapest available technology overall.

## Government and city management

### Government

From the Medieval era on, the AI adopts the newest unlocked government whose perk suits the victory path it is pursuing. Before that, or if none is open, it adopts the latest government that suits its style:

| Style | Government focus |
| --- | --- |
| Expansionist, Maritime | Gold |
| Aggressive, Builder | Production |
| Scholar | Science |

See [Gold and Governments](Gold-and-Governments#governments).

Like a player, it must wait out the reform period before changing again within the same era.

### City focus

| Situation | Focus |
| --- | --- |
| Building a wonder or project, or under threat | Production |
| Population 1 | Food |
| Medieval era or later, population 3+, and an Expansionist or Maritime leader or less than 50 gold | Trade |
| Otherwise | Balanced |

### What a city builds

Each option gets a score, and the city builds the highest.

* **Emergency defender:** if the **threat** near a city (enemy strength within 4 tiles; enemy ships within 2 tiles of a coastal city) outweighs its garrison, it **buys** its best defender at once.
* **Settlers:** up to (3 for Expansionist leaders, 2 for others) + era Settlers at a time, scored by how many good city sites remain. A Settler heads for the best site it knows within 12 tiles: food-rich land first, then a river and any luxury or strategic resource the court lacks, the same survey that places your suggested-site pennants (see [Cities and Growth](Cities-and-Growth#suggested-city-sites)).
* **Buildings** each have a base value scaled by the infrastructure weight and the plan. It's careful with buildings whose upkeep it can't afford.
* **Wonders:**

| Wonder | Score |
| --- | --- |
| Spaceship modules | 60 |
| World Bank | 55 |
| United Nations (once it has 10+ milestones) | 55 |
| Apollo Program | 50 |
| Other wonders | 24 on a Cultural plan, 5 otherwise |

* **Programs** (such as Festival of Arts) only as a finishing push toward its victory. Every city with the venue can run its own program at the same time.
* **Earthworks** if the city has 2 or fewer adjacent land tiles.
* **Caravans**, preferring foreign destinations. It commissions a **railway** when it has at least twice the quote in gold.
* **Improvements** prefer a second copy of a resource it already has, so it has spares to trade.

### Spending gold

* **Rush-buys** a building already in progress when it has the price plus 50 gold to spare.
* **Saving for the World Bank:** on an Economic plan, with Economics known and between 20% and 100% of 11,000 gold, it stops spending on extras and won't pay out gold in trades.

## Diplomacy

For each civilization it knows, the AI runs through these checks:

| Action | When |
| --- | --- |
| **Cancel an alliance** | Its opinion of the ally turns negative, or the ally pulls ahead toward victory. |
| **Declare war** | It has 3+ combat units and war desire ≥ 10 (9 against a leader close to winning). Aggressive leaders, or anyone with desire ≥ 14, declare at once. Others **denounce first** and declare 3 turns later. |
| **Seek peace** | It's at war and its own peace assessment says yes (see [Diplomacy and Espionage](Diplomacy-and-Espionage#peace)). If its desire for peace is 3+ and it can afford the price, it pays for peace itself. |
| **Demand tribute** | Aggressive leader or Domination plan, turn 25+, opinion ≤ 1, war desire within 4 of declaring, at least twice your strength (judged from the troops you have seen), and a demand of at least 20 gold. |
| **Send a delegation** | Opinion > 0 and at least 35 gold. |
| **Propose an alliance** | Opinion ≥ 3. |
| **Declare friendship** | Opinion ≥ 4 and delegations in both capitals. |
| **Offer a resource trade** | Every 15 turns (turns 1, 16, 31, ...). |

**A warning sign:** if a non-Aggressive civilization denounces you, it may already be past its war threshold. Expect a declaration in about 3 turns.

### War desire

War desire is a score the AI keeps for each rival. **It declares war at 10.**

| Factor | Effect |
| --- | --- |
| Military balance | (its strength ÷ yours − 1.25) × 4, from −8 to +6 |
| Distance between your two nearest cities | ≤ 6 tiles +2 · ≤ 10 +0.5 · ≤ 16 −1.5 · further −4 |
| Opinion | −0.6 × opinion, from −6 to +6 |
| Cities you took from it | +3 each |
| You're close to winning | +3 |
| You're already fighting someone else | +1.5 |
| Each other war it's fighting | −4 |
| Spoils (your cities, wonders and resources it wants) | Up to +3 |
| Temperament | (military weight − 1) × 5, +1.5 for an Aggressive style, plus boldness |
| Victory plan | Domination +2; other plans −3 |
| Early game | −10 before turn 30, fading to 0 by turn 70 |

**How to stay safe:**

* Keep a real army. The military balance term is the biggest single factor.
* Avoid settling right next to a warlike neighbour.
* Build good opinion with delegations, gifts and friendship.
* Don't look like you're about to win, unless you're ready for everyone to turn on you.
* If it's already fighting someone else, it's much less likely to start a second war.

### Ganging up on a leader

An AI judges a rival's net worth and cultural milestones only through its own delegation at that court or an alliance, as a player would. Spaceships, the World Bank under construction and an Apollo Program it has seen are public.

Once it sees a civilization close to winning (see [Victory](Victory#rivals-react-to-a-leader)), every AI:

* likes it 3 points less;
* won't ally with it, and drops any alliance it has with it;
* needs 1 less war desire to declare on it, and gets +3 war desire against it;
* sends operations at its key cities: the capital while a spaceship is in flight, the Apollo Program, the United Nations, the World Bank;
* is less willing to make peace with it (−4 peace desire);
* aims spies at its treasury when it's close to an Economic win (below).

### Espionage

Once per spy cooldown, the AI picks the best mission:

| Mission | Score |
| --- | --- |
| Payroll against a rival holding 65%+ of 11,000 gold | +100: it always tries to drain a nearly rich rival |
| Sabotage against an enemy at war | +25 |
| Research | +15 |

## Military operations

Instead of sending units one by one, the AI plans **operations** against a target city.

### Choosing a target

| Factor | Score |
| --- | --- |
| City with the launch pad (spaceship in flight) | +80 |
| Original capital | +35 on a Domination plan, +15 otherwise |
| City with a threatening wonder (Apollo, UN, World Bank) | +35 |
| Owner is at war with it | +12 |
| Distance | −1.5 per tile |
| Garrison | −2 per defender |
| Needs a sea crossing | −8 |

It can plan against a civilization it's **still at peace with**: after turn 14, if its war desire is within 2 of the threshold (within 4 against a leader) and its strength is at least 0.9 times yours. That is how a surprise war starts: troops gather first, then war is declared.

### Phases

1. **Staging:** units gather near the target. Staging ends when 3 units are within 3 tiles, when war breaks out, or after 6 turns with at least 2 units.
2. **Attacking:** units move in and attack under the tactical rules below.
3. **Abandoning:** an operation that hasn't succeeded within 25 turns is dropped.

**A warning sign:** several units massing within a few tiles of your border while at peace.

## Tactics

### Unit order

Each turn the AI builds a **threat map** (how much enemy damage could reach each tile) and moves units in this order:

1. aircraft;
2. ranged and siege units;
3. ships;
4. melee units;
5. transports;
6. civilians.

So ranged units shoot first and melee units finish the job.

### When to attack

* **Ranged shots are always taken** when a target is in range.
* A melee attack happens when the chance to win is at least **62%** (**50%** for Aggressive leaders), or 10 points lower when siege units support it. See [Units and Combat](Units-and-Combat) for how win chance is worked out.

**Target priority:**

| Target | Priority |
| --- | --- |
| An exploration site or empty city | 5 |
| A Settler or siege unit | 4 |
| A wounded Army | 3 |
| Anything else | 2 |

It adds a bonus for wounded targets.

### Retreat and rest

* A unit **retreats** to safety at **40% health or less** (55% for veterans, which it values more).
* A unit **rests** to heal at 50% health or less when no enemy is within 2 tiles.

### Other habits

* **City guards** stay home. Each city keeps its defenders, more when threatened.
* **Armies:** when 3 units of the same type are within 2 tiles of each other, it merges them into an Army.
* **Escorts:** Settlers travel with a guard where there's danger.
* **Naval:** transports carry troops for sea invasions; cruisers stay near the coast for support.
* **Spacing:** ranged units step back out of melee reach after firing.

### Exploring

Scouts and spare units pick the tile with the best exploration score:

| Feature | Score |
| --- | --- |
| A tile with a strategic resource | +12 |
| A ruin or village | +10 |
| Moving away from home | +5 |
| Each unseen tile it would reveal | +1 |
| Water | −8 |

## Barbarians

Barbarians use a much simpler rulebook (see [Barbarians](Barbarians)): attack an adjacent visible enemy, weakest first; otherwise move toward the nearest enemy, without going more than 3 tiles from the camp.
