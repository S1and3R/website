# Reservation System v1.0 — 📐 Designed

## Rules
- Each reservation has exactly **one** VIP guest.
- One active reservation per restaurant at a time.
- Players may **accept or reject** a booking.

## Flow
1. Reservation generation
2. Guest profile shown → accept / reject
3. Menu preparation + validation against the guest profile
4. Guest arrival + dining AI
5. Course-by-course serving
6. Evaluation + rewards
7. Returning-guest relationship update

## Guest profile
- Preferences
- Dislikes
- Allergies
- Expectations
- Personality

## Guest difficulty tiers
| Tier | Name | Courses |
|---|---|---|
| 1 | Newcomer | 3 |
| 2 | Regular VIP | 3–4 |
| 3 | Elite Guest | 4–5 |
| 4 | Prestigious VIP | 5–6 |
| 5 | Legendary Guest | 6–7 |

## Evaluation weights
| Category | Weight |
|---|---|
| Food quality | 25% |
| Cooking technique | 25% |
| Menu personalization | 20% |
| Presentation | 15% |
| Service | 15% |

**Critical failure:** serving an allergen overrides the score (exact penalty TBD).

## Open questions
- How tier unlocks tie into progression.
- Rejection consequences (if any).
- Returning-guest relationship effects.
- Score → star rating / review text mapping.
