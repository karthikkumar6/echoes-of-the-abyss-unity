# Echoes of the Abyss

A first-person underwater exploration game made with Unity 6 for Foundations of Immersive Technology. Explore a silent city, recover three memories, restore its pressure gate and mirror array, avoid the Listener, and activate the eastern rescue beacon.

## Download and run

This repository contains the complete Unity source project in `EchoesOfTheAbyss_UnityProject.zip`.

1. Download the ZIP from this repository and extract it.
2. Install Unity Hub and Unity Editor **6000.5.8f1**.
3. In Unity Hub choose **Add project from disk** and select the extracted `EchoesOfTheAbyss` folder.
4. Let Unity resolve packages, open `Assets/Scenes/EchoesOfTheAbyss.unity`, press Play, and choose **Begin Expedition**.

The project uses Unity's pinned packages and generated geometry/audio; no third-party art or audio downloads are required. To rebuild the macOS app, install the macOS Build Support module and choose **Echoes of the Abyss → Build macOS App** in the Editor.

## How to play

- **W/A/S/D + mouse:** swim and look; **Space:** ascend; **C** or **Left Ctrl:** descend.
- **Q:** ping sonar and reveal the next target. Follow the **gold** marker to a memory core and press **E** when the crystal is centered and the prompt appears.
- Recover all three cores. Solve the pressure switches in order **2 → 1 → 3** and turn the mirrors **1, 2, and 3** times.
- Use **E** at a green-marked oxygen station when your tank is low, then follow the **white** marker to the beacon and use **E**.
- Sonar alerts the red-flashing Listener. Swim away and change depth if it approaches. **H** shows/hides the field guide; **Esc** pauses.

Cyan indicates only the next pressure switch; violet marks unsolved mirrors; red lamp on the wreck is scenery. Markers are filtered to the current goal.

## Submission documents

- [Project report (PDF)](EchoesOfTheAbyss_Project_Report.pdf) | [Editable DOCX](EchoesOfTheAbyss_Project_Report.docx) | [Markdown](EchoesOfTheAbyss_Project_Report.md)
- [Submission/video/presentation guide (PDF)](EchoesOfTheAbyss_Submission_Guide.pdf) | [Editable DOCX](EchoesOfTheAbyss_Submission_Guide.docx)

The report includes the project goal, implementation steps, package sources, and script-to-GameObject map. The guide includes the video plan, submission checklist, and five-person speaking script. Update the placeholder names and role claims to match the team's actual contributions.

## Verification

The source compiled and a macOS build succeeded on 24 November 2026. Earlier Play Mode checks covered the menu, HUD, pause, sonar, and field guide. The final marker filtering change and complete route through the puzzles and ending still need a fresh end-to-end playthrough; the standalone build has not been launched separately.

## Sharing with the instructor

This repository is private. Before submitting the link, open **Settings → Collaborators** and invite your instructor's GitHub username. They will not be able to open the link until the invitation is accepted. The assignment asks for the report, video link, and repository link in the course LMS at least one day before the presentation.
