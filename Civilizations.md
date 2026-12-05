Six civilizations are playable. Each has a **trait** that applies all game, plus a bonus for each **era**: once you reach an era, its bonus switches on and stays on.

Every civilization also has an AI personality. When the computer plays it, these numbers change how it behaves (see [How the AI Thinks](How-the-AI-Thinks)):

* **Base opinion of others** is added to its opinion of every civilization it meets (see [Diplomacy and Espionage](Diplomacy-and-Espionage#opinion)).
* **Military weight** scales how much it values combat units and how readily it goes to war.
* **Expansion weight** scales how much it values Settlers and new cities.
* **Infrastructure weight** scales how much it values buildings.
* **Style** sets its favoured government, its preferred victory path and a few habits (Aggressive leaders attack at worse odds and declare war without denouncing first, for example).

| Civilization | Leader | Style | Leans toward |
| --- | --- | --- | --- |
| [Rome](#rome) | Caesar | Aggressive | Domination |
| [Egypt](#egypt) | Cleopatra | Builder | Cultural |
| [Greece](#greece) | Pericles | Scholar | Spaceflight |
| [Mongolia](#mongolia) | Genghis Khan | Aggressive | Domination |
| [England](#england) | Elizabeth | Maritime | Economic |
| [America](#america) | Lincoln | Expansionist | Economic |

## Rome

**Leader:** Caesar · **Style:** Aggressive · **Colour:** `#b83227`

**All Roads Lead to Rome:** +1 Culture in the capital; Settlers train 30% faster. Starts knowing Writing.

| Era | Bonus |
| --- | --- |
| Ancient | Free Writing |
| Medieval | +1 Attack for Legions/Armies |
| Industrial | +4 Prod in cities with Factories |
| Modern | Half-price Wonders (25% off Modules) |

| AI personality | Value |
| --- | --- |
| Base opinion of others | +0 |
| Military weight | ×1.3 |
| Expansion weight | ×1.1 |
| Infrastructure weight | ×1 |

City names: Rome, Veii, Antium, Cumae, Neapolis, Pompeii, Ravenna, Mediolanum, Ostia, Arretium, Aquileia, Capua, Tarentum, Ariminum, Bononia, Verona, Brundisium, Pisae, Patavium, Beneventum.

## Egypt

**Leader:** Cleopatra · **Style:** Builder · **Colour:** `#d4a017`

**Gift of the Nile:** Starts with 1 random Ancient Wonder

| Era | Bonus |
| --- | --- |
| Ancient | +1 Food on Desert/River |
| Medieval | +1 Trade on Plains |
| Industrial | +1 Culture per Temple |
| Modern | +5% empire culture output |

| AI personality | Value |
| --- | --- |
| Base opinion of others | +1 |
| Military weight | ×0.9 |
| Expansion weight | ×1.1 |
| Infrastructure weight | ×1.4 |

City names: Thebes, Memphis, Heliopolis, Alexandria, Elephantine, Byblos, Giza, Abydos, Sais, Tanis, Bubastis, Edfu, Dendera, Akhetaten, Hermopolis, Esna, Coptos, Naukratis, Avaris, Kom Ombo.

## Greece

**Leader:** Pericles · **Style:** Scholar · **Colour:** `#357db9`

**Hellenic learning:** Starts with Alphabet and attracts extra Great People.

| Era | Bonus |
| --- | --- |
| Ancient | +1 Science on Coast, half-price Libraries |
| Medieval | +1 Defense for Pikemen |
| Industrial | +2 Science in Universities |
| Modern | +15% Science |

| AI personality | Value |
| --- | --- |
| Base opinion of others | +1 |
| Military weight | ×1 |
| Expansion weight | ×1 |
| Infrastructure weight | ×1.25 |

City names: Athens, Sparta, Corinth, Argos, Delphi, Megara, Miletus, Ephesus, Knossos, Rhodes, Olympia, Chalcis, Eretria, Mytilene, Phocaea, Syracuse, Epidaurus, Pella, Larissa, Samos.

## Mongolia

**Leader:** Genghis Khan · **Style:** Aggressive · **Colour:** `#288061`

**Steppe conquest:** Captured barbarian camps become cities

| Era | Bonus |
| --- | --- |
| Ancient | +1 Move for Horsemen |
| Medieval | +2 Attack for Knights |
| Industrial | +50% conquest gold |
| Modern | +1 Tank movement |

| AI personality | Value |
| --- | --- |
| Base opinion of others | -1 |
| Military weight | ×1.45 |
| Expansion weight | ×1 |
| Infrastructure weight | ×0.85 |

City names: Karakorum, Beshbalik, Turfan, Kashgar, Ulaanbaatar, Khovd, Uliastai, Tsetserleg, Ulaangom, Sainshand, Arvaikheer, Zuunmod, Bulgan, Darkhan, Erdenet, Bayankhongor, Dalanzadgad, Mandalgovi, Baruun-Urt, Choir.

## England

**Leader:** Elizabeth · **Style:** Maritime · **Colour:** `#8454a2`

**Royal Navy:** +1 Move for naval units; Settlers train 30% faster.

| Era | Bonus |
| --- | --- |
| Ancient | +1 Defense for Archers |
| Medieval | Half-cost Navigation, +3 Trade on Coast |
| Industrial | +1 naval support |
| Modern | Coastal trade multiplies with Banks |

| AI personality | Value |
| --- | --- |
| Base opinion of others | +1 |
| Military weight | ×1.05 |
| Expansion weight | ×1.15 |
| Infrastructure weight | ×1.1 |

City names: London, York, Oxford, Bristol, Canterbury, Winchester, Lincoln, Norwich, Exeter, Cambridge, Dover, Chester, Durham, Gloucester, Coventry, Lancaster, Plymouth, Portsmouth, Manchester, Liverpool.

## America

**Leader:** Lincoln · **Style:** Expansionist · **Colour:** `#25838d`

**Frontier settlers:** Starts with a Great Person and trains Settlers faster

| Era | Bonus |
| --- | --- |
| Ancient | +2% treasury interest per turn (up to 240g) |
| Medieval | +1 Food on Plains |
| Industrial | +50% factory production |
| Modern | 25% cheaper unit rush buys |

| AI personality | Value |
| --- | --- |
| Base opinion of others | +2 |
| Military weight | ×1 |
| Expansion weight | ×1.45 |
| Infrastructure weight | ×1 |

City names: Washington, New York, Boston, Philadelphia, Baltimore, New Orleans, Charleston, Providence, Pittsburgh, Detroit, Cincinnati, St. Louis, Chicago, Atlanta, San Francisco, Denver, Los Angeles, Seattle, Minneapolis, Honolulu.

## How the bonuses work in practice

A few civilization bonuses behave slightly differently from how their short descriptions read:

* **Egypt, Ancient (+1 Food on Desert/River):** a tile that is both Desert and River still gets only +1.
* **England (+3 Trade on Coast):** starts in the **Medieval** era. Each worked Coast tile then gives +3 trade, and Markets and Banks multiply it like any other trade. There is no second bonus in the Modern era.
* **Greece (extra Great People):** Greece's first Great Person needs 180 culture instead of 240 (see [Culture, Borders and Loyalty](Culture-Borders-and-Loyalty#great-people)).
* **America's starting Great Person** counts as one cultural milestone from turn 1.
* **Mongolia's camps:** a barbarian camp Mongolia captures becomes a city only if no other city is within 2 tiles (see [Barbarians](Barbarians#clearing-a-camp)).
* **Rome, Modern (half-price wonders):** spaceship modules get 25% off rather than half.
