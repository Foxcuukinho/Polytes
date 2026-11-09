# Ideas

Add new ideas at the end of the file. See [README.MD](../README.MD) for statuses and project rules.

---

## Safe Desktop Interaction

- [Postponed] Define what the stickman is allowed to do when an action could harm the user's computer or data. Asking for permission was ruled out because it makes him feel like a program with pop-ups instead of something alive. The direction to explore is to classify each action by what happens if it goes wrong: it can be undone, it loses something the user cannot recover, or it disrupts the user at that moment. Test cases to classify include dragging a desktop icon, closing a window, and sending a file to the trash.

---

## Satisfaction-Driven Utility AI

- [New] The brain evaluates available actions using a Utility AI system that incorporates Maslow's hierarchy of needs. Each action receives a score based on how much it is expected to increase the stickman's Satisfaction. The brain then selects the action with the highest score and sets it as the `desired_state`. These evaluations are not always accurate, so the stickman may misjudge how satisfying an action will be.

---

## Maslow-Inspired Action Hierarchy

- [New] Create a hierarchy of needs inspired by Maslow's model. Actions belonging to higher-priority levels would receive more points in the Utility AI, making them more likely to be selected than actions from lower-priority levels.

---

## Emotion-Reason Balance

- [New] Separate emotion and reason in the brain. When emotion dominates, the Maslow-inspired hierarchy becomes more chaotic and changes the weights of actions in the Utility AI. When reason dominates, the hierarchy becomes more balanced.

---

## Sounds

- [New] Footstep sounds and some animation SFX.
- [New] Some stickmen with custom sounds.

---

## Semantic Names

- [New] Use semantic, descriptive names for internal systems and states so they are easier to understand and maintain.

---

## Parkour Physics

- [New] The stickman should be able to perform parkour with windows and objects using real physics, impulses, and momentum.

---

## Miscellaneous

- [New] When a `.stickfigure` is placed inside a drawing program, it opens an image that can be edited to customize the stickman's appearance.
