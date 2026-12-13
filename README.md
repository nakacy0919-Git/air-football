# AIR FOOTBALL — Stadium PK

Camera-controlled penalty shootout for iPad and PC, with a procedural Three.js stadium, articulated goalkeeper, breathing and idle movements, diving animations, shot collision, animated goal net, sound effects and five-shot scoring.

## Play
- Open the HTTPS site in Safari or Chrome. Touch mode: press a goal location and release; hold to increase power.
- Camera mode: fix the device on a stable stand, allow camera access, keep your full body visible, select your kicking leg and stand still to calibrate. Make a light kicking motion with no real ball. Use adequate space. Never kick the device.
- The fullscreen button supports native fullscreen when available and an in-page fallback on iPad. The camera preview stays visible.
- Rookie, Pro and Elite change keeper reaction time and anticipation. Scores and personal best are stored locally (best only).

## Deploy
Repository Settings → Pages → Deploy from a branch → main → / (root). Expected URL after deployment: https://nakacy0919-git.github.io/air-football/

## Technology and limitations
Three.js r160 and MediaPipe Tasks Vision 0.10.14 are fetched from jsDelivr; the Pose Landmarker Lite model is downloaded from Google. Camera frames are processed locally, not uploaded by the application. No application server, account or database is required. Shot speed and course are game estimates from relative ankle displacement and knee motion, not measurements of a real ball. The goalkeeper is a procedural articulated 3D model, not photogrammetry or motion capture. JavaScript syntax, 60 trajectory endpoints and goal boundary examples checked; actual WebGL rendering, iPad camera accuracy, audio and public Pages deployment require browser/device verification.
