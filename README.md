# LCA's Club Project: Unity 3D Platformer

A small 3D platformer prototype built in Unity (C#). The player runs and jumps through an obstacle level, collects gold coins, avoids spike hazards and presses a button that triggers animated level elements. A Cinemachine FreeLook camera follows the player.

The project was built in November 2023 as a short learning project.

<!-- SCREENSHOT PLACEHOLDER: add a real in-editor or Play-mode screenshot here (e.g. docs/screenshot.png). Do not use generated images. -->

## Gameplay

| Mechanic | How it works | Source |
|---|---|---|
| Camera-relative movement | Movement direction is computed from the main camera's forward and right vectors, flattened to the ground plane. The character turns to face the direction it moves. | `Assets/Scripts/PlayerMovements.cs` |
| Jumping | Pressing Jump applies an upward impulse to the player's Rigidbody. | `Assets/Scripts/PlayerMovements.cs` |
| Coin collection | Trigger colliders tagged `Coin` are destroyed on contact, and the on-screen counter is updated. The level has 9 gold coins. | `Assets/Scripts/PlayerMovements.cs`, `Assets/Scripts/GameManager.cs`, `Assets/Scenes/SampleScene.unity` |
| Hazards | Colliding with an object tagged `Damage` (spikes, moving spike blocks) knocks the player back and restarts the level. | `Assets/Scripts/PlayerMovements.cs` |
| Health UI | A health text and slider exist in the HUD, with an `UpdateHealthText` method. The player's health counter is not yet connected to the UI (see Project status). | `Assets/Scripts/GameManager.cs` |
| Button-triggered animations | Touching the button plays its `Activate` animation and the `Activate` animation on every linked object (for example moving platforms or spike blocks). | `Assets/Scripts/knob.cs`, `Assets/Animation/` |
| Level restart | Reloads the active scene. | `Assets/Scripts/GameManager.cs` |

## Controls

Uses Unity's default Input Manager axes (`ProjectSettings/InputManager.asset`).

| Action | Keys |
|---|---|
| Move | `W` `A` `S` `D` or arrow keys |
| Jump | `Space` |
| Orbit camera | Mouse (Cinemachine FreeLook, `Mouse X` / `Mouse Y`) |

## Tech stack

- **Engine:** Unity 2022.3.13f1 (LTS), from `ProjectSettings/ProjectVersion.txt`
- **Language:** C#
- **Packages** (`Packages/manifest.json`): Cinemachine 2.9.7, TextMesh Pro 3.0.6, Unity UI, Timeline
- **Systems:** Rigidbody physics, trigger and collision events, Animator controllers, legacy Input Manager

## Getting started

1. Install **Unity Hub** and the **Unity 2022.3.13f1** editor. Other 2022.3 LTS versions will probably work but are untested.
2. Clone the repository:
   ```bash
   git clone https://github.com/NasserAlkhaliwi/Github-Folders.git
   ```
3. In Unity Hub, choose **Add > Add project from disk** and select the cloned folder.
4. Open `Assets/Scenes/SampleScene.unity` and press **Play**.

No standalone build is included in the repository.

## Project structure

```
Assets/
  Animation/      Animation clips and controllers (button, moving spike blocks, platform)
  Meshes/         3D models for the level (blocks, spikes, coins, trees, doors, ...)
  Scenes/         SampleScene.unity, the only scene in the build
  Scripts/
    GameManager.cs       HUD text (coins, health), health slider, scene restart
    PlayerMovements.cs   PlayerController: movement, jump, coins, hazard handling
    knob.cs              Button that triggers "Activate" animations on linked objects
  Skins/          Character model and skin textures
  TextMesh Pro/   TextMesh Pro resources
Packages/         Unity package manifest
ProjectSettings/  Unity project settings
```

## Project status

Learning prototype, not under active development. Known limitations visible in the code:

- Touching a hazard restarts the level immediately, so the health value is never shown decreasing.
- The health HUD (`UpdateHealthText`) is never called by the player script.
- The button script never sets its `activated` flag, so it can trigger more than once.
- The script file `PlayerMovements.cs` contains the class `PlayerController`.

## Credits

- **3D models and character:** the level meshes (`Assets/Meshes/`) and the character model and skins (`Assets/Skins/`) appear to come from [Kenney](https://kenney.nl)'s *Platformer Kit* and *Animated Characters* packs, released under CC0. These assets were not made by the author of this repository.
  <!-- VERIFY: the repo includes no license file for these assets. Confirm the exact pack names before publishing. -->
- **Unity packages:** Cinemachine and TextMesh Pro by Unity Technologies.

## Author

**Nasser Alkhaliwi** ([GitHub](https://github.com/NasserAlkhaliwi))

Gameplay scripts (`Assets/Scripts/`), level layout (`SampleScene`) and animations were committed by the author on 11 November 2023.
