# Polytes Docs

This branch is Polytes' idea notebook. No application code belongs here: only concepts, notes, experiments, and planning documents such as the v2 scope.

## What Polytes is

Polytes is a stickman who lives on your computer. The computer is his home: windows, icons, and everything else are simply objects in the house he can interact with.

The entire computer is his world: the operating system, applications, websites, files, and everything else. If it appears on screen, it is part of his environment.

He does not only react to his environment; he interacts with it and can even reshape it. The goal is for him to feel like something truly alive inside the computer.

This describes the long-term direction of Polytes, not what exists today. Whether an idea fits the vision and when it is implemented are separate questions: the first is answered here, the second belongs in the scope documents.

Keep this in mind when writing ideas. A strong idea makes the stickman feel more like someone living in that house.

## The most important rule: this branch is never merged

The Docs branch lives separately from main forever. It is not a feature-in-progress; it is a permanent space for exploration.

That is why the PR base here must be Docs (uppercase D). Git is case-sensitive, and GitHub defaults to main. If you leave the default, the idea will be sent to the project code branch instead of the idea archive. Check the base field before creating the pull request.

## How to access it

```bash
git fetch origin
git switch Docs
```

If you want to read the ideas without leaving the branch you are currently working on, open Docs in a second folder:

```bash
git worktree add ../Polytes-Docs Docs
```

## Read the documentation with Obsidian

For the best reading experience, open this repository folder in [Obsidian](https://obsidian.md/) as a vault:

1. Download and install Obsidian.
2. Select **Open folder as vault**.
3. Choose the repository folder (or `../Polytes-Docs` if you use a worktree).

Obsidian makes it easier to navigate internal links, preview notes, and explore the documentation through the graph view.

## Who can write here

Any developer on the project may contribute. You can:

- edit the ideas directly on the Docs branch, or
- open a pull request with base = Docs if you want someone to review it first.

## How to write an idea

Everyone writes in the same file: Ideas.md. The format does not need to be perfect, and you do not need to be certain. Drop the idea, even an unfinished one, at the end of the file.

Each idea starts with a status in brackets. A new idea enters as [New]:

```md
- [New] Stickman sits down when petted (author: name)
```

## Triage

Developers organize the ideas. When an idea is decided, it is not deleted; its status changes and the text explains where it was moved.

| Status | Meaning |
| --- | --- |
| [New] | Just arrived; no decision yet |
| [Accepted] | Will be done, but not yet |
| [Postponed] | Good idea, but not for now |
| [Implemented] | Already in the code |
| [Rejected] | We decided not to do it, with a reason |

When you change the status, also record the destination:

```md
- [Accepted -> v2-scope.md] Stickman sits down when petted
- [Postponed -> V3] Interaction with browser HTML elements
- [Implemented -> V1.1] Delete a stickman through the Task Manager
```

This way, anyone reading the file months later will know what happened to each idea and where to find the details.

## What does not belong here

- Polytes code; that belongs in main.
- Bugs; a bug belongs in a GitHub issue, not in the idea archive.
