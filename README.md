<p align="center">
  <img src="assets/logo.svg" width="96" alt="hud4me logo: a spade made of five blue bars">
</p>

<h1 align="center">hud4me</h1>

<p align="center">
  <strong>A poker HUD for live games: log every action with your thumb, see how each player plays.</strong>
</p>

<p align="center">
  In development, no public release yet · Source code is private
</p>

<p align="center">
  <img src="assets/hand-entry.gif" width="320" alt="A full hand recorded in hud4me with swipes on the action wheel, up to an all-in and showdown">
</p>

Online players have software that reads the hands for them. At a real table, nothing does. hud4me is a phone app for No-Limit Texas Hold'em games between friends or in a club: you swipe each action as it happens, and the app turns the hands into statistics on every player.

## Screenshots

| Live table | Player profile | Saved players | Home |
| :---: | :---: | :---: | :---: |
| <img src="assets/table.png" width="200" alt="Live table with eight players, their statistics and the action wheel"> | <img src="assets/player.png" width="200" alt="Player profile with eight statistics, notes, colour and icon"> | <img src="assets/players.png" width="200" alt="List of saved players with their colour, icon and number of hands"> | <img src="assets/home.png" width="200" alt="Home screen with the last session and personal statistics"> |

_All players are fictional and their hands are simulated. Every statistic is unlocked in these captures._

## Key features

- **One-thumb hand entry.** A large wheel keeps fold, check/call and bet/raise in the same place at all times. Swipe or tap to play, hold to go all-in, undo any step.
- **28 statistics per player**, from VPIP and preflop raise to 3-bet, C-bet, steal and showdown. You choose which ones appear at the table, up to 8, and in what order.
- **Automatic player profiles** (tight, regular, maniac and others) after 30 hands, each with its own colour.
- **Tables of 2 to 10 players**, who can join or leave mid-session. Sit-outs, straddles and dead buttons are handled.
- **Players remembered between sessions**, with their notes, icon and all-time numbers.
- **Local only.** No account and no server: the data stays on the device, and the app works offline.
- **Built-in guide** explaining what each statistic measures, in English and French.

## Architecture

```mermaid
flowchart TD
    UI["UI<br/>React screens, action wheel"] --> APP["Application<br/>session store, use cases, ports"]
    APP --> DOMAIN["Domain (pure TypeScript)<br/>hand engine, statistics, profiles"]
    INFRA["Infrastructure<br/>adapters for the ports"] -. implements .-> APP
    INFRA --> DB[("IndexedDB<br/>on the device")]
    INFRA --> DEVICE["Device features<br/>haptics, brightness, keep awake"]
```

The same code runs in the browser and in the Android app. Each device feature has a native version and a web version or fallback.

## Tech stack

| Area | Tools |
| :--- | :--- |
| Language | TypeScript, strict mode |
| Interface | React 19, Tailwind CSS 4, Lucide icons |
| State and validation | Zustand, Zod |
| Storage | IndexedDB through Dexie |
| Mobile and web | Capacitor 8 (Android), installable PWA |
| Build and tests | Vite, Vitest, Testing Library |

## Technical choices

### 1. Store hands, never counters

- **Problem:** with running counters, one correction or one missed update makes every number wrong for good.
- **Solution:** each hand is saved as a sequence of actions, and every statistic is recomputed from those hands. Undo replays the hand without its last action, so the numbers always match the history.
- **Trade-off:** more computing than reading a total. Since a saved hand never changes, its contribution is cached and calculated only once.

### 2. Stay honest with small samples

- **Problem:** a player who raises 2 hands out of 3 is not a "67% raiser", but that is what a raw percentage says.
- **Solution:** percentages are smoothed towards a typical value (beta-binomial smoothing) and fade when they rest on few situations. The player profile shows the real count behind each one.
- **Trade-off:** a truly unusual player takes a little longer to stand out, and the typical values are estimates for live games.

### 3. Keep the poker rules free of any framework

- **Problem:** all-ins, straddles, dead buttons and heads-up play create many edge cases that are painful to test through a screen.
- **Solution:** the rules live in a pure module with no access to React, the browser or the phone. A separate compiler setup and a test enforce this. More than 2,000 randomly generated hands check that the rules hold.
- **Trade-off:** more structure to maintain, with an interface and an adapter for each outside service.

### 4. Record actions, not amounts

- **Problem:** at a live table there are only a few seconds to record a decision without slowing the game.
- **Solution:** three fixed zones and short swipes. Only the label changes, so CALL becomes CHECK in the same spot, and swipes too short or too vague are ignored.
- **Trade-off:** no bet sizes, pots or winnings. The statistics describe how people play, not how much they win.

## Status

hud4me is in active development. The live table, statistics, player profiles and guide work today in the browser and in a trial Android build. It is not on any app store yet.

This repository is a showcase: **the source code is private**, and no licence is granted to reuse the images or text.

---

Built by **Julien Vigneron**, French freelance developer · [dev4.me](https://dev4.me)
