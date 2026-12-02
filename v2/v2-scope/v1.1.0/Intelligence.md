In v1.1.0, the only part of the *Intelligence* pillar that will be improved is what the stickfigure can do and how it chooses what to do.
Unlike v1.0, which only used a basic *Utility AI*, we will use our own system while still incorporating *Utility AI*. Introducing:

# **Hybrid Behavior Arbitration**

**Hybrid Behavior Arbitration** (or HBA) is the name of our decision system, which combines two systems (which is why it is called "Arbitration").
## Internal Decision

A decision made internally: what the stickfigure *wants* to do, not necessarily what it will actually do
(`stickfigure.desired_state`). It is determined through a hierarchy:

### **Objective**

Instead of automatically choosing states, the stickfigure chooses an objective. Examples include *Rest, Go to, Play,* and *Explore*.

After choosing an objective, the stickfigure determines the steps needed to accomplish it. Objectives may contain other objectives as part of those steps. For example:

- Main objective: Rest
  1. Choose a place to rest
  2. Go to the place
  3. Choose to sit or sleep.
  4. Sit or Sleep

These objectives can contain other objectives as well, and so on.
**Note:** The technical details of how this system will work are still under discussion (a discussion with myself :>)

### Desired State

This is the state the stickfigure *wants* to be in, as opposed to the state it is actually performing
(`stickfigure.actual_state`). It is defined by the objective.

### Desired and current state details

`stickfigure.desired_state_detail` and `stickfigure.state_detail` describe the state in greater detail. In other words, they identify what mini-action the stickfigure is performing alongside `stickfigure.actual_state`. Examples include looking at something or shaking its hands.


<hr> 

## Environmental Interference

After the stickfigure decides what to do, the second system takes over. It evaluates whether the stickfigure can perform the desired action. For example, the stickfigure may want to walk but be falling. It can then choose another objective or action, such as finding a safe place to land.
This system is separate from the stickfigure's perception.


**Note:** As mentioned above, the technical implementation of this system has not yet been decided.