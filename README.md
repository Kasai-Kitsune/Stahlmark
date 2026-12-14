# STAHLMARK

A raycasting FPS. Quake-esque movement on a Wolfenstein-esque engine. Arcade-style scoring and procedurally generated ring-based rooms.

> **Status: 2.0 Beta!!**
> Core loop is playable, has a semblance of balance. Four enemy types are implemented, along with room-specific environment textures and loot generation. Expect some bugs (although it's gotten a lot better since alpha). Still (slowly) working on more content.

[**Play STAHLMARK**](https://kasai-kitsune.github.io/Stahlmark/)

---

## Controls

**Desktop**
- `WASD` or arrow keys to move
- Mouse to look (pointer lock)
- Left click to fire (hold for automatic fire)
- `1`, `2`, `3` to switch weapons
- `E` to interact
- `ESC` to pause / settings
- `F` to toggle fullscreen

**Mobile (landscape only)**
- Left side: virtual joystick for movement
- Right side: drag to look
- On-screen fire button
- On-screen weapon selector
- Interaction button when near an object

---

## What's Working

- Raycaster renderer (640×360 internal resolution, 320 rays, 60° FOV) with vertical camera pitch.
- Quake-style movement, acceleration, and collision.
- HUD: HP, armor, ring counter, score, ammunition, and reticle.
- Dynamic minimap showing walls, locked doors, and enemies.
- Procedurally generated expanding ring-based room grid.
- Four room types: start rooms, arenas, gauntlets, and caches.
- Ring progression and door-lock system. Entering a room locks its exits; clearing it unlocks sideways and outward routes while keeping the inward route locked.
- Hitscan weapon firing with individual damage, fire rates, and ammunition.
- Three weapons: Nåde (pistol), Gungnir (bullpup AR), and Klarhet (sniper).
- Four enemy types with distinct behaviors: Krabbe, Bulwark, Skytter, and Nachzehrer.
- Enemy armor and player armor systems.
- Skytter ranged attacks with predictive aiming and visible attack windup.
- Nachzehrer loitering-punishment system.
- Cache room loot generation with a weighted budget system (ammo, health, and armor pickups scaled by rarity and cost).
- Interactable alien technology loot cubes.
- In-game pause menu, sensitivity setting, fullscreen, and unstuck function.
- Debug menu (room clearing, enemy spawning, and loitering adjustment). Proud to say the game isn't reliant on it anymore.
- Background soundtrack and individual weapon, enemy, and room sound effects.
- Textured environments:
  - Standard industrial walls and floors in start rooms and arenas.
  - Reinforced industrial textures in gauntlets.
  - Alien technology textures in caches.
  - Separate door textures.
  - Textured floors and ceilings.
  - Wireframe rendering retained as a fallback when textures fail to load.

---

## Room Types

| Room | Contents |
|---|---|
| Start | Safe starting room |
| Arena | 1 Krabbe, 1 Bulwark |
| Gauntlet | 1 Bulwark, 1 Skytter |
| Cache | Randomized loot, no regular enemies |

Rooms are generated in expanding square rings around the starting room. New rings generate as the player advances.

Combat rooms must be cleared before progressing outward. Cache rooms contain a randomized collection of pickups that can be collected by interacting with the alien technology cube.

## Enemies

- **Krabbe:** Fast melee enemy. Chases the player and attacks at close range.
- **Bulwark:** Armored melee enemy. Slower, tougher, and hits harder.
- **Skytter:** Ranged enemy. Maintains distance, retreats when approached, and fires predictive projectiles after a visible aiming period.
- **Nachzehrer:** Special punishment enemy. Can spawn in combat rooms as loitering pressure increases. Establishes a tether, teleports behind the player, and deals armor-bypassing damage.

## Loitering System

Clearing rooms within the same ring gradually increases loitering pressure.

- The first room in each ring contributes no points.
- Each additional cleared combat room or entered cache room adds 20 points.
- Higher pressure increases the chance of a Nachzehrer spawning in subsequent combat rooms.
- A pulsing blue screen-edge vignette grows inward as pressure increases.
- Advancing to a higher ring resets the accumulated pressure.

---

## Design Notes

- Black fill on every object first, colored edge lines on top.
- Weapons sit on an impact-vs-penetration axis:
  - **Nåde:** Pistol. Slows most enemies, but does not bypass armor.
  - **Klarhet:** Sniper. Bypasses enemy armor reduction, but does not stagger.
  - **Gungnir:** Bullpup AR. Splits the difference.
- Enemy armor and size determine which weapon is the right call.
- No ADS, no headshots, no 3D weapon models.
- Player weapons are hitscan. Everything is represented through 2D sprites and raycasting.


## License

Apache License 2.0. See [LICENSE](LICENSE).
