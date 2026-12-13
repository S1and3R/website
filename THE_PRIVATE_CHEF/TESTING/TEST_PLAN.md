# TEST PLAN — THE PRIVATE CHEF

A feature becomes ✅ Tested only after its checks below pass in Roblox Studio, with the result logged in `DEVELOPMENT_LOG.md`.

## How to test
- **Solo:** Studio → Play.
- **Multiplayer:** Studio → Test → Clients and Servers → 2–4 players.

## Recipe & Ingredient System
- [ ] Each ribeye ingredient spawns in the Storage Room and can be picked up
- [ ] Ingredients carry correct data (name, allergen tags)
- [ ] Recipe validates when all steps are done in order

## Cooking Interaction System
- [ ] Pick up / place items at each station
- [ ] Seasoning, searing, flipping, basting, doneness check all work
- [ ] Doneness result matches cook time (medium-rare reachable)
- [ ] Plating produces a servable dish

## First complete cooking experience
- [ ] Ribeye: storage → plate end to end, solo
- [ ] Same with 2+ players sharing stations

## Reservation System
- [ ] Reservation generates with a full guest profile
- [ ] Accept / reject works; only one active reservation
- [ ] Menu validation catches allergens
- [ ] Serving an allergen → critical failure
- [ ] Course count matches guest tier
- [ ] Evaluation weights sum correctly (25/25/20/15/15)

## Multiplayer
- [ ] 4 players can join and interact without desync
- [ ] Rewards distributed correctly
