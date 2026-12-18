# Unity 3D Platformer

A small 3D platformer prototype built in Unity (C#). The player runs and jumps through an obstacle level, collects gold coins, avoids spike hazards and presses a button that triggers animated level elements. A Cinemachine FreeLook camera follows the player.

Created in November 2023 as a short learning project. The project has not been re-tested in Play mode since 2023. See [Project status](#project-status) for a known issue.

## Gameplay

| Mechanic | How it works | Source |
|---|---|---|
| Camera-relative movement | Movement direction is computed from the main camera's forward and right vectors, flattened to the ground plane. The character turns to face the direction it moves. | `Assets/Scripts/PlayerMovements.cs` |
| Jumping | Pressing Jump applies an upward impulse to the player's Rigidbody. | `Assets/Scripts/PlayerMovements.cs` |
| Coin collection | Trigger colliders tagged `Coin` are destroyed on contact, and the on-screen counter is updated. The level has 9 gold coins. | `Assets/Scripts/PlayerMovements.cs`, `Assets/Scripts/GameManager.cs`, `Assets/Scenes/SampleScene.unity` |
| Hazards | Colliding with an object tagged `Damage` (spikes, moving spike blocks) applies a knockback impulse and reloads the level in the same frame, so the knockback is never visible. | `Assets/Scripts/PlayerMovements.cs` |
| Health UI | The HUD has a health text and slider, and `GameManager` has an `UpdateHealthText` method. The player's health value is not yet connected to the UI. | `Assets/Scripts/GameManager.cs` |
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
   git clone https://github.com/NasserAlkhaliwi/unity-3d-platformer.git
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
    PlayerMovements.cs   Class PlayerController: movement, jump, coins, hazard handling
    knob.cs              Button that triggers "Activate" animations on linked objects
  Skins/          Character model and skin textures
  TextMesh Pro/   TextMesh Pro resources
Packages/         Unity package manifest
ProjectSettings/  Unity project settings
```

The Unity product name in `ProjectSettings` is still `LCA's Club Project`.

## Project status

This is a learning prototype and is not under active development. It has not been re-tested in Play mode since 2023.

**Known issue:** the file/class name mismatch may prevent the player controller from loading. `PlayerMovements.cs` contains the class `PlayerController`, and Unity expects a MonoBehaviour's class name to match its file name. The scene's player references this script, so movement, jumping, coin collection and hazards depend on it loading.

Other limitations visible in the code:

- Jump has no ground check, so repeated jumps in mid-air are possible.
- Touching a hazard restarts the level immediately, so the health value is never shown decreasing.
- The player script never calls the health HUD (`UpdateHealthText`).
- The button script never sets its `activated` flag, so the button can trigger more than once.

## Credits

- **3D models:** the level meshes in `Assets/Meshes/` are by Kenney ([kenney.nl](https://kenney.nl)), as recorded in the creator tag of each FBX file. The character model and skins in `Assets/Skins/` match Kenney's character assets. Kenney assets are released under CC0. These assets were not created by the author of this repository.
- **Unity packages:** Cinemachine and TextMesh Pro by Unity Technologies.

## Author

**Nasser Alkhaliwi** ([GitHub](https://github.com/NasserAlkhaliwi))

Gameplay scripts, level layout and animations by Nasser Alkhaliwi (November 2023).
