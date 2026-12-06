Full unit statistics are in the [Unit Reference](Unit-Reference). This page explains how those numbers decide a battle.

## Health

Every unit has **6 HP**. An Army has **10 HP**. Health matters as much as strength: a battle is fought one hit point at a time.

## How a battle works

When a unit attacks a tile, the strongest defender on that tile fights. Each side's **effective strength** is worked out (below). Then the battle runs in rounds:

1. Each round, the attacker wins it with probability **A ÷ (A + D)**, where A and D are the effective strengths.
2. The loser of the round loses **1 HP**.
3. Rounds continue until one side reaches 0 HP.

The odds shown in the combat forecast are the exact probability of winning this whole series, not a single roll. That's why a slightly weaker but healthier unit can still be favoured.

| Attacker HP | Defender HP | Round odds | Chance to win the battle |
| --- | --- | --- | --- |
| 6 | 6 | 50% | 50% |
| 6 | 6 | 60% | about 75% |
| 6 | 3 | 50% | about 85% |
| 3 | 6 | 60% | about 32% |
| 10 (Army) | 6 | 50% | about 85% |

**After the battle:**

* If the attacker wins and nothing else defends the tile, it moves in. If it's a city, it is captured (see below). Aircraft never move in, so they can't capture.
* If the attacker loses, it is destroyed. The defender keeps whatever damage it took.
* The winner earns a combat win toward promotion.
* The attack ends the unit's movement for the turn (a Tank has two attacks: the first costs 1 movement point, the second ends its turn). Attacking also ends fortification.

### Choosing the defender

Combat units defend before civilians. Among them, the one with the highest effective strength against *this* attacker defends first; ties go to the healthiest.

### Withdrawal

Horsemen and Knights attacking a **non-mounted** defender withdraw instead of dying: if the attacker falls to 1 HP while the defender still has 2 or more, the battle stops and both keep their damage. Tanks don't withdraw.

### Civilians

Attacking a tile with only a Settler on it always succeeds. The Settler is destroyed and you collect **30 gold**. Settlers can't be captured.

## Effective strength

**Effective strength = base × Army multiplier × (1 + sum of modifiers)**, never below 0.5.

* **Base** is the unit's attack when attacking and its defense when defending, plus any flat civilization bonus (Rome, Mongolia, Greece, England).
* **Army multiplier** is ×2 for an Army.
* **Modifiers** are percentages, added together:

| Modifier | Who | Amount |
| --- | --- | --- |
| Difficulty | Whichever side the difficulty favours | +5% to +20% |
| Veteran / Elite | Either side | +25% / +50% |
| Mounted on open ground | Horseman, Knight or Tank attacking a unit on Plains | +25% |
| Siege | Catapult attacking a walled city | +50% (+25% if unwalled) |
| Siege | Cannon or Artillery attacking any city | +50% |
| Coastal bombardment | Attacker, when your Cruisers are in water next to the target | +25% per Cruiser, up to +50% |
| Position | Defender | Terrain + Fortify + Archer garrison, **capped at +50%** |
| Palace | Defender in its capital | +15% (on top of the cap) |
| Defensive building | Defender in the city; only the strongest building that holds against the attacker counts | City Walls +50% (not against gunpowder units), Bastion +75% (land and sea), Air Defense +100% (Aircraft only); on top of the cap |

### Defense bonuses

Position bonuses share a **50% cap**. They're added in this order until the cap is reached:

| Bonus | Amount |
| --- | --- |
| Terrain | Forest +20%, Hills +25%, Coast +5% |
| Fortified | +25% |
| Archer stationed in its own city | +10% |

The **Palace** (+15%) and **City Walls** (+50%) are added on top of the cap. Musketmen, Cannon, Riflemen, Infantry, Tanks, Artillery and Aircraft **ignore City Walls**; the Palace still counts against them.

Best case for a defender: a fortified unit on Hills in a walled capital gets +50% (cap) + 15% + 50% = **+115%**.

## City militia and camp guards

Cities and barbarian camps defend themselves even when empty.

| Site | Strength | HP |
| --- | --- | --- |
| City militia | 2 / 3.5 / 5.5 / 8 by the owner's era | 4 |
| Camp guards | 1 | 2 |

