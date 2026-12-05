## Contact

You meet a civilization when one of its units, cities or territory tiles comes into your sight. Most diplomacy needs contact. Barbarians are always at war with everyone and can't be talked to.

Between any two civilizations, relations are **peace**, **war** or **alliance**. Several timed agreements sit on top of that:

| Agreement | Lasts | Effect |
| --- | --- | --- |
| Truce (after a peace treaty) | 10 turns | Can't be broken without consequences. |
| Friendship | 15 turns | +3 opinion each way; no war between you; no loyalty pressure; protects against spies. |
| Denunciation | 15 turns | −4 opinion; blocks delegations, friendship and alliance. |
| Resource deal | 15 turns | Supplies a resource; +2 opinion while active. |
| Delegation | Until war | +2 opinion at the court that receives it. The sender can read the receiver's treasury and cultural milestones. |

A peace treaty, friendship, alliance or active resource deal lets both sides see each other's city centres.

## Opinion

Each court keeps an opinion score of every civilization it knows. You can open **Relationship** in Diplomacy to see every term. The score is the sum of:

| Factor | Value |
| --- | --- |
| Base personality | Rome 0, Egypt +1, Greece +1, Mongolia −1, England +1, America +2 |
| Close borders | −1 for every 4 tiles where both of you claim land |
| Active trade deal | +2 |
| Recent gift (within 15 turns) | +2 |
| Their delegation in residence | +2 |
| Declared friendship | +3 |
| Peace treaty, alliance or a shared enemy | +2 |
| Denounced | −4 |
| Caught your spy (10 turns) | −3 |
| Your army is less than half the size of theirs | −2 (they don't respect weakness) |
| You're close to winning | −3 |
| Past war | −4, fading by 1 every 15 turns |
| You declared war on them | Up to −3, fading to 0 over 40 turns |
| You hold cities they founded | −2 each, up to −6 |
| Surprise attacks and conquests | See below |
| Past dealings (tribute, pacts, betrayal) | See below |

*"You're close to winning"* is defined on the [Victory](Victory#rivals-react-to-a-leader) page.

### How others react to your wars

| Event | Who reacts | Opinion | Lasts |
| --- | --- | --- | --- |
| Formal declaration of war | Every court you've met that isn't already at war with the target | −2 (−4 if you broke a truce or alliance) | 15 turns |
| Surprise attack (attacking without declaring) | Courts that know both of you | −1; −3 if they're friends or allies of the victim; **+2** if they're already at war with the victim. An extra −1 if you betrayed a pact. | 15 turns |
| Capturing a city | Every court you've met that isn't at war with the victim | −2 | 15 turns |

### Memories

Courts also remember specific dealings:

| Memory | Held by | Opinion | Lasts |
| --- | --- | --- | --- |
| You paid them tribute | The court that demanded it | +1 | 20 turns |
| They extorted you | The court that paid | −1 | 20 turns |
| You refused their demand | The court that demanded it | −2 | 20 turns |
| You honoured your alliance and joined their war | Your ally | +2 | 40 turns |
| You declared war while allied or friends | The betrayed court | −4 | 40 turns |

## Court actions

| Action | Requirement | Effect |
| --- | --- | --- |
| **Delegation** | Peace, 10 gold, not denounced | +2 opinion at their court until war. Opens their books: your Relationship view shows their gold and cultural milestones. Also earns the Currency insight. |
| **Declare friendship** | Peace, not denounced, their opinion of you ≥ +1 | 15 turns, +3 each way, no war allowed. |
| **Denounce** | Peace, no friendship or alliance | −4 opinion for 15 turns; blocks delegations, friendship and alliance. |
| **Alliance** | Peace, an active friendship or resource deal, not denounced, their opinion ≥ +1 (or you're friends), and you're not close to winning | Defensive pact (below). |
| **Cancel alliance** | Allied | Back to peace. |

### Alliances are defensive pacts

If anyone declares war on your ally, **you join the war automatically** (unless you're also allied with the aggressor), and your ally remembers it (+2 for 40 turns). The same happens in reverse. Declaring war on a civilization therefore brings its allies in against you.

A computer ally drops the alliance when its opinion of you turns negative, or when you pull ahead of it toward victory.

## Trading

At peace, you can put gold, connected resources and survey charts on either side of the table.

* **Gold** is paid at once.
* Each **resource** supplies one copy for **15 turns**, ending early if the seller loses the source.
* **Survey charts** copy the seller's explored map (terrain, plus known city locations) to the buyer. Troop positions aren't shared.

### How a computer court values a deal

The court adds up what it gives (*asking*) and what it gets (*giving*), in gold:

| Item | Value to the court |
| --- | --- |
| Gold | Face value |
| Charts | 1 per 8 new tiles, up to 12 |
| A resource you give that they **lack** | 10 (14 if strategic) |
| A resource you give that they already have | 3 |
| A resource they give, strategic | 18 |
| A luxury they give, from a spare copy | 12 |
| A luxury they give, their last copy | 24 |

It accepts when giving ≥ asking + distrust. **Distrust** is the court's negative opinion of you, up to 4 extra gold, and only applies when you ask for something.

* A court never trades away its **last copy** of a strategic resource.
* A court saving for the World Bank won't pay out gold that would take it below 12,500.

### Gifts

Leave their side empty to give a gift. A resource, **at least 5 gold**, or charts with **at least 24 new tiles** count as a gift: **+2 opinion for 15 turns**. A new gift refreshes the timer.

## Tribute

From turn 25, you can demand gold from a court at peace with you, once every 20 turns.

* The usual demand is **25% of their treasury, up to 300 gold**.
* They pay if your side (you plus 60% of each ally's army) is at least **2 times** as strong as theirs (**2.5 times** for an Aggressive leader), and the demand is no more than 25% of their treasury (or 10 gold, whichever is more).
* You can't demand from a friend or a court with an active truce.
* If they pay, the demanding court thinks +1 better of them and they think −1 worse of it, for 20 turns. If they refuse, the demanding court thinks −2 worse of them for 20 turns.

Strength here is **military power**: for each combat unit, (attack + defense) × health factor (0.5 at 0 HP up to 1 at full), × 2.4 for an Army. Units aboard ships don't count.

## War

You can **declare war** from Diplomacy, or attack a unit or city at peace and confirm a **surprise attack**. You can't declare formally while you have an active friendship (a surprise attack still works, but it's a betrayal).

When war starts:

* All resource deals, delegations, friendship and shared city sight end at once.
* The victim's allies join in.
* Trade routes through the enemy's land are cancelled.
* **War weariness:** a war you declared lowers every city's happiness cap by 1 straight away (up to −2 for several wars). A war declared on you only counts after 12 turns.

## Peace

A computer court decides on peace by scoring how much it wants it (**desire**). It won't talk for the first **4 turns** of a war unless it's losing badly (you're 5 or more war score ahead, or its side is under half your strength).

**Desire =**

| Term | Value |
| --- | --- |
| War score | −0.8 × (its score − yours), capped at ±8 |
| Consolidation | +3 to +6 if it has already captured 2+ cities' worth of score, unless it's a conqueror and your original capital still stands |
| Strength | If weaker: up to +10. If stronger: down to −6. |
| War length | +1 per 5 turns |
| Its cities in danger | +2 for each of its cities with your combat unit within 2 tiles |
| Other wars | +2 for each other war it's fighting |
| Opinion of you | ±3 at most |
| Its victory plan | −3 if it's going for Domination; **+3** if it's on a peaceful path |
| Aggressive leader | −1.5 |
| You're close to winning | −4 |
| It has only 1 city left | +4 |

* **Desire ≥ 0:** it accepts peace for free.
* **Desire < 0:** it names a price: **12 gold × each point below zero × its era**. Offer that much and it signs.
* If the court is crushing you (it has 10+ war score and leads by 10+) and its desire is above −10, but you can't afford the price, it settles for your whole treasury instead, or accepts your surrender for free if you have no gold.

Signed peace starts a 10-turn truce.

## Espionage

After **Writing**, choose Espionage at a foreign court and target one of their cities you know.

| Rule | Value |
| --- | --- |
| Fee | 10 gold per attempt |
| Success chance | 75%, or 50% if the city has a Courthouse |
| Your next spy is ready | 6 turns later |
| The target city is on alert (can't be targeted) | 4 turns |
| If caught | −3 opinion with that court for 10 turns |
| Protected | Friends and allies |

| Mission | Effect, up to |
| --- | --- |
| **Payroll** | Moves 4 turns' worth of the target city's gold income from their treasury to yours, up to 40 × your era. A city with no income has no payroll to take. |
| **Research** | Adds science to your current discovery, if they already know it: up to 12 × your era, never more than you still need. |
| **Sabotage** | Removes production from an ordinary building or unit in progress: up to 12 × your era. Not wonders, modules or projects. |

The fee is paid and the cooldowns start whether or not the spy succeeds.

## Court intelligence

A court can read another civilization's **net worth** (treasury plus investment credit) and **cultural milestones** only while it has a delegation at that court or an alliance with it. That is how rivals decide whether you are close to an economic or cultural win (see [Victory](Victory#rivals-react-to-a-leader)). Ships, the World Bank under construction, and an Apollo Program they have seen stay public. The rule is the same for you: send a delegation to see a rival's books. A rival's delegation at your court is listed in Relationship.
