# ECHO — The Fading Chorus

*An ocean you cannot see. A world you must learn to hear.*
<h1 align="center">E C H O</h1>

<p align="center">
  <img src="assets/title-screen.gif"
       width="100%"
       alt="Echo animated title screen">
</p>

<p align="center">
  <i>Explore. Listen. Survive.</i>
</p>

## Overview

**ECHO** is an experimental musical exploration, survival and collective intelligence game set in the waters surrounding Iceland.

You play as a whale navigating a dark, three-dimensional underwater environment. Instead of relying on conventional vision, you sing to reveal your surroundings. Every sound sends acoustic waves through the ocean, illuminating particles, reconstructing underwater landscapes and revealing nearby marine life.

As you explore, you encounter other whales with their own melodies, behaviors and social structures. By listening and responding to their songs, you can become part of a pod, transforming solitary exploration into a collective sensory experience.

The ocean is not simply a setting. It is a dynamic environment shaped by currents, geography, marine ecosystems and musical communication.

## Core Concept

**Sound is vision. Music is language. Connection is survival.**

ECHO explores what it might feel like to perceive the world through sound rather than light, and how individual perception can become more powerful through cooperation.

The game combines:

- Musical interaction
- Acoustic 3D reconstruction
- Open-world underwater exploration
- Environmental survival
- Emergent animal behavior
- Collective intelligence
- Ecological simulation

## Getting Started

1. Download the game's HTML file.
2. Open it in a modern web browser.
3. Select **Enter the ocean**.
4. Turn on your sound. Headphones are recommended.
5. Sing, listen, explore and survive.

The game is self-contained and does not require installation or a game engine.

## Controls

| Key | Action |
|---|---|
| W | Swim forward |
| S | Swim backward |
| A / D | Swim sideways |
| Arrow keys | Change viewing direction |
| Mouse drag | Look around |
| Q | Ascend |
| E | Descend |
| R | Turn 180 degrees |
| J | Long-range acoustic pulse |
| K | Medium-range acoustic pulse |
| L | High-resolution acoustic pulse |
| I | Focused whistle |
| H | Listen for whales or replay a melody |
| P | Leave your whale pod |

On-screen controls are also available.

## Acoustic Vision

The underwater world begins largely hidden. Singing sends directional acoustic waves into the environment, revealing its geometry.

Different sounds provide different combinations of range, coverage and detail.

| Sound | Function | Maximum base range |
|---|---|---|
| J | Long-range exploration | 85 m |
| K | Medium-range exploration | 48 m |
| L | Detailed reconstruction | 24 m |
| I | Focused acoustic exploration | 65 m |

Repeated acoustic scans progressively reconstruct the environment through particles and connected meshes.

Static terrain can be mapped over time, while moving animals must be scanned again to reveal their updated positions.

The player must actively participate in perceiving the world.

## Exploring Iceland

The game features a procedurally constructed underwater environment inspired by Iceland's geography and marine ecosystems.

Players can explore:

- Submerged volcanic ridges
- Deep underwater canyons
- Rocky coastal cliffs
- Continental shelves
- Sandy beaches
- Shallow coastal regions
- Open ocean
- Fish-rich underwater habitats

A persistent minimap records exploration around Iceland.

Different coastal regions present different navigational challenges. Some contain steep underwater walls, while others gradually become shallow enough to strand the player.

## Ocean Currents

Four major ocean currents influence movement throughout the environment.

| Current | Characteristics |
|---|---|
| Irminger Current | Warm Atlantic water along southern and western Iceland |
| East Iceland Current | Cold Arctic-influenced water near northeastern Iceland |
| East Greenland Current | Cold southward flow west of Iceland |
| North Icelandic Jet | Deep-water flow along northern Iceland |

Animated arrows on the minimap indicate current direction.

Currents influence the player, fish schools and whale pods. Swimming with a current can increase effective movement speed, while swimming against it requires greater effort.

Current paths and velocities are simplified and exaggerated for gameplay.

## Marine Ecosystem

The ocean contains fish species associated with Icelandic waters, including:

- Capelin
- Atlantic herring
- Atlantic cod
- Haddock
- Redfish
- Wolffish

Fish exhibit different collective movement behaviors depending on their species.

Schooling fish respond to nearby neighbors, ocean currents and environmental boundaries. They continue moving even when they are not visible to the player.

Players must use acoustic scans to locate and pursue edible fish.

## Whale Communication

Other whales inhabit the ocean independently of the player.

They navigate underwater terrain, gather around suitable habitats, travel in groups and communicate through recognizable musical signatures.

Each whale acts as an independent acoustic source, revealing portions of the environment through its songs.

Music is therefore both a navigational instrument and a form of social interaction.

## Joining a Whale Pod

Whale pods have different membership requirements based on the player's health and hunting experience.

| Pod | Health to join | Fish caught | Health required to remain |
|---|---:|---:|---:|
| Atlantic Chorus | 40% | 0 | 25% |
| Northern Harmony | 70% | 5 | 50% |
| Ocean Elders | 90% | 15 | 75% |

When an eligible pod encounters the player, a whale approaches, turns toward the player and sings an invitation melody.

The player must repeat the melody using the four musical controls.

During the first invitation, illuminated buttons guide the player through the correct sequence.

Successfully responding to the invitation establishes membership in the pod.

There is no conventional dialogue tree or recruitment button. Communication happens through music.

## Collective Acoustic Intelligence

Joining a pod fundamentally changes how the player perceives the ocean.

