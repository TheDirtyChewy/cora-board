<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" alt="Cora board. The app that steers the agents of Cora OS" width="100%">
</picture>

# Cora board

The board is the app I steer the agents of [Cora OS](https://github.com/TheDirtyChewy/cora-os) with. It shows my day and a card for every agent, on the Mac and on the iPhone.

This repository is a write-up. The code is private, and every screenshot here uses demo data.

![Home: what needs me, and the agents](assets/board-home.png)

## What it does

- **Needs you.** Questions from agents and calendar invitations wait in one list until I answer them.
- **A card per agent.** Each card shows what the agent is doing, its next steps, what it is blocked on and the files it changed. I start an agent from its card.
- **Tasks and calendar.** Today's tasks and the week's calendar sit next to the agents, so planning and delegating happen in one place.

![Team: one card per agent](assets/board-team.png)

![Calendar: tasks and appointments in one week view](assets/board-calendar.png)

## How it is built

- React and TypeScript client, built with Vite
- Node server with no dependencies; live updates over server-sent events
- A small Swift app puts it in the Dock on the Mac; the iPhone pairs with the Mac over Tailscale
- It reads the Cora OS files, Todoist and the calendar, and starts each agent as its own Claude Code session

I started it in August 2026 and it has about 1,700 commits. It grows in rounds: each round starts from what did not work when I used it, coding agents build the changes, and every change is reviewed and tested in a browser before it lands.
