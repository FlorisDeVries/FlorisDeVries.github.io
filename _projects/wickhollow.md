---
layout: project
id: wickhollow
title: Wickhollow
summary: A stylized zombie-survival and base-building game about scavenging, recruiting settlers, and holding out together
platform: PC · Godot 4, C#
logo: assets/images/projects/Wickhollow/crash-site.jpg
date: 2026-12-18
start_date: 2026-10-31
ongoing: true
---

## Project Overview

**Wickhollow** is a zombie-survival and settlement-building game built in **Godot 4** and **C#/.NET**. You start beside a crashed car at the edge of an overrun woodland town and slowly turn a nearby clearing into a fortified camp—scavenging food, tools, and building materials, rescuing survivors who live and work at the base, and preparing for the zombies drawn back into town.

The design is built around three simple pillars: nobody survives alone, survivors are people rather than disposable units, and every trip outside the perimeter carries real risk. Solo play is first-class, with rescued settlers helping gather supplies, defend the perimeter, and keep night watch, while the underlying architecture is designed for 2–4 player co-op sharing one world and one base.

<div class="project-images">
  <img src="/assets/images/projects/Wickhollow/crash-site.jpg" alt="Starting beside the crashed car on the road into Town Edge in Wickhollow" class="project-image" />
  <p>Starting beside the crashed car at the edge of town, with a starter machete, supplies, and a rolled bedroll in the open boot.</p>
</div>
<br>
<br>

---

<br>
## Gameplay and Survival Systems

The first playable slice, **Town Edge**, brings the full core loop together across a woodland road, gas station, roadside diner, and residential side street:

- **Scavenging, backpacks, and weight:** Supplies and materials fit into a rotatable grid inventory split across **Weapons**, **Field**, and **Materials**, with specialized backpacks offering extra grids, weapon scabbards, and carry-comfort weight reduction. Carried weight feeds into an encumbrance system rather than a hard pickup cap.
- **Stealth, melee combat, and durability:** Zombies notice players by sight and noise—crouching silences footsteps and lowers line of sight behind cars and fences. Melee weapons and tools (machetes, axes, pickaxes, and crafted makeshift gear) spend stamina, stagger enemies, and wear down with use until repaired at a workbench.
- **Base building and settlers:** Founding a campfire unlocks camp storage (materials bins, supply crates, weapon racks, wall-mounted backpack hooks), a workbench for crafting and repairs, bedrolls for respawning and sleeping through the night, and palisade perimeters with swinging gates. Rescued survivors like Rosa Delgado follow the player home, scavenge supplies each morning, defend the camp, and rotate night watch.

<div class="project-images">
  <img src="/assets/images/projects/Wickhollow/diner.jpg" alt="Zombies wandering the roadside diner parking lot in Wickhollow" class="project-image" />
  <p>The roadside diner parking lot, where wandering zombies guard supplies and a hiding survivor.</p>
</div>
<br>
<br>

---

<br>
## Visual Style and Atmosphere

Wickhollow uses a custom **inked low-resolution look**: black distance-thinned ink outlines, crisp 6 cm world texels, flat two-tone lighting with hard shadow edges, and a muted palette where reds still stand out. The interface follows the same tactile direction, pairing a frameless floating HUD with hand-inked field-sketch icons and a leather ring-bound build notebook.

A continuous atmosphere system runs a 20-minute day/night cycle across four seasons and shifting weather—clear skies, overcast decks, fog, rain with rippling puddles, lightning storms, and settling snow—complete with roof shelter checks and muffled indoor weather audio.

<div class="project-images">
  <img src="/assets/images/projects/Wickhollow/autumn-gas-station.jpg" alt="The gas station and main street during autumn weather in Wickhollow" class="project-image" />
  <p>Town Edge's gas station and main road in autumn colours under an overcast sky.</p>
</div>
<br>
<br>

---

<br>
## Technical Direction and Reflection

Under the hood, Wickhollow is structured around a server-authoritative C# simulation so solo play and future co-op share the same state model. Tree felling, boulder mining, dynamic navigation rebaking, palisade damage states, and persistent container inventories are all backed by automated unit tests and headless simulation checks.

This is my main active game project right now. Building a full vertical slice—from custom stylized rendering and spatial audio to tactile UI and AI-assisted asset pipelines—has been a great way to keep gameplay feel and engineering discipline moving forward together.
