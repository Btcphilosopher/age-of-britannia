# AGE OF BRITANNIA
### Anglo-Futuristic Real-Time Strategy Engine

> *From Iron Age hillforts to the Command Grid — Britannia, unbroken.*

---

## OVERVIEW

Age of Britannia is a production-grade RTS engine built in Python + Pygame,
inspired by Age of Empires but reimagined through a continuous British
civilisational lens. The game spans five eras from Tribal Britain to a
Proto-Futuristic technocratic endgame.

The core design thesis: **the economy is the weapon**.
Military victory is one path. Financial dominance and infrastructure control
are equally valid — and far more interesting.

---

## QUICK START

```bash
pip install pygame
python main.py

# With a custom seed:
python main.py --seed 1776

# Run tests:
python tests/test_all.py
```

---

## ARCHITECTURE

```
age_of_britannia/
│
├── constants.py          ← All game-wide constants (colours, costs, defs)
│
├── core/
│   ├── game_engine.py    ← 60 FPS loop, input, camera, mode management
│   └── state_manager.py  ← World: entities, resources, systems, victory
│
├── map/
│   ├── map_generator.py  ← Procedural octave-noise Britain terrain + rivers
│   └── tile.py           ← Tile dataclass (terrain, passability, yield)
│
├── entities/
│   ├── unit.py           ← Unit state machine (idle/move/attack/gather/return)
│   ├── building.py       ← Building (production queue, passive income, HP)
│   └── resource_node.py  ← Wood, Stone, Iron, Gold, Farm nodes
│
├── factions/
│   ├── faction.py        ← Era, population, victory state
│   └── tech_tree.py      ← Era-gated unit/building unlocks + research
│
├── economy/
│   ├── resource_system.py ← Per-faction resource pools, market, interest
│   └── logistics.py       ← Trade routes, rail network, disruption
│
├── military/
│   ├── combat.py          ← (integrated into unit.py update loop)
│   └── formations.py      ← (group stagger logic in commands.py)
│
├── gameplay/
│   ├── pathfinding.py    ← A* with octile heuristic + terrain cost weights
│   ├── selection.py      ← Click select + box-drag multi-select
│   └── commands.py       ← Right-click context, build, train, market, era
│
├── eras/
│   └── era_manager.py    ← Era advancement, cost display, notifications
│
├── industrial/
│   └── factories.py      ← Rail hub network, factory registration, bonuses
│
├── futuristic/
│   └── command_grid.py   ← Late-game network: connects buildings, +80% bonus
│
├── events/
│   └── dynamic_events.py ← Famine, boom, plague, harvest, raider bands
│
├── ai/
│   └── ai_controller.py  ← Two AI personalities: Aggressive / Mercantile
│
├── gui/
│   ├── renderer.py       ← Terrain, units, buildings, selection, preview
│   ├── hud.py            ← Resource bar, entity panel, build/market/research
│   └── minimap.py        ← Full-map overview, click-to-jump
│
├── tests/
│   └── test_all.py       ← 41 tests, 0 failures
│
└── main.py               ← Entry point
```

---

## CONTROLS

| Input              | Action                                        |
|--------------------|-----------------------------------------------|
| **LMB**            | Select unit or building                       |
| **Shift+LMB**      | Additive select                               |
| **Drag LMB**       | Box-select multiple units                     |
| **RMB**            | Context command: Move / Attack / Gather       |
| **B**              | Open Build menu overlay                       |
| **M**              | Open Market panel (sell resources for Gold)   |
| **R**              | Open Research panel                           |
| **E**              | Advance Era (if resources met)                |
| **A**              | Attack-move selected units to nearest enemy   |
| **S / Del**        | Stop / idle selected units                    |
| **Space**          | Pause / Resume                                |
| **1 / 2 / 3**      | Set game speed ×1 / ×2 / ×3                  |
| **Scroll wheel**   | Adjust game speed                             |
| **Home**           | Centre camera on player base                  |
| **Arrows**         | Scroll camera                                 |
| **MMB drag**       | Pan camera freely                             |
| **Minimap click**  | Jump camera to that location                  |
| **Esc**            | Cancel current mode / deselect                |
| **Q**              | Quit                                          |

---

## ERAS

| # | Era                     | Key Unlocks                                        |
|---|-------------------------|----------------------------------------------------|
| I | Tribal Britain          | Workers, Warriors, Archers, basic buildings        |
| II| Roman Britain           | Cavalry, Legionaries, Stables, Markets             |
| III| Medieval               | Knights, Walls, Banks, Trade Posts, Guilds         |
| IV| Industrial              | Musketeers, Engineers, Factories, Rail Hubs, Stock Exchange |
| V | Proto-Futuristic        | Automatons, Command Centre, full Grid bonuses      |

---

## RESOURCES

