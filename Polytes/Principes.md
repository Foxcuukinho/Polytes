# Polytes Principles

## Objective and vision

Polytes is a stickman who lives on your computer. The computer is his home: windows, icons, and everything else are objects in his house that he can interact with.

His entire world is the computer: the operating system, applications, websites, files, and everything else. If it exists on the computer, it is part of his world.

He does not simply react to his environment; he interacts with it and can even change it. The goal is for him to feel like something truly alive inside the computer, inspired by the stickmen in Alan Becker's animations.

## Pillars

These are the three pillars that guide Polytes' development. Every idea should strengthen at least one of them.

### 1. Animation and physics

This is the most important pillar. No matter how advanced his intelligence becomes, if his animation and physical behavior do not feel alive, Polytes will not feel alive.

- **Animation** defines how Polytes moves and expresses himself through motion.
  - **Procedural Animation** generates and adapts animations dynamically instead of relying only on predefined sequences.
  - **Rig Editor** allows the character's rig to be edited, giving control over its structure and movement capabilities.

- **Physics** defines how Polytes' body behaves physically and interacts with the environment.
  - **Ragdoll** simulates the movement and response of the body through connected parts and physical forces.
  - **Basic Collision** lets Polytes detect and react to collisions with surfaces and other objects.

### 2. Intelligence

This pillar defines Polytes' individual characteristics, internal motivations, and behavioral choices.

- **Personality** defines who Polytes is through traits that influence his behavior and decisions. In V1, these traits are generated from his name, color, and head type. Whether they can change over time is still undecided.
- **Needs** represent Polytes' internal needs, which influence his behavior and decisions. In V1, needs such as stamina and boredom already affect his behavior.
- **Decision** determines what Polytes chooses to do based on his personality, needs, and the current situation. In V1, Utility AI evaluates several factors to choose between idling and walking.

### 3. OS integration

This pillar connects Polytes to the computer environment so he can interact with the system and its interfaces instead of existing as an isolated character on the screen.

- **User Interaction** defines how the user directly interacts with and controls Polytes.
  - **Drag** allows the user to grab and move Polytes while his body reacts to the interaction.
  - **Creator Window** provides an interface for creating and customizing Polytes.

- **System Integration** connects Polytes to the operating system's underlying processes and mechanisms.
  - **Process** defines how Polytes relates to operating-system processes, including the use of a separate process associated with the stickman.

## v2 scope

When we say v2, we refer to all upcoming v1.x.0 releases, not a single update.

The v2 scope consists of 12 subpillars and 12 sub-subpillars distributed across the three main pillars. Each subpillar and sub-subpillar contains multiple features.

Together, these define the full scope of v2 and the features that will be developed across the upcoming v1.x.0 releases.