* Units stationed on the tile fight first. The militia or guards only fight once no units are left.
* The militia uses the same position bonuses as a unit: terrain, the Palace and City Walls (but not Fortify).
* Damage to the militia persists. It recovers **1 HP at the end of its owner's turn**, unless an enemy combat unit is adjacent. Keep a unit next to a city to hold the siege.
* To capture a city, a land unit must defeat the last defender and move in. Ranged attacks can wear the militia down but can't take the city.

## Ranged attacks

Archers (range 2, 2 damage) and Artillery (range 2, 3 damage) can **Shoot** a visible enemy up to 2 tiles away, including diagonals.

* The shot hits with the same A ÷ (A + D) chance as a combat round, and a hit removes the full damage (or whatever HP is left).
* The shooter takes no damage back and doesn't move. It spends its attack even on a miss.
* A shot that kills a unit counts as a win.
* You can't shoot from aboard a ship or from a boat on the coast.

Catapults and Cannon are not ranged: they attack in melee like other units.

## Capturing a city

When a land unit defeats a city's last defender (or attacks an undefended city with its militia at 0 HP), it takes the city:

* You gain **10 gold × population** (Mongolia +50% from the Industrial era).
* The city keeps its population and buildings, but loses its production queue, stored production, pinned tiles, pending improvements and caravans.
* Its loyalty starts at **50**.
* If it was its owner's capital, the palace moves to their largest remaining city. If it was an **original** capital, it counts toward Domination for you.
* If the old owner had a spaceship in flight and this was their original capital, the launch is destroyed and every module is lost.
* Third parties who have met you and aren't at war with the victim think less of you (−2 opinion for 15 turns).

Taking a civilization's last city eliminates it and removes all its units.

Barbarians don't capture cities: they sack them (see [Barbarians](Barbarians)).

## Promotions

| Rank | Wins needed | Bonus |
| --- | --- | --- |
| Veteran | 2 | +25% strength |
| Elite | 5 | +50% strength |

A win is any victory in battle (including a killing shot). Upgrades keep the rank.

## Armies

Three identical combat units (same type, none already an Army) on the same tile, or within one tile of each other in the field, can **Form Army** on the selected unit's tile.

* An Army has ×2 strength and 10 HP.
* Its health is the three units' combined health share: three units at full health make a full-health Army.
* Its rank is the **average of the three ranks, rounded down**: two Veterans and one green unit make a green Army.
* It keeps the lowest movement left of the three.
* Outside a city, the tile must have no other friendly military unit. Armies can't form on an enemy or camp tile.
* An Army costs 2.5 times as much to upgrade, and counts double for war score when destroyed.

## Healing

A unit heals at the start of your next turn if this turn it **didn't move**, was **fortified**, or was **resting**.

**HP healed = location rate × max HP** (rounded, at least 1), +1 if resting.

| Location | Rate | Unit (6 HP) | Army (10 HP) |
| --- | --- | --- | --- |
| Your city | 50% | 3 | 5 |
| Your territory | 25% | 2 | 3 |
| Elsewhere | 15% | 1 | 2 |

* **Rest** adds +1 HP per turn and keeps the unit out of the ready rotation until it's healed or you wake it.
* **Fortify** spends the unit's remaining movement for +25% defense (within the position cap). Fortified units also heal.

## Upgrades

Once you research a unit's successor, you can pay gold to upgrade existing units.

**Price = (new cost − old cost) × 2 + 15**, rounded up, × 2.5 for an Army.

The unit must be in your territory, awake, not on a ship or boat, and have movement left. You need any strategic resource the new unit requires. A ship with too much cargo for its new type must unload first. The unit keeps its health and rank, and spends its remaining movement. Every unit's full upgrade path is in the [Unit Reference](Unit-Reference#upgrade-prices).

## War score

During a war, each side earns points the enemy court weighs in [peace talks](Diplomacy-and-Espionage#peace):

| Event | Points |
| --- | --- |
| Destroy a unit | 1 |
| Destroy an Army | 2 |
| Capture a city | 5 |
| Capture an original capital | 8 |

Fights with barbarians don't count.
