# Echoes of the Abyss — Project Report

**Course:** Foundations of Immersive Technology  
**Unity Editor:** 6000.5.8f1  
**Rendering:** URP 17.5.0  
**Target:** macOS standalone  
**Repository:** https://github.com/karthikkumar6/echoes-of-the-abyss-unity

## Goal

Create a first-person underwater expedition that teaches navigation, evidence collection, oxygen management, and puzzle progression. The player explores a silent city, recovers three memory cores, restores two mechanisms, and activates an eastern rescue beacon. Sonar reveals only the current objective and alerts the Listener.

## Objectives and systems

- Explore The Sunken Gate, The Forgotten City, and The Abyssal Temple.
- Swim with WASD and mouse; interact with centered reticle targets using E.
- Use Q sonar to reveal the next objective target; it draws the Listener toward the ping.
- Recover three gold memory cores; refill oxygen at green-marked stations when low.
- Activate pressure switches 2 → 1 → 3, align the three mirrors to 1, 2, and 3 turns, then use the beacon.

## Requirements and asset sources

Unity Editor 6000.5.8f1. Package versions are pinned in `Packages/manifest.json` and `Packages/packages-lock.json`. No third-party models, textures, music, or sound effects are required; the world uses generated primitive geometry and synthesized tones.

- [URP 17.5 manual](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@17.5/manual/index.html)
- [Input System 1.20 manual](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/manual/index.html)
- [uGUI 2.5 manual](https://docs.unity3d.com/Packages/com.unity.ugui@2.5/manual/index.html) (package present; current HUD uses IMGUI)
- [AI Navigation 2.0 manual](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0/manual/index.html) (present in manifest; not used by Listener pathing)

## Recreate the project

1. Install Unity Hub and Editor 6000.5.8f1. Add macOS Build Support to produce the macOS build.
2. Clone this repository and select the `EchoesOfTheAbyss` folder in Unity Hub with **Add project from disk**.
3. Wait for packages to resolve, then open `Assets/Scenes/EchoesOfTheAbyss.unity`.
4. If the generated scene or reusable assets are missing, choose **Echoes of the Abyss → Build Main Scene** in the Editor.
5. Press Play, choose **Begin Expedition**, and use the field guide.
6. To build the macOS player, choose **Echoes of the Abyss → Build macOS App**.

## Scene root and script wiring

`EchoesProjectBuilder.BuildMainScene()` creates `ECHOES OF THE ABYSS — Game Root` and attaches `GameManager`, `AudioDirector`, and `UnderwaterWorldBuilder`. When Play starts, `UnderwaterWorldBuilder.Start()` creates the city and the `Diver` GameObject. It attaches `SwimmerController`, `PlayerInteractor`, `OxygenSystem` (empty placeholder), `SonarPulse`, and `EditorScreenshotCapture` to the Diver. It also creates each core, station, switch, mirror, Listener, and beacon with its own corresponding component.

| Script | Attach to | Role and timing |
|---|---|---|
| `EchoesProjectBuilder.cs` | Editor menu only | Generates scene/assets; menu item builds macOS player. |
| `GameManager.cs` | Game Root | Awake initializes; Update oxygen/state; OnGUI menus/HUD/field guide. |
| `AudioDirector.cs` | Game Root | Awake prepares ambient audio; helper plays synthesized tones. |
| `UnderwaterWorldBuilder.cs` | Game Root | Start builds zones, interactables, lights, particles, and Diver. |
| `SwimmerController.cs` | Runtime Diver | Awake sets camera; Update handles swimming and look. |
| `PlayerInteractor.cs` | Runtime Diver | Awake caches camera; Update aims/raycasts and handles E. |
| `SonarPulse.cs` | Runtime Diver | Awake creates sonar assets; Update handles Q and goal markers. |
| `EnergyCore.cs` | Each memory core root | E collects one gold memory core. |
| `OxygenStation` in `OxygenSystem.cs` | Each refill station | E restores oxygen. |
| `PressureSequencePuzzle.cs` | Builder host | Tracks required switch sequence 2 → 1 → 3. |
| `PressureSwitch` in same file | Each switch cube | Forwards E to the pressure puzzle. |
| `LightAlignmentPuzzle.cs` | Builder host | Checks mirror turns against target counts. |
| `LightMirror` in same file | Each mirror base | E rotates and reports current/target turns. |
| `PuzzleGate.cs` | Builder host; two instances | Opens its assigned barrier when the puzzle is solved. |
| `PatrolCreature.cs` | Listener root | Start caches renderer; Update patrols/chases and damages oxygen. |
| `EscapePortal` in `EnergyCore.cs` | Beacon console | E checks requirements and triggers victory. |
| `EditorScreenshotCapture.cs` | Runtime Diver | F12 captures an Editor Play Mode screenshot. |
| `IInteractable.cs` | Interface only | Shared contract; attach nowhere. |

## Verification status

Unity compiled and built the macOS application successfully on 24 November 2026. Earlier Play Mode sessions showed the menu, movement transition, oxygen/core HUD, oxygen countdown, pause screen, sonar wave/cooldown, and field guide. The final objective-filtered marker colors compiled into the app, but were not separately played through. The complete route, standalone launch, and all puzzle/endgame cases remain to be verified in a fresh end-to-end run.
