# WAYFARER

A small, browser-based 3D survival game on the frozen planet Borg. Explore an endlessly generated snowy landscape of towering, regular ice cliffs, mineral-lined caves, and scattered frosted trees. Textured snow and ore bring the terrain to life as day and night pass and clear skies give way to snow and blizzards. Harvest carbon- and oxygen-bearing plants, hunt peaceful wildlife for biomass, maintain your suit, and repair the stranded starship. Wildlife wanders and collides with the player and ship; hard falls damage vital integrity.

## Run

Open `index.html` in a modern browser. The game loads Three.js from jsDelivr, so an internet connection is needed to start it. Universes and their recovery points are stored in the browser's local storage. Creating a universe does not erase existing ones.

On iPhone and other touch devices, touch controls are enabled automatically. Use the title-screen toggle to change the preference; while playing on a touch-capable device, the HUD also keeps a toggle available.

## Controls

- **W / A / S / D** — move
- **Mouse** — look around (click the scene to capture the cursor)
- **Shift** — sprint
- **Space** — jetpack (cannot thrust at zero charge)
- **Avoid hard falls** — high-speed landings damage vital integrity
- **Left click** — mine a mineral deposit in the crosshair
- **Left click** — also harvest alien plants or hunt passive wildlife
- **E** — interact with the ship or signal beacon
- **I** — open or close your inventory
- **1–6** — select a hotbar slot
- **F** — replenish life support with oxygen spores or ferrite
- **Q** — restore the hazard seal with ion crystals
- **R** — spend an ion crystal to recharge the jetpack and laser
- **Escape** — open recovery points and release the cursor

With touch controls enabled, move with the left virtual joystick, drag on the right side to look, and use the on-screen buttons for jetpack, mining, interaction, suit systems, inventory, and sprint. The hotbar and inventory button are also available while playing.

The recorder automatically saves every minute, keeps the latest 12 recovery points per universe, and also records important repair progress. Continue from the title screen to choose a saved universe. If life support or the hazard seal runs out, choose a recovery point from the death screen.
