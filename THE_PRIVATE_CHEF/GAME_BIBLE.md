# GAME BIBLE — THE PRIVATE CHEF
*AN EXCLUSIVE DINING EXPERIENCE*

Source of truth for all confirmed design decisions. Status labels: see `CLAUDE.md`.

## 1. Identity
| | |
|---|---|
| Name | THE PRIVATE CHEF |
| Tagline | AN EXCLUSIVE DINING EXPERIENCE |
| Platform | Roblox |
| Genre | Luxury fine-dining simulator |
| Camera | First-person |
| Players | 1–4, cooperative (solo supported) |
| Core fantasy | Become a head chef serving exclusive VIP guests |
| Visual style | Realistic, cinematic, premium |
| First restaurant | THE ATELIER |

## 2. Core loop — 📐 Designed
1. A reservation arrives with exactly **one** VIP guest.
2. The team accepts or rejects it.
3. The team builds a personalized multi-course tasting menu.
4. Prepare → cook → plate → serve, course by course.
5. The guest reviews the meal → rewards, reputation, and relationship.
6. Restaurant progresses from small and exclusive to world-class prestige.

## 3. THE ATELIER — areas — 📐 Designed
1. Private Dining Room
2. Main Kitchen
3. Preparation Station
4. Cooking Station
5. Finishing Station
6. Plating Station
7. Storage Room

## 4. Systems
| System | Doc | Status |
|---|---|---|
| Reservation System v1.0 | `SYSTEMS/Reservation_System.md` | 📐 Designed |
| Recipe & Ingredient System | `SYSTEMS/Recipe_Ingredient_System.md` | 📐 Partially designed |
| Cooking Interaction System | `SYSTEMS/Cooking_System.md` | 📐 Partially designed |
| Restaurant Progression | `SYSTEMS/Progression_System.md` | 💡 Direction only |
| Economy & Rewards | — | 💡 Not designed |
| Monetization | Section 6 | 💡 Proposed |

## 5. Development priorities
1. Recipe and Ingredient System
2. Cooking Interaction System
3. First complete cooking experience (ribeye)
4. Guest AI
5. Reservation implementation
6. Restaurant progression
7. Economy and rewards
8. Multiplayer testing
9. Monetization and polish

## 6. Monetization — 💡 Proposed (not approved, not implemented)
**Gamepasses:** VIP Chef 399 R$ · Master Chef 249 R$ · Interior Designer 199 R$ · Chef's Collection 149 R$
**Bundles:** Starter Chef Bundle 19 R$ · Luxury Ingredient Bundle 149 R$ · Signature Collection 199 R$
**Starter Chef Bundle (one-time):** Mini Chef Hat, ingredients for one ribeye recipe, 150 Restaurant Cash.
> Open questions: what each gamepass grants; how paid ingredients interact with the economy.

## 7. Decision log
| # | Decision | Status |
|---|---|---|
| D1 | One VIP guest per reservation | Confirmed |
| D2 | One active reservation per restaurant | Confirmed |
| D3 | Solo and 1–4 player co-op | Confirmed |
| D4 | Hybrid cooking: physical item handling + skill minigames | Confirmed |
| D5 | Progression from small exclusive restaurant to world-class prestige | Confirmed |
| D6 | Realistic, cinematic, premium visuals | Confirmed |
| D7 | Allergy violation = critical failure | Confirmed |
| D8 | First recipe: medium-rare grilled ribeye | Confirmed |
| D9 | Original animations only; Cooking Simulator is a reference | Confirmed |
