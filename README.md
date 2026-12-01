# Echoes of the Abyss

A first-person underwater exploration game made with Unity 6 for Foundations of Immersive Technology. Explore a silent city, recover three memories, restore its pressure gate and mirror array, avoid the Listener, and activate the eastern rescue beacon.

## Download and run

The complete Unity source project is in `EchoesOfTheAbyss_UnityProject.zip`.

1. Download the ZIP from this repository and extract it.
2. Install Unity Hub and Unity Editor **6000.5.8f1**.
3. In Unity Hub, choose **Add project from disk** and select the extracted `EchoesOfTheAbyss` folder.
4. Let Unity resolve packages, open `Assets/Scenes/EchoesOfTheAbyss.unity`, press Play, and choose **Begin Expedition**.

The project uses Unity's pinned packages and generated geometry/audio; no third-party art or audio downloads are required. To rebuild the macOS app, install the macOS Build Support module and choose **Echoes of the Abyss → Build macOS App** in the Editor.

## How to play

- **W/A/S/D + mouse:** swim and look; **Space:** ascend; **C** or **Left Ctrl:** descend.
- **Q:** ping sonar and reveal the next target. Follow the **gold** marker to a memory core and press **E** when the crystal is centered and the prompt appears.
- Recover all three cores. Solve the pressure switches in order **2 → 1 → 3** and turn the mirrors **1, 2, and 3** times.
- Use **E** at a green-marked oxygen station when your tank is low, then follow the **white** marker to the beacon and use **E**.
- Sonar alerts the red-flashing Listener. Swim away and change depth if it approaches. **H** shows/hides the field guide; **Esc** pauses.

Cyan indicates only the next pressure switch; violet marks unsolved mirrors; the red lamp on the wreck is scenery. Markers are filtered to the current goal.

## Verification status

The source compiled and a macOS build succeeded on 24 November 2026. Earlier Play Mode checks covered the menu, HUD, pause, sonar, and field guide. A fresh end-to-end playthrough through the puzzles and ending is still needed; the standalone build has not been launched separately.

This repository contains the Unity project and its run instructions. Submit the project report, explainer video, and presentation materials separately through the course submission process.
