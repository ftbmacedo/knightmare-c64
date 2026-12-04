# KNIGHTMARE — Commodore 64

*A Fan Project — Fausto Macedo (2026)*

**English** | [Português (Brasil)](README.pt-BR.md)

**Version 1.0.1 — Complete Game (NTSC)**

[Download the latest release](https://github.com/ftbmacedo/knightmare-c64/releases)

🎮 [Watch the gameplay video on YouTube](https://youtu.be/x2YIjK5o1Y4)

Knightmare, released by Konami in 1986 for the MSX, holds a very special place in my heart. It was the first game I ever played on an MSX during my childhood, and it remains one of the platform's most iconic titles.

Decades later, as a collector and retrocomputing enthusiast, I had the opportunity to become more familiar with the Commodore 64. That's when an idea came to mind: why not bring Knightmare to this machine as well? I thought it would be interesting to see one of my favorite games make its way to another classic 8-bit computer, while preserving as much of the original MSX experience as possible.

In 2026, as Knightmare celebrates its 40th anniversary, that idea has become a Commodore 64 adaptation.

Development began with an initial Commodore 64 adaptation created with the assistance of Claude, an AI developed by Anthropic, using resources from the Knightmare recreation written in MMBasic by Leonardo Nicolas for the Colour Maximite 2 as a starting point.

The project then went through an extensive process of development and refinement with the help of ChatGPT, developed by OpenAI. Using the original MSX ROM and its Z80 disassembly as the primary references, countless corrections, reimplementations, graphical improvements, music and sound effect adaptations, as well as extensive testing and comparisons with the original game, were carried out. The goal has always been to achieve the highest possible level of fidelity while respecting the capabilities and limitations of the Commodore 64 hardware.

The project reached version 1.0.0 on November 30, 2026. Version 1.0.2, released on December 3, 2026, introduces graphical improvements, gameplay refinements, performance optimizations and bug fixes.

What began as a personal experiment has finally become a complete game. Forty years after its original release, Popolon's adventure can now be experienced from beginning to end on the Commodore 64.

This is a personal, non-commercial fan project, created out of admiration for Konami's original work and the simple pleasure of bringing one of the MSX's greatest classics to another 8-bit platform.

I hope you enjoy playing this adaptation as much as I enjoyed — and challenged myself — developing it!

Fausto Macedo

## Development Effort

- **Development started:** October 27, 2026
- **Development completed:** November 30, 2026
- **Development period:** 35 days
- **Estimated personal dedication:** 250 hours
- **Estimated AI-assisted development, analysis and testing:** 100 hours

These figures are approximate estimates, reflecting an intensive collaboration between human creativity, technical judgment and artificial intelligence. The estimated periods may overlap.

## What's New in Version 1.0.1

- Improved Ghost, Zombie, Bat and Fire Monster sprites.
- Corrected enemy shadows and death animations.
- Fixed projectile collision during the Stage 1 boss battle.
- Improved Stage 7 boss speed and respawn positions.
- Corrected reward collection and river crossing in Stage 6.
- Improved enemy wave distribution and performance in Stage 6.
- Added Turbo Fire mode.

## Controls

- **Joystick (Port 2):** Move and fire.
- **F1:** Pause / Resume.
- **T:** Enable / Disable Turbo Fire.

When Turbo Fire is enabled, holding down the joystick fire button causes Popolon to fire continuously, reducing repetitive effort and joystick wear.

Version 1.0.1 passed extensive regression testing across all eight stages using VICE 3.9 NTSC, with both virtual IEC and true drive emulation.

## Compatibility

Developed for the Commodore 64 NTSC, with testing performed using the VICE emulator and original Commodore 64 hardware.

Compatibility with PAL systems has not yet been verified.

## Distribution Format

Starting with version 0.4.0, the project is distributed exclusively in D64 format (Commodore 1541 disk image).

Due to the growing size of the game and the Commodore 64's 64 KB RAM limitation, a new disk-based loading architecture has been implemented. Individual stage resources are loaded from disk as needed, allowing more efficient memory management.

This architecture makes it possible to experience all eight stages of the complete game on a single disk image.

Previous releases remain available for historical purposes.

## Credits and Acknowledgments

- **Konami** — Creator of the original Knightmare for MSX (1986).
- **Leonardo Nicolas** — MMBasic recreation whose resources served as the starting point for this adaptation.
- **Claude (Anthropic)** — Initial Commodore 64 adaptation.
- **ChatGPT (OpenAI)** — Development, refinements, bug fixes, and feature implementation.
- **Fausto Macedo** — Project concept, coordination, testing, validation, and development direction.

Independent, unofficial, non-commercial fan project.

MMBasic recreation for the Colour Maximite 2:
[https://github.com/leonicolas/knightmare-cmm2](https://github.com/leonicolas/knightmare-cmm2)

## Screenshots

### Title Screen
![Knightmare C64 Title Screen](screenshots/title.png)

### Gameplay
![Knightmare C64 Gameplay](screenshots/gameplay.png)

### River Bridge
![Knightmare C64 River Bridge](screenshots/bridge.png)

### Stage 1 Boss
![Knightmare C64 Stage 1 Boss](screenshots/stage1-boss.png)

### Stage 2 — Gameplay
![Stage 2 Gameplay](screenshots/stage2_gameplay.png)

### Stage 2 — Robots
![Stage 2 Robots](screenshots/stage2_robots.png)

### Stage 2 — Skeletons
![Stage 2 Skeletons](screenshots/stage2_skeletons.png)

### Stage 2 — Boss Battle
![Stage 2 Boss](screenshots/stage2_boss.png)

### Stage 3 — Gameplay
![Stage 3 Gameplay](screenshots/stage3_gameplay.png)

### Stage 3 — Spiral Enemies
![Stage 3 Spiral Enemies](screenshots/stage3_spirals.png)

### Stage 3 — River and Bridges
![Stage 3 River and Bridges](screenshots/stage3_river.png)

### Stage 3 — Boss Battle
![Stage 3 Boss](screenshots/stage3_boss.png)

### Stage 4 — Gameplay
![Stage 4 Gameplay](screenshots/stage4_gameplay.png)

### Stage 4 — Demons
![Stage 4 Demons](screenshots/stage4_demons.png)

### Stage 4 — River and Bridges
![Stage 4 River and Bridges](screenshots/stage4_river.png)

### Stage 4 — Boss Battle
![Stage 4 Boss](screenshots/stage4_boss.png)

### Stage 5 — Gameplay
![Stage 5 Gameplay](screenshots/stage5_gameplay.png)

### Stage 5 — Ghosts
![Stage 5 Ghosts](screenshots/stage5_ghosts.png)

### Stage 5 — Yellow Enemies
![Stage 5 Yellow Enemies](screenshots/stage5_yellowfaces.png)

### Stage 5 — Boss Battle
![Stage 5 Boss](screenshots/stage5_boss.png)

### Stage 6 — Gameplay
![Stage 6 Gameplay](screenshots/stage6_gameplay.png)

### Stage 6 — Sorcerers
![Stage 6 Sorcerers](screenshots/stage6_sorcerers.png)

### Stage 6 — Zombies
![Stage 6 Zombies](screenshots/stage6_zombies.png)

### Stage 6 — Boss Battle
![Stage 6 Boss](screenshots/stage6_boss.png)

### Stage 7 — Deck
![Stage 7 Deck](screenshots/stage7_deck.png)

### Stage 7 — Gameplay
![Stage 7 Gameplay](screenshots/stage7_gameplay1.png)

### Stage 7 — Enemies
![Stage 7 Enemies](screenshots/stage7_gameplay2.png)

### Stage 7 — Boss Battle
![Stage 7 Boss](screenshots/stage7_boss.png)

### Stage 8 — Gameplay
![Stage 8 Gameplay](screenshots/stage8_gameplay.png)

### Stage 8 — Final Boss
![Stage 8 Final Boss](screenshots/stage8_boss.png)

### Victory
![Victory Screen](screenshots/stage8_beaten.png)

### Game Ending
![Game Ending](screenshots/stage8_end.png)
