# Decision (Behavior Arbitration)

Unlike V1, which relied solely on Utility AI for decision-making, V2 will use a custom decision system that also incorporates Utility AI. Decision-making is divided into two systems: Internal Decision (I.D.) and Environmental Interference (E.I.). They are explained below.

## Internal Decision

This represents what the stickman intrinsically wants to do, regardless of what it can or cannot do at that moment. To allow greater dynamism, it is organized as a hierarchy.

### Objective

First, the stickman chooses an objective based on its needs and the surrounding environment. Some examples are:

- Go to a place
- Rest
- Play

Objectives can contain parameters that specify how or where they should be carried out. For example:

- Go to: _Window_
- Rest: location: _Taskbar_; posture: _Sitting_

Additionally, an objective may define a sequence of states or sub-objectives that guide the stickman toward its main goal.

**Example:**

- **Main objective:** _Rest_
- **Sequence of sub-objectives:**
  1. _Go to Window_
  2. _Sit on Window_

### State

States represent what the stickman is currently doing, such as walking, standing still, sitting, or climbing. They are the actions performed to achieve its objectives.

## Environmental Interference

In short, the E.I. checks whether the stickman can do what the I.D. decided, taking into account its physical state and current conditions.

For example, if it wants to rest but is falling, the E.I. interferes with the decision and prevents it from resting at that moment. It can also set a new objective to handle the situation, such as _Fall safely_.

It is important to distinguish Perception from the E.I.: Perception represents what the stickman perceives from its surroundings, while the E.I. deals with physical conditions that affect it involuntarily and the limitations those conditions impose on its actions.
