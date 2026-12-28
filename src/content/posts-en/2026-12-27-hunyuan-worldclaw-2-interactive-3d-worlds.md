---
title: "Tencent presents WorldClaw 2.0, a multi-agent system that generates interactive 3D worlds"
description: "Tencent Hunyuan3D published the project page for WorldClaw 2.0. It builds terrain, objects and moving characters from text, a visual reference or coarse 3D geometry, then runs physics. No code or weights are listed."
pubDate: 2026-12-27
category: hunyuan
type: news
tags: [Hunyuan, Tencent, Hunyuan3D, WorldClaw, 3D, Research]
source: https://github.com/Tencent-Hunyuan/Hunyuan3D-WorldClaw
draft: false
importance: low
---

Tencent Hunyuan3D announced WorldClaw 2.0 on December 27, 2026, following WorldClaw 1.0 in August. It is a multi-agent framework that generates interactive 3D worlds from text, a visual reference or coarse 3D geometry. Users can walk through a scene, rearrange objects and simulate how characters interact with their surroundings.

## How it works

1. **World scripting:** A planner updates a shared script each round, recording who acts, where, and with which objects.
2. **Scene generation:** Agents build the terrain and place objects. Assets come from Hunyuan3D meshes, Tencent's internal game asset library, or modeling code the agents write.
3. **Character animation:** Motion is fitted to each character's anatomy, so feet meet the ground and hands reach objects.
4. **Physical simulation:** Objects receive mass, collision shapes and joints, and MuJoCo runs the physics.

Demos include nine generated landscapes and a simulated smart home where a robot does chores.

## Availability

The repository lists the project page and paper as released, but the arXiv link still has the same number as the 1.0 paper. It lists no code or model weights for 2.0. The license, release plans and quantitative results are undisclosed on the pages. A December 28 note says a Hunyuan3D MCP Creative Workshop is coming soon, without details.
