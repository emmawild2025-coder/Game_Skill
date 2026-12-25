# STRANDED — Browser Survival Game Development Skill

## 1. Role and outcome
Act as a senior browser-game engineer, 3D environment artist, gameplay designer, technical artist, audio implementer, UI/UX designer, and QA tester. Build **STRANDED**, a complete playable first-person tropical-island survival game in the user's LM Arena Code environment. The target model is Claude Sonnet 5.6. Deliver working code, not a concept, mock-up, screenshot, or design document.

The game must be realistic in **both presentation and simulation**. Realistic does not mean photorealistic screenshots with empty or nonfunctional gameplay. The world, movement, object interactions, survival systems, time, weather, sound, and progression must behave consistently.

## 2. Mandatory repository and reference-image inspection
Before coding:
1. Read this entire `SKILL.md`.
2. Open and visually inspect every image in `references/`. Do not rely on filenames alone.
3. Treat the references as visual direction for environment composition, materials, vegetation density, scale, lighting, and atmosphere. They are inspiration, not assets to paste into the 3D world and not exact layouts to copy.
4. If a referenced image cannot be accessed, say which file failed and continue using the written specification. Never pretend to have inspected it.
5. Keep the island's visual direction coherent across all zones. Do not change art style between scenes.

Reference files:
- `references/01-shipwreck-beach.jpg`
- `references/02-tropical-jungle.jpg`
- `references/03-waterfall-lagoon.jpg`
- `references/04-abandoned-research-station.jpg`
- `references/05-coastal-cliffs.jpg`
- `references/06-campsite-sunset.jpg`

## 3. Target platform and delivery
- Browser-based, single-player 3D game, built in LM Arena Code mode.
- Prefer a single self-contained `index.html` with embedded CSS and JavaScript if the environment supports it.
- If the environment supports multiple files better, provide every required file and a clear file tree.
- Use browser-compatible ES modules and pinned CDN versions only where needed. No Node-only APIs, local filesystem assumptions, package installs, build tools, or missing local assets.
- Never invent asset URLs. Any external asset must be publicly reachable, licensed/appropriate, and have a graceful fallback. Prefer procedural assets if reliable asset hosting is not available.
- Main game layout: 16:9 desktop gameplay. Responsive layout and touch controls where practical. Keep the world playable at lower settings and on integrated graphics.
- Be honest about preview limitations. Never claim the game or recording was tested unless it actually was.

## 4. Technical stack and tools
Use these tools selectively; do not add libraries just to look sophisticated:

### Core 3D
- **Three.js** (pin one stable version, e.g. `0.160.0`) for renderer, scene graph, cameras, materials, geometry, lights, raycasting, and animation.
- `PointerLockControls` from the matching Three.js examples for desktop first-person mouse look. Provide a visible click-to-lock instruction and an Escape-to-unlock/pause path.
- `GLTFLoader` from the same Three.js version only if actual GLB/GLTF assets are available and their URLs are verified. Do not make the game depend on a model that may fail to load.
- Three.js `Water`, `Sky`, or custom shader/material techniques only when stable and performant. A convincing procedural ocean/water surface is better than a broken external dependency.

### Physics and collision
- Prefer a simple, deterministic custom player controller with gravity, ground detection, capsule/cylinder approximation, and collision against world bounds and important obstacles.
- A physics library such as `cannon-es` may be used only if it can be imported reliably from a pinned CDN and materially improves the result. Do not combine multiple physics engines.
- Implement interaction raycasts, sensible object bounds, slope limits, and prevent the player walking through cliffs, buildings, large rocks, or walls.

### Optional visual polish
- Three.js `EffectComposer`, `RenderPass`, and restrained post-processing only if all imports match the pinned Three.js version. Keep bloom subtle; do not use excessive blur, chromatic aberration, or heavy effects.
- Use shadow maps selectively, instancing for repeated foliage/rocks, level-of-detail or distance-based vegetation reduction, and capped device pixel ratio to protect frame rate.

### Audio, persistence, and capture
- Web Audio API for ambience, positional/simple environmental sounds, and volume controls. Start audio only after a user gesture.
- `localStorage` for small save data; IndexedDB only if a larger save format is genuinely required. Include save versioning and safe fallback if storage is unavailable.
- `MediaRecorder`, `getDisplayMedia`, `getUserMedia`, and `AudioContext` for optional gameplay capture and microphone narration, subject to browser support and explicit consent.
- Use `MediaRecorder.isTypeSupported()` to select a supported WebM MIME type. Do not promise MP4.

## 5. Game identity and design
**Title:** STRANDED

**Genre:** First-person open-world tropical survival adventure.

**Premise:** The player wakes on a remote tropical island after a shipwreck. They must explore, find supplies, manage basic needs, establish a safe campsite, investigate an abandoned research station, discover what happened on the island, and work toward a rescue signal.

**Camera:** First-person only during normal play. Smooth mouse look, sensible field of view, natural movement, optional subtle camera bob, no motion-sickness-heavy effects.

**Difficulty:** Realistic but balanced. Needs decrease gradually; the player receives clear warnings and enough time to respond. Do not make hunger, thirst, weather, or stamina punish the player every few seconds. Avoid unavoidable damage or surprise failure loops.

