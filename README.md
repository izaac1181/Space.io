# WAYFARER

A small, browser-based 3D survival game on the hostile planet Borg. Start a new universe to watch the mission-recording intro, then scavenge minerals, maintain your suit, and repair the stranded starship.

## Run

Open `index.html` in a modern browser. The game loads Three.js from jsDelivr, so an internet connection is needed to start it. Universes and their recovery points are stored in the browser's local storage. Creating a universe does not erase existing ones.

On iPhone and other touch devices, touch controls are enabled automatically. Use the title-screen toggle to change the preference; while playing on a touch-capable device, the HUD also keeps a toggle available.

## Controls

- **W / A / S / D** — move
- **Mouse** — look around (click the scene to capture the cursor)
- **Shift** — sprint
- **Space** — jetpack
- **Left click** — mine a mineral deposit in the crosshair
- **E** — interact with the ship or signal beacon
- **F** — replenish life support with ferrite
- **Q** — restore the hazard seal with ion crystals
- **R** — spend an ion crystal to recharge the jetpack and laser
- **Escape** — open recovery points and release the cursor

With touch controls enabled, move with the left virtual joystick, drag on the right side to look, and use the on-screen buttons for jetpack, mining, interaction, suit systems, and sprint.

The recorder automatically saves every minute, keeps the latest 12 recovery points per universe, and also records important repair progress. Continue from the title screen to choose a saved universe. If life support or the hazard seal runs out, choose a recovery point from the death screen.
