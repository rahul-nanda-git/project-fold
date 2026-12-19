# Project Fold: game design

© 2026 Rahul Nanda. All rights reserved. All names are working placeholders until trademark-checked.

## Core loop

**Scan → establish playzone → deploy portals → enemy invasion → combat → containment → mission complete**

## Story seed

Reality has thin places called **folds**. A dying species, **the Moult**, is pushing through them into our world. The player works with the **Fold Watch**, the people who first saw the breaches, and fights with the Watch's field gear.

The twist the campaign builds towards is that a fold only stays open where someone is *watching* it. The player's phone camera is both what holds the breach open and the only tool that can seal it. That is the in-story reason why the player's own room becomes the battlefield. The boss's giant central eye is the first moment the player is "looked back at", which foreshadows the reveal.

## Design pillars

1. **The room is the anchor.** Arena templates adapt to the scanned space. Portals go on the floor first, and on a wall only when one is reliably detected.
2. **Every portal is a character.** Each portal type has its own warm-up, sound signature and way of being sealed.
3. **Read it in half a second.** Every enemy has a distinct silhouette, and its weak point always glows molten amber.
4. **The fight comes to you.** Players turn, lean and aim, sitting or standing, and enemies approach them. Missions run 5–8 minutes to limit arm fatigue, heat and battery drain.

## Visual language

| Colour | Hex | Used for |
|---|---|---|
| Ember | `#FF6A1F` | Moult glow, portals |
| Molten | `#FFB23F` | Weak points |
| Chitin | `#1B1E24` | Enemy bodies |
| Signal | `#34E0FF` | Player gear, HUD, stitches |
| Flash | `#F2F7FA` | Hits, muzzle flash |

The rule is that enemies are warm and the player's gear is cool, so both stay readable against any real room. Moult bodies are dark, glassy chitin with light glowing through cracks. Player tech is matte white with cyan emitters.

## Portals

| Portal | Size | Role |
|---|---|---|
| Entry Portal | Small | Repeated spawning of ordinary enemies (built in the prototype) |
| Breach Portal | Large | Several enemies at once, including advanced ones |
| Anomaly Gate | Major | Elite enemies and bosses, plus special events |

Each portal goes through eight stages: disturbance, surface distortion, energy build-up, opening, visible interior, emergence, active spawning, and containment or destruction.

## Enemy roster: the Moult

| Enemy | Role | Size | Behaviour | Weak point | Counter |
|---|---|---|---|---|---|
| **Skitterling** | Ground crawler, swarm | Cat | Packs of 4–6 that zig-zag across the floor, then leap from about 1.5 m | Glowing abdomen sac, which splashes nearby crawlers when hit | Hexfan Scattergun; teaches aiming low |
| **Driftbell** | Floating attacker | Large jellyfish | Drifts at head height or near the ceiling and fires slow spores that can be shot down | Nucleus, exposed only while the bell flares open to fire | KR-2, timed; teaches looking up |
| **Shardrunner** | Fast attacker | Human height | Blinks 2–3 m sideways or behind the player, then slashes | Chest crystal, which flares 0.5 s before each blink; a hit cancels the blink | Watch for the flare; the warning sound comes from the side it will blink to |
| **Bulwark** | Armoured attacker | Sofa | Shots bounce off its plates; it rears up and roars every few steps | Throat vent, open for about 1 s per roar | Needle Lance, charged early |
| **Mortarbloom** | Ranged attacker | Large plant | Roots beside a portal and lobs pods; a ring on the floor marks where each will land | Bulb, which brightens before it fires | Kill it fast; the portal beside it can't be sealed while it lives |
| **Veilshade** | Elite, invisible | Human height | A faint shimmer that stalks around the player and only shows itself to strike | Heart-core, visible only during a Rift Scan pulse (3 s) | Rift Scan, then fire |

## Boss: Oculon

A colossal entity covered in eyes, about 2.4 m tall, that is too big for the room. Only its head and arms reach through an Anomaly Gate, so the gate never moves and the player always knows where the fight is.

1. **The gaze:** five eyes open in turn, and each fires a beam that sweeps the room. Shoot each eye while it's open. Skitterlings spawn between beams.
2. **The reach:** its arms slam the real floor and send out shockwave rings; turn to face the gap in each ring. Its glowing claws can be shot off.
3. **The pull:** its jaw opens and it starts dragging the gate wider. Pin the central eye with the Stitcher's tether while the timer runs, then seal the gate.

## Weapons and gadgets

| Item | Type | How it works on a phone | Best against |
|---|---|---|---|
| **KR-2 Pulse Carbine** | Starter, all-rounder | Tap for single shots, hold for automatic fire. Uses heat instead of ammo and vents by itself, so there's no reload button (built in the prototype) | Driftbell, Shardrunner |
| **Hexfan Scattergun** | Close range, crowds | A fan of hex shards; holds 6 shells. Reload by tipping the phone down | Skitterling swarms |
| **Needle Lance** | Charge shot, piercing | Hold to charge (4 coils, 1 s) and release; passes through every enemy in a line and does triple damage to weak points | Bulwark, Mortarbloom, boss eyes |
| **Stitcher** | Containment tool | Hold its tether on a portal's rim to stitch it shut; a hit or looking away undoes the stitching. Can pin an enemy for 3 s | Sealing portals, the boss's last phase |
| **Rift Scan** | Gadget | A cyan pulse through the room that reveals Veilshades, weak points and the next portal; 12 s cooldown | Veilshade |
| **Aegis Shield** | Gadget | Hold to raise a hex barrier that blocks spores, pods and beams; you can't fire while it's up | Ranged attacks |

## Controls (landscape)

You aim by moving the phone. Four inputs cover all seven controls in the original brief:

- **FIRE**: a large button on the right thumb
- **SHIELD** and **SCAN**: on the left thumb
- **Weapon swap**: swipe on the upper right
- **Reload**: automatic, or a gesture

## Arena layouts

The layouts from the original brief stay as designed templates that adapt to the scanned space: Surround, Crossfire, Convergence, Perimeter Defence and Overload. The first release should ship with Perimeter Defence only.