| Resource | Primary Source         | Use                             |
|----------|------------------------|---------------------------------|
| Food     | Farms, gatherers       | Train units, era advance        |
| Wood     | Forest nodes           | Buildings, unit costs           |
| Stone    | Hill deposits          | Advanced buildings, walls       |
| Gold     | Market, Banks, Trade   | Economic buildings, late units  |
| Iron     | Mine/hill deposits     | Military units, industrial era  |

Workers auto-carry up to 30 units and return to the nearest owned building.
The **Market** converts any resource to Gold with dynamic pricing — heavy use
causes inflation.

---

## BUILDINGS

### Military
- **Barracks** – Warriors, Legionaries
- **Archery Range** – Archers
- **Stable** – Cavalry (Roman era)
- **Blacksmith** – Enables unit upgrades

### Economy
- **Farm** – Passive food income
- **Lumber Camp** – Passive wood income
- **Mine** – Stone + Iron income

### Financial (core differentiation)
- **Market** – Resource conversion, Gold income
- **Treasury (Bank)** – Gold interest compounding
- **Trade Post** – Trade route anchor, Gold income
- **Guild Hall** – Production speed bonus
- **Factory** – Auto-Iron production, trains late units
- **Rail Hub** – Connects buildings within 12 tiles → +40% production
- **Stock Exchange** – Strong passive Gold income
- **Command Centre** – Futuristic grid hub → +80% all connected buildings

### Defence
- **Guard Tower** – Attacks nearby enemies
- **Stone Wall** – Fortification

---

## ECONOMY SYSTEM

### Produce → Trade → Invest → Scale → Dominate

**Resource Flow**
Each building generates passive income per second. Workers supplement this
by physically gathering nodes and depositing at owned buildings.

**Market Pricing**
Supply/demand curves: selling wood repeatedly will depress wood prices and
inflate gold prices. Balanced trading is rewarded.

**Bank Interest**
Stored gold earns compound interest when a Treasury is built. Protect it.

**Trade Routes**
Create trade routes between buildings via the logistics system. Income scales
with tile distance. Routes can be disrupted (raided).

**Rail Network**
Build Rail Hubs to link buildings into a production network. All buildings
within 12 tiles get a ×1.4 production multiplier.

**Command Grid**
In the Futuristic era, Command Centres extend a grid to all buildings within
20 tiles — granting ×1.8 multiplier and boosting unit stats globally.

---

## AI OPPONENTS

| Faction | Name     | Personality   | Strategy                                  |
|---------|----------|---------------|-------------------------------------------|
| 1       | Saxons   | Aggressive    | Fast military, early raids, tower spam    |
| 2       | Celts    | Mercantile    | Economy-first, markets, trade, late boom  |

Both AI factions:
- Assign workers to gather autonomously
- Advance through eras when resources allow
- Build according to their personality's build order
- Launch coordinated attacks with 4-8 unit groups
- Use the market to convert surplus resources

---

## VICTORY CONDITIONS

| Type           | Condition                                           |
|----------------|-----------------------------------------------------|
| Military       | Eliminate all enemy factions (no buildings/units)   |
| Economic       | Accumulate 5,000 Gold                               |
| Infrastructure | 10 active trade routes + Command Grid active        |
| Defeat         | All player buildings and units destroyed            |

---

## DYNAMIC EVENTS

Random events fire every ~120 seconds:

- **Famine** — Food depleted across all factions
- **Economic Boom** — All factions gain Gold
- **Iron Vein** — Player gains bonus Iron
- **Plague** — 15% chance to damage or kill units
- **Bountiful Harvest** — All factions gain Food + Wood
- **Raider Band** — Saxon raiders spawn near player buildings

---

## TESTS

```
41 tests / 0 failures

Systems covered:
  Map generation, tile properties, passability
  Resource pools, market pricing, bank interest
  A* pathfinding, terrain cost weighting, water avoidance
  Unit state machine, movement, gathering
  Building production queues, passive income, training
  Tech tree era gating, research bonuses
  Faction era advancement, population tracking
  Resource nodes, depletion
  World integration, entity spawning, victory detection
  Logistics, trade routes, disruption
  Event system triggers
  AI controller (both personalities, multi-tick)
  Industrial system, Command Grid
  Selection manager (click, box, deselect)
```

---

## DESIGN NOTES

**Why Anglo-Futuristic?**

Britain is treated not as a historical period but as a *continuous
civilisational system*. Roman roads become railways become logistics networks.
Hillforts become castles become command infrastructure. Longbowmen become
disciplined musketeers become coordinated automatons.

The aesthetic — deep blacks, Britannian gold, cyan grid lines — reflects a
technocratic empire that never stopped evolving.

**Why economics over combat?**

The AI opponent that trades more efficiently will out-produce the one that
rushes military. Infrastructure victory exists specifically to reward players
who build the most sophisticated economic web. A maxed Command Grid connected
to a Stock Exchange and three Rail Hubs will produce more resources per second
than any raiding strategy.

---

*Built with Python 3.11 + Pygame 2.5*