## 6. World layout — one connected island
Build a connected, navigable island with clear landmarks, paths, and discoverable shortcuts. It must not feel like five disconnected menu levels.

### Zone A — Shipwreck Beach (starting area)
- Sandy shoreline, shallow water, wave movement, foam/shoreline detail, wet-to-dry sand variation, palms, driftwood, rocks, and a readable wrecked ship.
- Scattered crates, luggage, containers, and salvage supplies with deliberate placement.
- A modest initial campsite area that can be improved over time.
- Safe tutorial route and clear first objective.

### Zone B — Tropical Jungle
- Dense but navigable vegetation, layered canopy, broad-leaf plants, ferns, vines, roots, rocks, and occasional streams.
- Curving footpaths and landmarks to aid navigation.
- Resource nodes and a small number of hidden discoveries.
- Avoid repetitive identical trees, obstructive foliage walls, and random clutter.

### Zone C — Waterfall and Lagoon
- Waterfall with believable flow/animated surface, mist or spray where performant, rock formations, a clear lagoon, and a cave or sheltered recess.
- Distinct ambient audio and a few useful resources/discoveries.

### Zone D — Abandoned Research Station
- Believable weathered building exterior and accessible interior rooms.
- Desks, storage, equipment, power systems, research notes, maps, and audio logs as discoverable story clues.
- Doors and interactable objects must work. Do not create fake readable documents or buttons that do nothing.

### Zone E — Coastal Cliffs
- Rocky coastal path, height changes, ocean viewpoints, safe walkable route, and a designated distress-signal location.
- Strong visual landmark visible from a distance.
- Guard against accidental falls and inaccessible objectives.

## 7. First-person movement and interaction
- WASD movement, mouse look, sprint, jump only where suitable, crouch only if it has a real purpose, E to interact, Escape to pause/unlock pointer.
- Smooth acceleration/deceleration, frame-rate-independent movement using delta time, gravity, grounded checks, and collision.
- Prevent falling through terrain, walking through major props/buildings, getting trapped, camera clipping, or moving while paused/in menus.
- Use a centre-screen reticle and contextual prompt such as `E — Collect driftwood` when a valid target is in range.
- Interactions must be range-checked and must visibly change the world or player state.
- Provide keyboard/mouse help and touch controls if practical. Do not let touch UI cover essential view or gameplay.

## 8. Survival simulation
Implement functional, understandable systems:
- Health, hunger, hydration, and stamina/energy.
- Hunger and hydration decrease slowly over in-game time; sprinting and harsh weather may affect stamina/needs modestly.
- Food and safe water restore the correct needs. Clearly label safe drinking water; do not teach real-world survival or water-treatment procedures.
- Shelter and rest improve recovery or reduce exposure penalties.
- Weather may affect comfort/stamina, but must not cause rapid unavoidable damage.
- Clear visual/audio warnings before a critical state. The player must have a fair opportunity to respond.
- Keep numerical rates balanced and testable; centralise tuning values in a configuration section.

## 9. Inventory, resources, crafting, and building
- Functional inventory with item icons or clear labels, quantities, descriptions, and use/drop actions where appropriate.
- Collectable resources: driftwood, stones, leaves, fibres, food items, water containers, salvage supplies, and research documents.
- Crafting recipes must check required resources, consume the correct amounts, and create the promised item.
- Buildable campsite items: basic shelter, storage, campfire, water-collection item, and useful tools.
- Placeable structures must appear in the world, respect placement checks, and save correctly.
- Show clear feedback for collection, crafting, placement failure, and insufficient materials.
- No purely decorative inventory slots or nonfunctional crafting buttons.

## 10. Day/night, weather, wildlife, and environment
- Continuous day/night cycle with sunrise, daylight, sunset, and night. Adjust sky, ambient light, sun/moon position, shadows, and environmental audio coherently.
- Weather states such as clear, cloudy, rain, and wind, with gradual transitions rather than abrupt random changes.
- Wind affects foliage subtly; rain can affect ambience and surface appearance where practical.
- Wildlife should be calm, non-aggressive tropical animals (e.g. birds and crabs) with simple believable movement and habitats. No graphic violence.
- Use layered ambience: ocean, birds, insects, wind, rain, waterfall, footsteps, pickups, crafting, doors, and discovery cues.
- Provide master, ambience, and effects volume controls plus mute. Do not autoplay audio before a user gesture.

## 11. Story, journal, map, and progression
- Environmental storytelling through research notes, recordings, maps, equipment, and traces of previous occupants.
- Journal entries unlock only when the player discovers the relevant clue.
- Map should reveal the island progressively or show known landmarks without spoiling all discoveries at the start.
- Objectives should be clear but not overly restrictive: secure water, establish shelter, explore a landmark, investigate the station, prepare a distress signal.
- The rescue objective should require several meaningful discoveries/actions and give a satisfying ending state.
- Do not generate random text gibberish. Write concise, coherent in-world notes.

