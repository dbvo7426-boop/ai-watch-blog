---
title: Anthropic expands the Model Hardware Standard with Arm and HHMI Janelia, with Infineon, AWS and others adopting it
description: The Model Hardware Standard, a specification that lets AI agents safely operate physical devices, now covers fleets and low-power sensors. Anthropic, Arm and Janelia are preparing to open-source it.
pubDate: 2026-12-16
category: claude
type: news
tags: [Anthropic, Claude, Model Hardware Standard, Arm, Robotics, Physical AI]
source: https://www.anthropic.com/news/model-hardware-standard-arm
draft: false
importance: medium
---

Anthropic said it has spent the past year working with HHMI Janelia Research Campus and the compute platform company Arm to bring the Model Hardware Standard (MHS) to a wider range of equipment, from sensors to robots. MHS, still in research preview, is a specification that lets AI agents safely operate physical devices. It gives agents a single interface to control different devices, with safety limits set for each device. Anthropic says companies in life sciences, advanced manufacturing, robotics, aerospace and other fields use it.

**Arm's role.** Arm is a leading co-developer and helped build the standard's networking features. Its work took MHS from single devices to large fleets, so authorized agents can find and operate many devices across a network. On a factory floor, for example, an agent could coordinate robots and cameras from different manufacturers. Arm also extended MHS to devices with limited memory and power: it can run on the chip inside a temperature sensor, letting an agent take readings without a separate relay computer.

**Partner integrations.** Anthropic and Arm have been working with hardware vendors and cloud providers over the past several months.
- **Chips:** Infineon is making its chips compatible with MHS, and NXP Semiconductors is exploring building the standard into the AI software it supplies to device makers.
- **Robots:** Universal Robots, which makes collaborative robot arms, used MHS to let AI agents program its robots while each robot's own safety limits stay in place. It is working toward making MHS available in the software its customers use.
- **Cloud:** AWS is adding MHS support to Strands Agents, its open-source toolkit for building AI agents, so businesses can connect agents to robots and factory machines. Oracle is exploring how MHS could let agents on its cloud coordinate robots in data centers and automated labs.

**Case studies.** Anthropic points to researchers' case studies in drug discovery, neuroscience and quantum computing, which were published when the research preview opened in August 2026.

**Next steps.** During the preview Anthropic is testing and refining MHS with partners. Together with Arm and HHMI Janelia it is preparing to make the standard open source so anyone building hardware can connect devices to AI agents, and says more will follow soon. No release date for the open-source version was given.
