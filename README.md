\# Masked (Face Swapper)



A face-tracked mask effect built in TouchDesigner. Five 3D masks are shown as clouds of 250,000 colored dots on top of

your webcam picture. A mask sits on your face and follows its position, size and tilt. Make a fist to switch to the

next mask, or open your palm to scatter it into particles.



Recreated from a reference video, with my own design for how it is wired.



\## Controls

| Gesture | What happens |

|---|---|

| Closed fist | Cycles to the next mask (5 masks, then loops back to the first) |

| Open palm | The mask scatters into particles you can't make out the shape of |

| Head moves, turns or tilts | The mask follows it |

| No face in view | The mask shrinks away, and grows back at your face when it returns |



\## Requirements

\- Windows, TouchDesigner 2025.32280 (built and tested on this build)

\- A webcam (the MediaPipe plugin limits input to 720p)

\- Blender 5.x, only to convert your own 3D masks to point clouds



\## Setup

This repository leaves out the 3D masks and the MediaPipe plugin (size and licensing), so you need to add them:

1\. \*\*MediaPipe plugin:\*\* download `release.zip` from the Releases page of

&#x20;  https://github.com/torinmb/mediapipe-touchdesigner (not the "Source code" zip). Unzip it into this folder so you

&#x20;  have `MediaPipe/toxes/MediaPipe.tox`, `hand\\\_tracking.tox` and `face\\\_tracking.tox`.

2\. \*\*Masks:\*\* put five `.glb` masks in this folder as `mask1.glb` to `mask5.glb`.

3\. \*\*Convert them:\*\* open `tools/convert\\\_masks.py` in Blender (Scripting tab), edit `PROJECT\\\_DIR`, and run it.

&#x20;  It writes `Geo/mask1.ply` to `Geo/mask5.ply`, each about 3.6 MB.

4\. Open the newest `Masked.#.toe` in TouchDesigner and choose your webcam in the `MediaPipe` node.



\## How it works (short version)

\- Each mask becomes 250,000 colored points, stored as two 500 x 500 images (positions and colors).

\- Two Switch TOPs blend between the five masks, and a Noise TOP adds the scatter.

\- One point sprite is copied 250,000 times (instancing) using those images.

\- The plugin's `face\\\_tracking` provides a 4x4 head transformation matrix, which sets the mask's position, rotation and size.

\- `hand\\\_tracking` gestures drive the scatter (open palm) and the mask counter (closed fist).

\- A Hold CHOP keeps the last position while no face is seen.



\## Credits

\- Idea and reference video: \[add the creator's name and link]

\- MediaPipe TouchDesigner plugin: Torin Blankensmith, https://github.com/torinmb/mediapipe-touchdesigner

\- 3D masks (Sketchfab). The 3D models are \*\*not\*\* included in this repository.

&#x20; - "BROKEN FACE // Shattered Mask" by 6, [Sketchfab link](https://sketchfab.com/3d-models/broken-face-shattered-mask-6d7bc0a887cd4c69a41618b219be73db), licensed under \[CC Attribution (CC BY)](https://creativecommons.org/licenses/by/4.0/)

&#x20; - "JOY MASK // Shattered Crystal" by 6, [Sketchfab link](https://sketchfab.com/3d-models/joy-mask-shattered-crystal-254ceb502a7443b19a3ccfe0305e0046), licensed under \[CC BY](https://creativecommons.org/licenses/by/4.0/)

&#x20; - "HOPE MASK // The Last Face" by 6, [Sketchfab link](https://sketchfab.com/3d-models/hope-mask-the-last-face-8fdaf40c84c748ea90403bddd95dd839), licensed under \[CC BY](https://creativecommons.org/licenses/by/4.0/)

&#x20; - "Tribal Stone Mask" by Hana Okafor, [Sketchfab link](https://sketchfab.com/3d-models/tribal-stone-mask-tripo-3d-vs-supavoxel-ec7892dd6ec14f7aae40dedbd44fcb5e), licensed under \[CC BY](https://creativecommons.org/licenses/by/4.0/)

&#x20; - "Venice Mask" by DailyArt, [Sketchfab link](https://sketchfab.com/3d-models/venice-mask-4aace12762ee44cf97d934a6ced12e65), licensed under \[CC Attribution-NonCommercial (CC BY-NC)](https://creativecommons.org/licenses/by-nc/4.0/)

\- The Sketchfab pages mark the four masks other than "Venice Mask" as "Generated with AI".

\- Changes made: the masks were converted to colored point clouds (250,000 points each) and displayed as particles.



\*\*Note on use:\*\* "Venice Mask" is licensed NonCommercial, so this project is for non-commercial use only. If you swap that

mask out, check the licenses of the replacement.

