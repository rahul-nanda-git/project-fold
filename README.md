# Project Fold

**An AR portal-invasion shooter. Created by Rahul Nanda** · Powered by [Nearbuystore.in](https://nearbuystore.in)

© 2026 Rahul Nanda. All rights reserved. See [LICENSE](LICENSE). "Project Fold" is a working codename. Every name in this project is a placeholder until it has been trademark-checked.

## Play the first playable

https://rahul-nanda-git.github.io/project-fold/

Breach 01 is the "first playable" from the development plan: one portal, one weapon and one enemy, taken through the whole mission loop.

There are three ways to play:

- **Camera AR** works on any phone and browser. It uses the back camera plus the motion sensors, so the portal stays in place as you turn the phone. This is how Pokémon GO's basic AR mode works.
- **Room AR** works on ARCore-certified phones in Chrome. It adds real floor tracking.
- **Play in 3D** works anywhere, with no camera.

1. **Scan:** in Room AR, move your phone slowly over the floor. In Camera AR, the portal opens 2.4 m ahead of where you point.
2. **Deploy:** in Room AR, tap the amber ring 2–3 metres away. An Entry Portal flickers, builds up energy and tears open on your real floor.
3. **Invasion:** Skitterlings crawl out, zig-zag towards you and leap at you from about 1.5 m.
4. **Combat:** you aim by moving the phone. Hold **FIRE** to shoot the KR-2 Pulse Carbine. It uses heat, not ammo, and if it overheats it locks for a moment. A hit on the glowing sac is a weak-point kill that splashes nearby Skitterlings.
5. **Containment:** after 12 kills the breach becomes unstable. Aim at the portal and hold **SEAL** to stitch it shut.
6. **Mission complete:** you get your time, kills, weak-point hits and accuracy.

Phones without AR, and computers, get a 3D mode: drag to look, and hold FIRE or Space to shoot. On a keyboard, E seals.

## Documents

- [docs/GAME-DESIGN.md](docs/GAME-DESIGN.md): the game concept, universe, enemy roster, boss, weapons and controls
- [docs/ANALYSIS-AND-PLAN.md](docs/ANALYSIS-AND-PLAN.md): review of the concept, the competition, technical limits, scope, and the Android timeline

## Technology

The prototype is a single web page using WebXR (ARCore through Chrome) and three.js. The full game is planned in Unity with AR Foundation (ARCore on Android, ARKit on iOS later). See the plan document.