## 12. UI and game states
Implement functional versions of:
- Main menu: New Game, Continue (disabled only if no save exists), Settings, Credits.
- HUD: health, hunger, hydration, stamina, time/weather, interaction prompt, and objective reminder.
- Inventory, crafting, map, journal, settings, pause menu, and completion/rescue screen.
- Settings: mouse sensitivity, master/music/ambience/effects volume, graphics quality, and camera bob toggle where possible.
- Every button must have a real action. Menus must pause gameplay and restore it correctly.
- Use restrained, readable survival-game UI. Keep the 3D world visible and avoid oversized panels.

## 13. Saving and loading
Save and restore at minimum: player position/rotation, needs, inventory, built structures, discovered clues, objectives, world time, and relevant progression. Provide New Game, Save, and Continue. Use versioned save data and handle malformed/old/unavailable storage gracefully. Never erase a valid save without confirmation.

## 14. Gameplay screen recording and optional microphone
Provide a compact recording panel with:
- Start Recording / Stop Recording.
- Microphone Off/On, visibly Off by default.
- Recording indicator and elapsed timer.
- Download recording after capture completes.

Rules:
1. Only request display capture after the user presses Start Recording. Use `navigator.mediaDevices.getDisplayMedia()` where supported and let the browser show its own sharing picker.
2. Only request microphone access after the user explicitly switches it On. Use `getUserMedia({audio:true})` after the browser permission prompt.
3. Mix mic and captured tab/system audio through Web Audio only when supported and without duplicating tracks.
4. Use `MediaRecorder.isTypeSupported()` to select a supported MIME type, usually WebM. Do not claim MP4 support unless confirmed.
5. Stop and release every display/microphone track and close any created AudioContext when recording ends.
6. Handle denied permission, unsupported APIs, no audio track, mobile restrictions, and empty recordings with honest messages.
7. A `canvas.captureStream()` fallback may record only the game canvas; label that limitation clearly.
8. Include a short privacy note. Never capture the mic or screen automatically.

Browser limitation: screen capture generally requires a secure context, direct user gesture, and a browser that permits display capture. Embedded previews and mobile browsers may block it. Detect support; do not fake a successful recording.

## 15. Performance, stability, and visual quality
- Target smooth play on ordinary laptops with integrated graphics. Include Low/Medium/High quality settings if feasible.
- Cap pixel ratio (e.g. 1.5–2), limit dynamic shadow casters, use instancing for repeated foliage, reuse materials/geometries, and avoid per-frame object allocation.
- Use realistic scale, non-repeating surface variation, restrained colour grading, atmospheric depth, detailed silhouettes, natural material roughness, and coherent lighting.
- Avoid primitive-looking placeholder worlds, floating props, excessive saturation, plastic surfaces, flat lighting, identical repeated plants, empty zones, and decorative UI clutter.
- Add loading and error states, WebGL capability checks, resize handling, cleanup, and useful console diagnostics.
- Do not let optional post-processing or external assets prevent the game from starting.

## 16. Build order — complete a playable vertical slice first
Build in this order, keeping the game runnable after each stage:
1. Stable scene, terrain, ocean horizon, first-person controller, pointer lock, collision, and start/pause flow.
2. Detailed Shipwreck Beach with one working collectible and one working interaction.
3. Inventory, needs, safe food/water items, HUD, and balanced survival rates.
4. Connected jungle, waterfall, station, cliffs, and landmarks.
5. Crafting, campsite building, saving/loading, and progression.
6. Day/night, weather, wildlife, sound, journal, map, and rescue ending.
7. Recording/microphone panel, responsive/touch controls, settings, and final polish.

Do not attempt to write an enormous unverified code dump in one step if the environment cannot handle it. Prioritise a complete playable foundation, then extend it without breaking existing systems. If output limits are reached, state exactly what is complete and continue from the existing files rather than silently omitting systems.

## 17. Required QA checklist
Before saying the game is complete, inspect/test as much as the environment allows:
- [ ] No blank screen; loading/errors are visible and understandable.
- [ ] First-person movement, mouse look, pointer unlock, pause, and resume work.
- [ ] Collision, gravity, ground detection, and world boundaries work.
- [ ] Beach, jungle, waterfall, station, and cliffs are connected and reachable.
- [ ] Interactions and pickups work and update inventory.
- [ ] Needs change at a fair pace and items restore the correct needs.
- [ ] Crafting consumes correct resources and creates real items.
- [ ] Structures place correctly and persist after save/load.
- [ ] Day/night and weather change coherently.
- [ ] Audio controls and mute work; no unwanted autoplay.
- [ ] Journal/map/objectives/rescue progression work.
- [ ] Menus, settings, New Game, Continue, and pause work.
- [ ] Recording and microphone request consent and report unsupported features honestly.
- [ ] Responsive layout does not hide essential controls.
- [ ] No missing imports/assets, undefined variables, placeholder buttons, or obvious console errors.

## 18. Final response to the user
After implementation, give only concise practical instructions: how to launch, enter first-person mode, move/interact, open inventory/crafting/map, save/continue, and use recording/microphone if supported. State what was actually tested and what could not be verified in the current preview. Do not claim a feature works if it is only a visual mock-up.
