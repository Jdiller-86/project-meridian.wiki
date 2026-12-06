## The grid

The map is a grid of square tiles drawn as diamonds. Each tile has eight neighbours: four along the edges and four across the corners.

* **The map wraps east to west.** Walk off the right edge and you appear on the left. It does not wrap north to south.
* **Distance** is counted in steps to any of the eight neighbours, so a diagonal step costs the same as a straight one. A tile two steps away in every direction forms a 5 × 5 square around you. Every range in the game (sight, bow range, loyalty pressure, caravan range) uses this distance.

## Terrain

| Terrain | Food | Prod | Trade | Move cost | Defense | Mounted attack into | Domain |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Grassland** | 2 | 0 | 1 | 1 | 0% | — | land |
| **Plains** | 1 | 1 | 1 | 1 | 0% | +25% | land |
| **Forest** | 1 | 2 | 0 | 2 | +20% | — | land |
| **Hills** | 0 | 2 | 1 | 2 | +25% | — | land |
| **Desert** | 0 | 1 | 1 | 1 | 0% | — | land |
| **Tundra** | 1 | 1 | 0 | 1 | 0% | — | land |
| **Mountains** | 0 | 0 | 0 | Impassable to most units | 0% | — | — |
| **Coast** | 1 | 0 | 2 | 1 | +5% | — | water |
| **Ocean** | 0 | 0 | 1 | 1 | 0% | — | water |

