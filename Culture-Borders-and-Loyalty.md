## Culture

Each city produces culture every turn. It does two jobs: it grows the city's **borders**, and it fills your empire's **Great Person** pool.

**City culture per turn =**

| Source | Culture |
| --- | --- |
| Capital | +1 (+2 for Rome) |
| Each wonder in the city | +1 |
| Temple | +2 |
| Library | +2 |
| Broadcast Tower | +8 |
| Egypt, Industrial era onward | +2 per Temple |
| Egypt, Modern era | ×1.2 (rounded up) on the total |
| Festival of Arts (one-off) | +60 |

A city with none of these produces no culture, and its borders won't grow.

## Borders

A city's **border level** depends on its total culture so far:

| Total culture | Border level |
| --- | --- |
| 0 | 1 |
| 20 | 2 |
| 100 | 3 |
| 300 | 4 |
| 800 | 5 |

A city can claim tiles up to *level* steps away, in a rounded shape (the far corners of the square are cut off).

### Contested tiles

Where two cities' claims overlap, each one pushes with:

**Claim strength = (city's total culture + 10) ÷ (distance² + 1)**

The strongest claim owns the tile. Distance counts heavily, so a city easily holds the ring right next to it, while tiles further out go to whichever city has more culture.

Borders are recalculated at the end of every turn. Overlapping claims between two civilizations also add to a "close borders" tension that lowers opinion (see [Diplomacy and Espionage](Diplomacy-and-Espionage#opinion)).

## Great People

Every point of culture from every city also goes into a single empire-wide pool. When the pool reaches the threshold, a **Great Person** appears automatically and the threshold rises.

**Threshold = 240 + 20 × Great People earned so far** (Greece starts at 180)

| Great Person | Culture needed (most civilizations) | Greece |
| --- | --- | --- |
| 1st | 240 | 180 |
| 2nd | 260 | 200 |
| 3rd | 280 | 220 |
| 5th | 320 | 260 |
| 10th | 420 | 360 |

Each Great Person gives **+1 cultural milestone** toward the Cultural victory. There's no unit to move. America starts the game with one Great Person already earned.

## Cultural milestones

Milestones count toward the [Cultural victory](Victory#cultural). You earn one for:

* each **wonder** you complete (spaceship modules don't count);
* each **Great Person**;
* each city that **flips to you through loyalty**.

## Loyalty

Every non-capital city has a loyalty score from 0 to 100. Capitals are always loyal.

### When a city comes under pressure

A city only loses loyalty if a single rival civilization owns **at least 3 of the 8 tiles** touching it. Allies and civilizations with an active friendship don't exert pressure.

Once that's true, the game compares the culture each side projects onto the city:

**Projected culture = Σ over that civilization's cities within 6 tiles of: city culture × (1 − distance ÷ 7) + 0.25 × population** (the city's own population doesn't count)

Then:

1. **Cultural pressure** = (rival's projected culture − owner's projected culture) × 0.5, rounded up.
2. **Garrison protection** = 3 per combat unit in the city, up to 6.
3. **Pressure** = cultural pressure − garrison protection.
4. **Loss** = the smaller of pressure and 15, minus 3 for a Courthouse, never below 0.

If the loss is above 0, the city loses that much loyalty this turn. Otherwise it **recovers 4 loyalty per turn**, plus whatever the Courthouse protection exceeds the pressure by.

### When a city flips

At **0 loyalty**, the city joins the rival:

* Its loyalty resets to 100 under the new owner.
* The old garrison marches out to the nearest free land tile within 4 steps that isn't the new owner's territory, or is disbanded if there isn't one.
* It loses its production queue, stored production, pinned tiles, pending improvements and caravans.
* The new owner earns +1 cultural milestone.

Conquered cities start at 50 loyalty, so a city you take from a strong culture can slip back quickly.

### Keeping cities loyal

* Station combat units: two defenders cancel 6 points of pressure.
* Build a **Courthouse** in exposed frontier cities: it takes 3 off any loss and speeds recovery.
* Grow culture in nearby cities of your own. Cities within 6 tiles help; the closer, the more.
* Make friends: allies and friends exert no pressure.
