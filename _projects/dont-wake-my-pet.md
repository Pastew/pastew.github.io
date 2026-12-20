---
title: "Don't Wake My Pet: Draw the Symbols"
date: 2025-12-01
when: "December 2025"
youtube: RQsTJSW7AfQ
short: "Draw the symbols you see on crawling spiders to send them away before they wake up your pet."
tags: ["Meta competition", "Horizon Worlds", "TypeScript", "Gesture recognition"]
links:
  - { label: "Devpost", url: "https://devpost.com/software/signs-tqbvfs" }
  - { label: "Play Game", url: "https://horizon.meta.com/world/812408755299844/" }
---

### About

Our entry for the Meta Horizon Creator Competition: Mobile Innovation. Meta Horizon Worlds is Meta's platform for social games, playable in VR, on mobile and in a browser.

You are your pet's Sleep Guardian. Spiders crawl towards your sleeping pet, each one with a symbol on it. Draw the symbol with your finger to send the spider away before it reaches the pet.

The main challenge was recognizing drawn symbols fast and reliably on a phone. I took the $1 Unistroke Recognizer and ported it to TypeScript.

### Gameplay

- 3 spider types (1-3 HP) and 8 symbols, from easy to hard
- A boss at the end of each phase; spiders spawn more often and move faster over time
- 12 pets (2 free, 10 to unlock with coins) and 12 maps, each with its own music
- Leaderboards, quests, daily coin rewards and a limited-time Christmas mode
- Made mainly for 2-player co-op, but you can play solo too

### Tech info

- Meta Horizon Worlds, TypeScript
- Symbol recognition based on the $1 Unistroke Recognizer, ported to TypeScript
- Portrait mobile controls: tap + drawing gestures, haptic feedback
- Progression system: pets, maps, quests, daily rewards

### Credits

- Me (@pastew) - programming, game design
- @mtobj - gfx, sfx, vfx, video, presentation, marketing