Pod members follow the player while maintaining a coordinated swimming formation and navigating around underwater obstacles.

Each whale produces independent directional acoustic waves from its own position and orientation.

These waves can reveal different parts of the environment simultaneously.

Companion songs feature:

- Independent acoustic origins
- Different scanning angles
- Distinct acoustic colors
- Spatially positioned audio
- Staggered musical responses
- Health-dependent acoustic strength
- Directional coverage on the minimap

All pod members contribute to the same environmental reconstruction.

A solitary whale perceives only a limited portion of the ocean. A pod becomes a distributed sensory network capable of collectively perceiving a much larger environment.

## Cooperative Hunting

Pod members independently search for and pursue nearby edible fish.

They can temporarily leave formation to hunt before returning to the group.

When a companion catches a fish:

- Its own health increases by 15 points.
- The player's health increases by 3 points.
- The collective fish counter increases.

The pod interface displays collective health, individual whale health and hunting statistics.

Collective health is calculated as the average health of all active pod members, including the player.

Personal hunting achievements remain separate from collective achievements.

## Survival

### Health

The player must maintain health while navigating the ocean.

Collisions with obstacles, boats, other whales and hazardous terrain can cause damage.

Eating edible fish restores health.

### Health-dependent perception

Health directly influences the player's ability to perceive the environment.

As health decreases:

- Acoustic range becomes shorter.
- Songs become quieter.
- Environmental illumination becomes weaker.
- Terrain reconstruction becomes less effective.

Poor health can therefore create a feedback loop in which finding food becomes increasingly difficult.

Healthy companions can help compensate through their own acoustic coverage.

### Oxygen

Whales must periodically return to the surface to breathe.

The player has approximately 60 seconds of underwater oxygen.

Warnings appear when oxygen becomes critically low. Returning to the surface replenishes oxygen, while failing to surface results in death.

### Beaching

Sandy coastal regions gradually become shallower as the player approaches land.

The seabed visibly rises toward the surface, eventually transitioning into exposed sand.

Entering dangerously shallow water restricts movement and can leave the player stranded.

A stranded player has approximately 12 seconds to escape toward deeper water.

### Social survival

Pod membership is conditional.

If the player's health falls below the pod's minimum threshold, the player loses membership and access to its cooperative sensory network.

Recovering health and improving hunting performance allows the player to earn membership again.

## Mathematical Foundations

ECHO draws inspiration from mathematical models of collective animal behavior, acoustic propagation and environmental movement.

### Movement through flowing water

An animal's movement relative to the environment combines its swimming velocity with the local ocean current:

**Environmental velocity = Swimming velocity + Current velocity**

This relationship allows animals to drift, resist currents or travel with flowing water.

### Collective animal behavior

Fish schooling and whale formation behavior draw inspiration from local interaction models involving:

- Separation — avoiding collisions with nearby animals.
- Alignment — coordinating swimming directions.
- Cohesion — maintaining proximity to the group.
- Rheotaxis — responding to the direction of flowing water.
- Environmental avoidance — navigating around terrain and hazardous regions.

Complex group movement emerges from the interaction of these individual rules.

### Acoustic perception

The player's acoustic strength is modeled as a function of health:

**Acoustic strength = 0.2 + 0.8 × (Health / 100)**

The effective detection range of a sound is its base range multiplied by acoustic strength.

Companion whales have their own health-dependent acoustic strength, allowing the collective sensory network to remain effective even when individual members become injured.

## Technical Implementation

ECHO is implemented as a standalone browser game using:

- HTML
- CSS
- JavaScript
- Canvas-based 3D projection
- Web Audio synthesis
- Procedural terrain generation
- Particle-based environmental reconstruction
- Dynamic mesh rendering
- Agent-based animal movement
- Directional acoustic simulation

The game runs without an external game engine.

## Scientific and Artistic Inspiration

ECHO is inspired by:

- Cetacean acoustic communication
- Collective intelligence
- Fish schooling and animal flocking models
- Ocean circulation around Iceland
- Icelandic volcanic and underwater geography
- Distributed sensory systems
- Emergent behavior
- Musical interaction and environmental storytelling

The game is an artistic interpretation of these concepts rather than a scientifically calibrated marine simulation.

In particular, its musical echolocation system intentionally combines characteristics of toothed-whale echolocation and baleen-whale vocal communication into a fictional sensory mechanic.

## Design Philosophy

Most exploration games present the world visually and ask the player to navigate it.

ECHO asks the player to participate in constructing their perception of the world.

The environment exists independently, but the player's awareness of it depends on sound, health, movement and relationships with other animals.

The central progression is not simply acquiring more powerful abilities. It is moving from individual perception toward collective perception.

Other whales are not merely companions. They extend the player's ability to understand and survive within the ocean.

## Development Status

ECHO is an experimental, evolving prototype.

Current areas for further development include:

- Real-world Icelandic bathymetric data
- More realistic ocean circulation
- Improved underwater pathfinding
- Species-specific animal behavior
- More sophisticated acoustic propagation and occlusion
- Expanded musical communication
- Dynamic marine ecosystems
- Long-term pod relationships
- Performance optimization
- Gameplay testing and balancing

## Origin

ECHO builds upon **The Fading Chorus**, extending its musical interaction and progressive environmental reconstruction into an open-world underwater survival experience.

At its heart, ECHO is a game about perception, communication, vulnerability and belonging.

*You begin with a single voice. The ocean becomes clearer when others sing with you.*
