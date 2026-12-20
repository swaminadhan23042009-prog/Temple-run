# Jungle Dash 3D

An original, mobile-first 3D endless-runner prototype built with Three.js. This is a clean-room game with original code and procedural primitive art; it does not include Temple Run assets or source code.

## Play
Open the GitHub Pages / Vercel deployment, or serve this folder over HTTP. Three.js is loaded from jsDelivr, so the first launch needs an internet connection. The service worker caches the app shell for later launches.

## Controls
- Mobile: swipe left/right to change lanes, swipe up to jump, swipe down to slide; on-screen buttons are also available.
- Keyboard: arrow keys, Space, A/D, S/W.

## Gameplay
- Three lanes, continuous forward motion and accelerating speed
- Stone obstacles to dodge, logs to jump, gates to slide under
- Coins, score, distance and saved best score
- Magnet and speed-boost pickups with timed effects
- Collision, game-over and restart loop
- Responsive portrait layout and installable PWA shell

## Checks / known limitations
- Source-level checks cover core systems and input handlers.
- This environment cannot launch a mobile browser/WebGL session, so real-device graphics, touch feel, collision tuning and offline cache behavior still need a device playtest.
- The track is an endless straight jungle route in this build; turns, branching paths, missions, audio, character selection and richer authored environments remain future upgrades.


## Character asset attribution

The runner now loads the skinned, animated **Cesium Man** glTF sample from KhronosGroup's glTF Sample Assets. The model is licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Credit: Cesium (2017), “Cesium Man”. The asset includes a Cesium logo/trademark element; see the model's license and trademark notes before redistributing modified asset files.

- Model: https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/CesiumMan
- License: https://github.com/KhronosGroup/glTF-Sample-Assets/blob/main/Models/CesiumMan/LICENSE.md
- Three.js GLTFLoader handles the skinned model and animation at runtime.