* **Defense** applies to a unit defending on that tile. It counts toward the 50% cap on positional defense (see [Units and Combat](Units-and-Combat#defense-bonuses)).
* **Mounted attack into** applies to Horsemen, Knights and Tanks attacking a unit *on* Plains.

## Rivers

Rivers rise in the hills or the deep interior and run to the sea along the tile grid. A river is drawn across each tile it passes through, and the tile report lists **River**.

* A river doesn't change a tile's yields or movement by itself.
* **Egypt** gets +1 food on every worked River tile (see [Civilizations](Civilizations#egypt)).
* After **Engineering**, a worked River tile with a road gives +1 trade. This includes a city centre on a river.
* Earthworks keep a tile's river.

## Movement

Each unit has a number of movement points per turn. Entering a tile costs its move cost.

| Situation | Cost per tile |
| --- | --- |
| Open land (Grassland, Plains, Desert, Tundra) | 1 |
| Forest or Hills | 2 |
| Road (any land terrain) | ½ |
| Connected railroad, from one rail tile to the next | ⅙ |
| Mountain (Riflemen and Infantry only) | All remaining movement |
| Aircraft, any tile | 1 |
| Coast or Ocean, for a ship | 1 |

* **You can always take one step.** A unit with *any* movement left can enter a tile even if it costs more than it has. After that first step, it can only enter tiles it can pay for in full.
* **Roads** are laid by caravans (see [Trade, Caravans and Railroads](Trade-Caravans-and-Railroads)). A road only speeds travel between two road tiles that are joined in that direction.
* **Railroads** only count when both tiles have track and the track is joined between them. Stepping onto a railway from an ordinary road costs the normal road price.
* **Mountains** are impassable except to Riflemen and Infantry, for whom entering a peak always ends the turn, even along a railroad. Aircraft fly over them.
* **Shorelines.** Before Navigation, land units can only cross water aboard a Galley or Caravel (later a Troopship). After Navigation, a land unit can step onto Coast by itself (it travels in a small boat). Stepping from land to water or water to land always uses the rest of the turn. Ocean always needs a transport.
* **Ships** stay on Coast until **Celestial Navigation**, which opens Ocean to every ship you own.
* **Groups** moving together travel at the pace of their slowest member and can only enter tiles every member can enter.
* **Stacking.** Outside cities, each tile holds one military unit. Civilians (Settlers, Scouts) can share a tile with an escort. Cities can hold any number of units. Moving onto an adjacent friendly military unit that still has moves swaps the two.

There is no zone of control: units can walk past enemies freely.

## Sight

| Unit | Normal ground | On Hills |
| --- | --- | --- |
| Most units | 2 tiles | 3 tiles |
| Scout | 3 | 4 |
| Pathfinder | 4 | 5 |
| Radar Cruiser | 3 | 4 |

* Cities see 2 tiles around them. Every tile inside your borders is always visible.
* Units carried aboard a ship see nothing; the ship sees for them.
* Tiles you have seen stay **explored** on your map, showing terrain, but you only see units and changes on tiles in current sight.
* A peace treaty, friendship, alliance or active resource deal lets each side see the other's city centres. Selling survey charts in [Diplomacy](Diplomacy-and-Espionage) copies your explored map to the buyer.

## Resources

A resource changes the yield of the tile it sits on. Strategic resources only appear (and only add their bonus) once you know their reveal technology.

| Resource | Type | Revealed by | Tile bonus | Found on | Improvement |
| --- | --- | --- | --- | --- | --- |
| **Horses** | Strategic | Horseback Riding | +1 production | Plains, Grassland | Pasture |
| **Iron** | Strategic | Iron Working | +2 production | Hills, Mountains | Mine |
| **Saltpeter** | Strategic | Gunpowder | +1 production, +1 trade | Desert, Hills | Mine |
| **Coal** | Strategic | Steam Power | +2 production | Hills, Forest | Mine |
| **Oil** | Strategic | Combustion | +2 production, +1 trade | Desert, Tundra, Coast | Trading post |
| **Spices** | Luxury | — | +2 trade | Forest, Grassland | Farm |
| **Silk** | Luxury | — | +2 trade | Forest | Trading post |
| **Gems** | Luxury | — | +3 trade | Hills, Mountains | Mine |
| **Wine** | Luxury | — | +1 food, +1 trade | Plains, Hills | Trading post |
| **Dye** | Luxury | — | +2 trade | Grassland, Forest | Trading post |
| **Ivory** | Luxury | — | +1 production, +1 trade | Plains, Desert | Trading post |
| **Wheat** | Bonus | — | +2 food | Grassland, Plains | Farm |
| **Cattle** | Bonus | — | +1 food, +1 production | Grassland, Plains | Pasture |
| **Fish** | Bonus | — | +2 food | Coast | Fishery |
| **Gold Ore** | Bonus | — | +3 trade | Hills, Desert | Mine |
| **Stone** | Bonus | — | +2 production | Hills, Plains | Mine |

* **Bonus** resources only improve their own tile.
* **Strategic** resources let you train certain units (see [Unit Reference](Unit-Reference)).
* **Luxury** resources each raise the happiness cap in *every* city by 1 (one per *type*, so two Silk count once). See [Cities and Growth](Cities-and-Growth#happiness).

How a deposit becomes supply is covered in [Trade, Caravans and Railroads](Trade-Caravans-and-Railroads#resource-supply).

### How many you need

* **Luxury:** one copy of each kind. Each *different* luxury adds +1 to every city's happiness cap, so one more citizen in each city can work a plot. A second copy of the same luxury adds nothing at home.
* **Strategic:** one connected copy lets every city train as many of the units that need it as it likes. Without one, those units can't be trained and queued orders wait.
* Copies beyond the first are **spares**. A matching improvement on a connected deposit can supply a second copy.

### Why trade them

* A supply agreement lasts 15 turns. Selling a spare earns gold or goods from a court that lacks it, improves relations with that court while it runs, and lets you propose an alliance.
* Giving a resource as a gift earns goodwill for 15 turns.
* Buying a luxury you lack raises every city's happiness cap at once.
* Keep one copy of each strategic resource: exporting your last stops your own cities from training the units that need it.

### Reading resources in the game

* Hovering over a resource icon on the map shows what it does and how many copies you have, including spares.
* A gold spark on an icon marks a luxury or strategic resource you don't have yet.
* The **Resources** list at the foot of the City overview shows what you hold, the effect of each, your spares, the luxuries you lack and the units a missing strategic resource blocks.
* The Codex entry for each resource has *How many you need* and *Trading* sections.

## Tile improvements

Each time a city grows, it earns one improvement to build on its land. Improvements add their bonus to the tile and, on a matching luxury or strategic deposit, supply one extra copy.

Improvements improve with later technology, so developed land keeps pace with the eras; the bracketed bonuses add up.

| Improvement | Built on | Bonus | Matching resources | Extra copies |
| --- | --- | --- | --- | --- |
| **Farm** | Grassland, Plains | +1 food (+1 Industrialization, +1 Electricity) | Wheat, Spices | +1 |
| **Woodcutters’ camp** | Forest | +1 production (+1 Railroads) | — | — |
| **Mine** | Hills | +1 production (+1 Railroads, +1 Electricity) | Iron, Coal, Stone, Gold Ore, Gems, Saltpeter | +1 |
| **Fishery** | Coast | +1 food (+1 Industrialization) | Fish | — |
| **Pasture** | Tundra | +1 food (+1 Industrialization) | Cattle, Horses | +1 |
| **Trading post** | Desert | +1 trade (+1 Economics) | Silk, Wine, Dye, Ivory, Oil | +1 |

Where you can build:

* **On a revealed luxury or strategic deposit** anywhere in the city's territory, you can build its matching improvement, even far from the city. The improvement's normal terrain list doesn't matter here: a Mine on a Gems mountain or a Trading post on Oil off the coast is allowed.
* **Anywhere else**, the tile must touch the city centre or an already improved tile of that city, and its terrain must suit an improvement (or carry a matching bonus resource). Mountains, Ocean and tiles with ruins, villages or camps can't be improved.

### Earthworks

After **Industrialization**, a city can pay gold to reshape an owned tile: **Mountain → Hills for 400 gold** or **Hills → Plains for 200 gold**. The improvement on the tile is removed; roads and resource deposits stay. You can't grade a tile with a city, an enemy unit, ruins, a village or a camp on it. Earthworks use their own budget, separate from growth improvements.

## Exploration sites

Ruins, villages and barbarian camps give a one-time reward to the first civilization that enters them.

| Site | Possible rewards |
| --- | --- |
| **Ancient ruins** | 35 gold, 15 science, or a 40% insight |
| **Village** | 25 gold, 12 science, or a 40% insight |
| **Barbarian camp** | 25 gold (after defeating its guards) |

* The reward is drawn at random from the options that make sense right now. Science is only offered if you have a technology available to research; an insight only if there is an available technology without an insight that you haven't already paid for.
* An **insight** takes 40% of the chosen technology's current cost off it, permanently. Each technology can hold only one insight.
* **Mongolia** turns a captured camp into a new city (if no city is within 2 tiles).
