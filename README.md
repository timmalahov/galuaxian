# GaLuaxian
Scrolling shooter game for EdgeTX/OpenTX radios

![tg_image_245513412](https://user-images.githubusercontent.com/61071739/210536020-fd2888df-b61d-4dfa-be3f-279537ed3778.jpeg)

## Ethos Port (new)

An Ethos-native system tool version now lives in:

- `src/gulaxian`

Key files:

- `src/gulaxian/main.lua`
- `src/gulaxian/game.lua`
- `src/gulaxian/gfx/*`

The original EdgeTX/OpenTX script is still kept in `GAMES/`.

### Ethos install (manual)

Copy `src/gulaxian` to your radio/simulator scripts root so you get:

- `/scripts/gulaxian/main.lua`

Ethos tool notes:

- Settings UI uses Ethos forms (open with long `Enter` on home screen).
- Settings + best score persist in `/scripts/gulaxian/gulaxian.cfg` (no `storage.*` dependency).

### Ethos deploy + simulator (VS Code)


This repo now includes deploy scripts and tasks:

- `.vscode/scripts/deploy.py`
- `.vscode/tasks.json`
- `.vscode/launch.json`
- `deploy.json`

Default simulator target:

- `simulator/X20S_FCC/scripts/gulaxian`

Use the VS Code task/debug entry:

- `Deploy & Launch [SIM]`


# Table of contents

- [Installation](#installation)
- [How to Play](#how-to-play)
- [Controls](#controls)
- [Settings](#settings)
- [Gamplay](#gamplay)

# Installation
[![Button Shield]](https://github.com/timmalahov/galuaxian/releases/download/v1.1.0/GaLuaxian.zip)
- Download the `GAMES` folder from this repo (_hint: use the button above_)
- Put it anywhere on your SD card. I recommend the `SCRIPTS` folder.
  - If you want it to be available in the SYS/TOOLS menu (e.g. on Radiomaster TX16s), you can put content of `GAMES` folder at `/SCRIPTS/TOOLS/`

# How to Play

- Open `SYS` or `/any_folder_you_placed_GAMES_folder_in/GAMES and select "Galuaxian"
- Shoot 'em up!

# Controls

- Move the ship with your `ail` and `ele` inputs (for Mode 2 radios it's the right gimbal stick)
- Short press [Enter] to start the game
- Long press [Enter] while on home screen to go to settings
- Short press [BACK] to, well, go back, like exit to the menu from settings or gameplay

# Settings
- **Low FPS** - Lower FPS might help on devices with LCD that might not be perfect to display dynamic pictures
- **Target side motion** - Whether enemy should strafe or go in straight trajectory
- **Fancy projectile** - More sophisticated looking projectiles
- **Easy mode** - Fewer enemies with lower speed
- **Low Quality** - Primitive renders instead of bitmap pictures. On older devices turned on by default and cannot be changed.
- **Background** - Select background image (`back.png`, `back2.png`, `back3.png`)

# Gamplay
- This is an infinite scrolling shooter
- You hit enemy - you get a point
- Enemy gets across the screen - you loose a point
- You get hit by the enemy - you loose


:warning: _Everything you do is at your own risk_


[Button Shield]: https://img.shields.io/badge/Download-37a779?style=for-the-badge
