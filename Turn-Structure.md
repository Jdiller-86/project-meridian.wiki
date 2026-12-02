Civilizations take turns one after another, in a fixed order. A **turn number** goes up once every civilization (and the barbarians) has played.

During your turn you give orders: move units, attack, set production, choose research, trade. Each order is applied immediately. When you press **End Turn**, your empire is updated in the order below.

## What happens at End Turn

1. **Barbarians stir.** (Only on the barbarians' own turn.) New camps may appear and camps may send out raiders. See [Barbarians](Barbarians).
2. **Gold.** Every city's gold is added to the treasury, along with any interest. Building upkeep is already subtracted from each city's gold. See [Gold and Governments](Gold-and-Governments).
3. **Bankruptcy.** If the treasury is now below zero, your most expensive building is sold (one per turn) and the treasury is set back to 0.
4. **Research.** Your empire's science is added to the current discovery. If you have no discovery chosen, the science is saved for later. When the total reaches the cost, you learn the technology and the surplus carries over. See [Research and Eras](Research-and-Eras).
5. **Each city, in turn:**
   * Caravans advance along their routes and may return home with food or gold.
   * Food surplus fills the growth meter (or a deficit drains it). The city may grow or, after a sustained famine, starve.
   * Production is added to the current order. The order may complete.
   * The city's culture is added to its total and to your Great Person pool.
6. **Great People.** If the empire's culture pool has passed the threshold, a Great Person appears (+1 cultural milestone).
7. **Borders and loyalty.** Borders are redrawn from every city's culture. Your non-capital cities gain or lose loyalty, and a city at 0 loyalty can flip to a rival. Trade routes that now cross a war zone are cancelled.
8. **Units refresh.** Every unit regains full movement and attacks. Units that did not move this turn (or were fortified or resting) heal.
9. **Victory.** Victory milestones are recorded and every victory condition is checked for you.
10. **Next civilization.** Play passes to the next living civilization. Everyone's line of sight is recalculated and new contacts are made.

Two things also happen at the end of a turn but belong to the *other* side: a besieged city's militia or a camp's guards recover 1 HP at the end of their owner's turn, unless an enemy combat unit is adjacent.

### Why the order matters

* **Gold is counted before research and production.** A building finishing this turn does not cost upkeep until next turn; a building sold for bankruptcy stops costing upkeep straight away.
* **Research happens before cities produce.** A technology learned this turn can make a queued unit obsolete before that city's production runs, so the city builds the replacement instead.
* **Victory is checked at the end of your own turn.** Holding the last capital at the start of a rival's turn is not enough; you need to still hold it when you end yours.

## Randomness and determinism

All randomness comes from a single seeded random number generator stored in the save file. Battles, rewards from villages and ruins, barbarian camp sites and the AI's tie-breaks all draw from it in order. Loading a save and giving the same orders always produces the same result. The AI's per-match personality (see [How the AI Thinks](How-the-AI-Thinks#temperament)) is derived from the map seed, so it also stays the same when you reload.

Rerolling a battle by reloading does not work unless you change something first, because the next number from the generator is fixed.
