# CLAUDE.md — THE PRIVATE CHEF

Instructions for Claude when working on this Roblox project.

## Roles
- **ChatGPT** = design and planning partner. Designs and finalizes systems.
- **Claude** = implementation partner. Inspects the Roblox project and implements **approved** designs.
- Both follow the same documentation. `GAME_BIBLE.md` is the source of truth.

## Rules
1. Inspect the existing project before changing anything. Do not rebuild working systems.
2. Implement only what is marked **Designed** or **Approved** in `GAME_BIBLE.md` / `SYSTEMS/`. Do not treat **Proposed** ideas as approved.
3. Do not redesign finalized systems. If a design seems wrong, raise it, don't silently change it.
4. Report status honestly using the status labels below. Never mark something Implemented or Tested without having done it.
5. Log every work session in `DEVELOPMENT_LOG.md`.
6. Record important decisions in `GAME_BIBLE.md` (Decision Log).
7. Explain technical steps in beginner-friendly language.
8. Original assets and animations only. Cooking Simulator (Steam) is an interaction *reference*, never a source of extracted assets.

## Status labels
| Label | Meaning |
|---|---|
| 💡 Proposed | Idea only. Not approved. |
| 📐 Designed | Design finalized/approved. No code yet. |
| 🔨 Implemented | Code exists in the Roblox project. Not yet verified. |
| ✅ Tested | Verified working in Studio per `TESTING/TEST_PLAN.md`. |
