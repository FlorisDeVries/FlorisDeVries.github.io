---
layout: project
id: geevor_to_portheras
title: Geevor to Portheras
summary: A walkable Unreal Engine 5 recreation of Cornwall's West Penwith coast built from real LIDAR and OpenStreetMap data
platform: PC · Unreal Engine 5, Python, Blender
logo: assets/images/projects/GeevorToPortheras/coast-towards-geevor.jpg
date: 2026-12-05
start_date: 2026-11-12
end_date: 2026-12-05
---

## Project Overview

**Geevor to Portheras** is a walkable, true-to-life 3D recreation of a 2.3 × 2.3 km stretch of Cornwall's West Penwith coast in **Unreal Engine 5**—covering Geevor tin mine, Pendeen and Lower Boscaswell, Pendeen Watch lighthouse, and the South West Coast Path down into Portheras Cove.

The project was built as a personal surprise gift: a guided coastal walk through familiar holiday landmarks that someone who knows the area by heart could explore at walking height on a TV, stepping through seven recognizable spots along the 2.6 km route and walking freely at each.

<div class="project-images">
  <img src="/assets/images/projects/GeevorToPortheras/coast-towards-geevor.jpg" alt="Unreal Engine 5 view along the West Penwith cliffs looking towards Geevor tin mine" class="project-image" />
  <p>Looking southwest along the coastal cliffs from near Pendeen Watch towards Geevor tin mine, rendered in Unreal Engine 5.</p>
</div>
<br>
<br>

---

<br>
## From Real Survey Data to Unreal Engine 5

The pipeline began in an earlier Godot prototype that proved the geospatial workflow before moving to **Unreal Engine 5** for realistic terrain, lighting, coastal foliage, and water:

- **Terrain and horizon:** High-resolution **Environment Agency LIDAR** digital terrain and surface models (reprojected on the British National Grid) drive the core 2.3 × 2.3 km landscape, seamlessly surrounded by coarser real-world elevation data out to the horizon.
- **Automated Python data pipeline:** Custom Python scripts fetch, align, and process **OpenStreetMap** footprints, roads, coastal paths, Cornish stone hedges, field boundaries, streams, and land-cover layers into Unreal-ready heightmaps, weightmaps, and placement datasets.
- **Hand-crafted hero landmarks:** Key places along the walk—including Pendeen Watch lighthouse and its foghorn station, village cottages and dry-stone lanes, and the footbridge, granite steps, and boulder-strewn stream mouth at Portheras Cove—were modelled in **Blender** and verified side-by-side against real photographs from matching camera angles.

<div class="project-images">
  <img src="/assets/images/projects/GeevorToPortheras/pendeen-watch.jpg" alt="Pendeen Watch lighthouse and coastal walls recreated in Unreal Engine 5" class="project-image" />
  <p>Pendeen Watch lighthouse, foghorn house, and whitewashed perimeter walls overlooking the Atlantic.</p>
</div>
<br>
<br>

---

<br>
## Photo-Matched Verification and Presentation

Because the bar was personal recognition rather than generic scenery, every major landmark was checked with automated in-engine camera captures rendered from the exact viewpoints of reference photographs. Contact sheets tracked both visual fidelity and frame-time budgets across all 8 compass headings at each stop so the final build ran smoothly at 1080p when streamed to a living-room TV.

Even the opening menu was tailored for the presentation: it starts from a favourite painting of the view from Pendeen Watch towards Geevor and transitions smoothly into the live rendered coastline at the spot where it was painted.

<div class="project-images">
  <img src="/assets/images/projects/GeevorToPortheras/portheras-steps.jpg" alt="Granite steps descending toward Portheras Cove beach in Unreal Engine 5" class="project-image" />
  <p>The granite steps descending past the valley stream onto Portheras Cove beach.</p>
</div>
<br>
<br>

---

<br>
## Reflection

Recreating a real place you know well is a completely different challenge from designing a fictional level—small details like the angle of a stone wall, the height of coastal heather, or the way steps meet a boulder pile stand out immediately when you have walked there in real life.

Combining geospatial Python tooling, Blender landmark modelling, and Unreal Engine 5's lighting and landscape tools let me turn raw elevation tiles and holiday photos into a recognizable, walkable piece of Cornwall in under a month.

### Data Credits

- Environment Agency LIDAR (Open Government Licence v3.0): © Environment Agency copyright and/or database right 2022. All rights reserved.
- Map data © OpenStreetMap contributors, ODbL 1.0.
