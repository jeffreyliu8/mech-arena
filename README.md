# Ironbound: Mech Arena

![Ironbound arena concept art](assets/rustline-arena.jpg)

**Ironbound** is a single-file browser prototype about commanding a five-mech squad in a top-down arena. Pilot one mech at a time, switch to a reserve after a takedown, and help your squad control the Rustline Mega-Yard.

> The images in this README are concept art made for the project, not screenshots captured from gameplay.

## At a glance

- **5v5 matches** against AI-controlled mechs, with five-minute rounds.
- **Build a hangar** of mechs and weapons, then equip up to five mechs for a match.
- **Capture the center beacon** and use missile or sniper turrets to turn the fight.
- **Distinct mech abilities**, including Wraith’s laser, Lancer’s explosive bomb, and Aegis Colossus’s Burrow Hunter Mines.
- **Collect and upgrade** mechs and weapons through the hangar and shop.
- **Local save data** stored in your browser with `localStorage`; there is no account or server setup.

## Ultimate mechs

![Aegis Colossus and Gravewarden Atlas concept art](assets/ultimate-mechs.jpg)

- **Aegis Colossus** launches groups of three Burrow Hunter Mines. The mines stay visible to your squad, hide from enemy mechs, then surface and chase a nearby target.
- **Gravewarden Atlas** is a mobile mortar that launches five wall-passing missiles in sequence.

## Play locally

The game has no build step or external runtime dependencies. From this folder, start a small local web server:

```sh
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000). You can also open `index.html` directly in a modern desktop browser.

## Controls

| Action | Control |
| --- | --- |
| Move | `W` `A` `S` `D` or arrow keys |
| Aim | Mouse |
| Fire | Click or `Space` |
| Mech ability | `Q` |
| Boost | `V` |
| Zoom | `+` / `−` or mouse wheel |
| Capture a nearby turret | Stay in its zone for 3 seconds |
| Fire a mounted turret | `E` |
| Leave a mounted turret | Hold `C` for 2 seconds |
| Pause | Pause button in the arena |

## Project layout

```text
.
├── index.html                 # Game, styles, and JavaScript
└── assets/
    ├── rustline-arena.jpg     # README concept art
    └── ultimate-mechs.jpg     # Ultimate mech concept art
```

The arena itself is drawn with the HTML canvas. The README artwork is separate and is not needed to run the game.
