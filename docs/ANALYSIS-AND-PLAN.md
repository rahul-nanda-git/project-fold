# Project Fold: concept analysis and production plan

© 2026 Rahul Nanda. All rights reserved. This is a review of the original portal-based AR shooter brief, written in December 2026. Estimates are judgements, not quotes.

## What works in the brief

- **A clear core loop.** Scan, playzone, portals, invasion, combat, containment. It's easy to explain on a store page and in short videos.
- **Fixed arena templates that adapt to the room.** This is the strongest design decision. Designed layouts give each mission its own strategy and are testable; fully random spawning in AR tends to feel chaotic.
- **Planning for weak phones.** Checking device capabilities when the game starts, with fallbacks, and no promised depth or mesh features on phones that lack them.
- **Safety by design.** Enemies come to the player, there's a seated mode, and nobody runs while looking at a phone.
- **A story tied to the gameplay.** Requiring a reason why the player's own room is the battlefield.
- **A professional approach to intellectual property.** An asset ownership register, trademark checks, and no claims of being "first".

## Competition

"Enemies come into your room through portals" has been done on phones and on headsets. Examples include Ghosts 'n Guns (iPhone, enemies coming from a portal), Defend It! AR (iPhone, robots through walls), AR Shoot (iPhone, 2026, 360° survival), and on Meta Quest 3, Wallborn: Alien Defense MR (a campaign with breaches in your walls, many species and bosses) and First Encounters (pre-installed on every Quest 3).

**What this means:** the idea alone can't be the selling point. The ways to stand out are:

1. A full story campaign on **phones**. The polished campaign games are mostly on headsets, and most phone AR shooters are arcade games.
2. Portals that each behave differently.
3. Mission variety beyond waves of enemies.
4. Android first.
5. Short sessions.

## Technical limits of phone AR

| The brief asks for | Reality | Approach |
|---|---|---|
| Portals on walls | Phones detect plain walls poorly | Make floor or mid-air portals the default, and wall portals a bonus |
| Occlusion (virtual objects hidden behind real ones) | Widely supported by the ARCore Depth API, though quality varies | Use it where available, and design so the game looks fine without it |
| Room mesh and furniture-aware movement | Not available on most Android phones | Designed routes through open air |
| Outdoor arenas | Tracking drift and sunlight glare | A later, labelled beta mode |
| Premium graphics | The phone heats up and the battery drains | 5–8 minute missions, quality settings, limits on enemies on screen |
| Long sessions | Holding a phone up is tiring (arm fatigue) | Short missions and a first-class seated mode |

## Contradictions resolved

1. **Seven controls is too many for a phone** you're holding up and aiming. Reduced to four inputs; see GAME-DESIGN.md.
2. **Virtual movement controls break AR**, because the virtual world would slide away from the real room. Removed: you turn and lean in real life, and enemies come to you.
3. **Enemies that take cover need cover.** Use virtual cover such as barricades and pylons, placed as part of the arena layout.
4. **The phase order.** Build the playable prototype before writing the full campaign; the AR fun has to be found first.

## Gaps added to the plan

- **Business model:** a premium price, or free with chapter 1 and a one-time unlock.
- **Target age rating**, which sets how violent and frightening the enemies can be.
- **A playtesting plan:** many rooms, lighting conditions and phone models.
- **Accessibility:** colour-blind markers, reduced motion, left-handed layout.
- **A built-in clip recorder** so players can share, which helps people find the game.

## Recommended first release

- 1 arena layout (Perimeter Defence)
- 2 portal types
- 3 enemies (Skitterling, Driftbell, Bulwark)
- 2 weapons (KR-2, Needle Lance)
- 1 boss
- 3 story missions plus an endless mode
- Android only, seated or standing play

## Timeline estimate for Android

### Full game as briefed, with a small indie team (5–6 people): about 16–20 months

| Phase | Time | When |
|---|---|---|
| Pre-production: design document, story, concept art, grey-box tests | 2 months | Months 1–2 |
| AR foundation and first playable in Unity | 2 months | Months 2–4 |
| Production: all enemies, weapons, portals and layouts | 5 months | Months 4–9 |
| Campaign: 8 missions, story, voice, music | 4 months | Months 8–12 |
| Polish, performance work, device testing, safety | 3 months | Months 12–15 |
| Play Store closed test, review, launch | 1 month | Month 16 |

Phases overlap, and the range includes about 20% extra time for problems. The team would be:

- 2 Unity/AR developers
- 1 3D artist
- 1 animator or effects artist
- part-time audio, writing and QA

### Other team sizes

| Scope | Team | Estimate |
|---|---|---|
| Full game | Funded team of 10–12 | 10–12 months |
| Full game | Solo, with AI help | 2.5–3.5 years (3D art and animation are the bottleneck) |
| First release | Small team | 6–8 months |
| First release | Solo, with AI help and bought or commissioned 3D art | 9–12 months |

New personal Google Play developer accounts need a closed test with at least 12 testers who stay opted in for 14 days in a row before the game can go to production, so plan for that.

## Status

- [x] Concept analysis
- [x] Enemy, boss and weapon concepts (see GAME-DESIGN.md)
- [x] First playable web prototype: one portal, the KR-2, the Skitterling, and sealing
- [ ] Playtest the prototype in several real rooms
- [ ] Grey-box the Driftbell and Bulwark at true scale
- [ ] Start the Unity and AR Foundation project
