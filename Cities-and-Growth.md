## Founding a city

Move a Settler (or Pioneer) to a land tile and choose **Found City**. The site must be:

* land, not Mountain, Coast or Ocean;
* unclaimed or inside your own borders;
* at least **3 steps** from every other city (a city 2 steps away blocks it).

### Suggested city sites

While one of your Settlers is selected, up to three pennants mark good city sites within reach (the best has a red pennant). Hover a pennant to read why it was chosen:

* how many plots can feed a citizen (2+ food), the main thing that lets a city grow;
* a river through the site, or coast for a Harbor and ships;
* a luxury or strategic resource you don't have yet, and what it does (for example *first Silk: +1 happiness cap in every city*);
* other resources in reach, land shared with nearby cities, plots still unexplored, and hostile units or camps nearby;
* how far away it is.

The pennants use only what you have explored, and they are the same reckoning the computer courts use to choose their own sites. They are suggestions: any legal tile can still be settled. Turn them off under **Settings → Map → City site suggestions**.

The first city you found is your capital. A new city starts at population 1 with 100 loyalty. Founding removes any improvement on the tile.

Training a Settler needs a city of **at least 2 population** and takes one population when the Settler is completed (or bought). America builds Settlers 50% faster.

## The city's land

A city owns the tiles its culture claims (see [Culture, Borders and Loyalty](Culture-Borders-and-Loyalty#borders)). The city centre is always worked for free. Each citizen can work one more owned tile, up to the city's happiness cap.

### The city centre

The centre yields its terrain's food, production and trade, but never less than **2 food, 1 production and 1 trade**.

### Choosing which tiles to work

The city governor fills worked tiles in this order:

1. Tiles you have **pinned** in the Citizens ledger.
2. **Improved** tiles.
3. Everything else, best score first.

The score depends on the city's **focus**:

| Focus | Tile score |
| --- | --- |
| Balanced | food × 1.4 + production × 1.3 + trade |
| Food | food + production + trade + 2 × food |
| Production | food + production + trade + 2 × production |
| Trade | food + production + trade + 2 × trade |

## Happiness

The happiness cap is how many citizens can work tiles.

**Happiness cap = 3 + luxury types you have + building happiness − war weariness** (never below 1)

* **Luxuries:** +1 for each *different* luxury your empire has access to, whether from your own deposits or an import. A second copy of the same luxury adds nothing.
* **Buildings:** Temple +2, Aqueduct +2, Hospital +4.
* **War weariness:** −1 for each war that is wearing on your people, up to −2. A war you declared counts at once. A war declared on you only counts after it has lasted 12 turns.

Citizens above the cap don't work tiles, but they aren't wasted: each idle citizen still produces **½ science** (see below).

## City yields step by step

Every turn a city produces food, production, trade (which becomes gold), science and culture.

**1. Tile yields.** Each worked tile gives its terrain yields, plus:

* its resource bonus (strategic resources only once revealed);
* building tile bonuses (Granary +1 food on Grassland and Plains; Harbor +1 food and +1 trade on Coast; Market +1 trade on Plains, Grassland and Coast);
* civilization bonuses (see [Civilizations](Civilizations));
* the improvement's bonus.

**2. Totals.** Add up the city centre and every worked tile.

**3. Food.** Net food = total food − 2 × population.

**4. Trade.** Trade × (1 + trade bonuses). Market +50%, Bank +100%, and +100% in the city that holds Adam Smith's Trading Company.

**5. Production.** Production × (1 + production bonuses), rounded down. Factory +50%, Power Plant +50%, Nuclear Plant +100% (a Nuclear Plant cancels the Power Plant's bonus). Then add the government modifier and any difficulty flat bonus, then multiply by the difficulty yield bonus. A city always makes at least 1 production.

**6. Science.**

* Base = working citizens + ½ × idle citizens (rounded down) + 2 in the capital + building science (Library +2, University +4, Research Lab +6).
* × (1 + science bonuses): Library +50%, University +100%, Research Lab +50%.
* Then add the government modifier and difficulty flat bonus, then multiply by the difficulty yield bonus.

**7. Gold.** Trade × difficulty yield bonus (rounded down) + government modifier − building upkeep.

**8. Culture.** See [Culture, Borders and Loyalty](Culture-Borders-and-Loyalty#culture).

> **Bonuses add, then multiply.** A city with a Library and a University gets +150% science, not ×1.5 × 2. Get a big base first (population, flat science) before stacking multipliers.

## Growth

Net food goes into the city's food store. When the store reaches the threshold, the city grows by one and earns one tile improvement to build.

**Food to grow = 16 + 6 × population + ½ × population²** (rounded down)

| Population | Food to grow | Grows to |
| --- | --- | --- |
| 1 | 22 | 2 |
| 2 | 30 | 3 |
| 3 | 38 | 4 |
| 4 | 48 | 5 |
| 5 | 58 | 6 |
| 6 | 70 | 7 |
| 7 | 82 | 8 |
| 8 | 96 | 9 |
| 9 | 110 | 10 |
| 10 | 126 | 11 |
| 12 | 160 | 13 |
| 15 | 218 | 16 |
| 20 | 336 | 21 |

* After growing, the store empties. A **Granary** keeps half of the threshold, so the next step starts half full.
* A finished domestic **caravan** delivers food straight into its home city's store.

### Starvation

A deficit drains the store first. If the store is empty and the city is still short of food, it counts a turn of famine. After **5 famine turns in a row**, the city loses a citizen and the count resets. Any turn with a surplus or break-even clears the count. A city never starves below population 1.

## Production

A city works on the first order in its queue. Production builds up each turn; when it reaches the cost, the order completes and the next one starts.

* **Overflow.** Extra production carries into the next order, up to half the finished order's cost.
* **Waiting orders.** If an order is temporarily blocked (a strategic resource cut off, a Settler in a 1-population city, a ship with nowhere to launch), the city keeps saving production toward it, up to its full cost.
* **Lost orders.** An order that can never be built (a wonder another civilization finished, a building whose requirement is gone) leaves the queue. Its production stays with the city for the next order.
* **Wonders** are unique in the world. Spaceship modules and the Apollo Program are unique per civilization. You can't queue the same wonder in two of your cities.
* **Ships** need a city next to water they can enter.

### Buying

You can spend gold instead of waiting.

**Rush-buy price = remaining production × 3.5**, rounded up. If the order has **no** production yet, add 25%.

| Order cost | Already built | Price |
| --- | --- | --- |
| 40 | 0 | 40 × 3.5 × 1.25 = **175** |
| 40 | 1 | 39 × 3.5 = **137** |
| 40 | 20 | 20 × 3.5 = **70** |

* **Buy** a unit from the build list: it appears immediately, the city keeps its queue, and the price is the "nothing built yet" price.
* **Rush-Buy** finishes the current order. Let the city put one turn of work in first to avoid the 25% surcharge.
* Wonders, spaceship modules and city programs (Symposium, Trade Fair, Festival) can't be bought.
* In the Modern era America pays 25% less to buy units.

### Captured and flipped cities

A city that changes hands loses its whole queue and stored production, pinned tiles, unbuilt improvements and caravans. See [Units and Combat](Units-and-Combat#capturing-a-city) and [Culture, Borders and Loyalty](Culture-Borders-and-Loyalty#loyalty).

## City programs

Three repeatable projects turn production into another yield. Each needs a host building and then rests.

| Program | Venue | Cost | Reward | Rest |
| --- | --- | --- | --- | --- |
| Scholars’ Symposium | Library | 24 | +36 science toward research | 3 turns |
| Trade Fair | Market | 28 | +72 gold | 3 turns |
| Festival of Arts | Temple | 26 | +45 culture in the city and the Great Person pool | 6 turns |
