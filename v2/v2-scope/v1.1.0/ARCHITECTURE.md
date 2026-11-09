# v1.1.0 Architecture

This document defines the architecture for the first v2 milestone, focusing on the core structure of Polytes' decision-making and behavior systems.

## Overview

The architecture is organized around three main pillars:

- Animation and Physics
- Intelligence
- OS Integration

The work in this release is centered on making the stickman feel more alive and responsive while preserving a clean separation between intention, perception, and action.

## Core system flow

1. **Perception** gathers information from the environment.
2. **Internal Decision** selects an objective based on needs, context, and available information.
3. **Environmental Interference** evaluates whether the chosen action is physically or situationally possible.
4. **Behavior Arbitration** reconciles intention and constraints into the current state and state details.
5. **Animation and Motion** translate that state into movement and expression.

## Key concepts

### Internal Decision

Handles the stickman's goals and motivations. It chooses what the stickman wants to do before considering whether the environment allows it.

### Environmental Interference

Acts as a constraint layer. It can block, delay, modify, or redirect an intended action when the environment or physical conditions make it impossible or unsafe.

### Behavior Arbitration

The central layer that combines intention, constraints, and context into a final behavior plan.

## Release focus

The architecture in v1.1.0 aims to establish the foundational relationship between:

- objectives and needs,
- perception and stimuli,
- current state and animation output,
- environment constraints and decision-making.

This release should clarify the necessary abstractions without forcing a final implementation model too early.
