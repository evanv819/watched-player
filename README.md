# watched-player

## Javelin Lab (`javelin.html`)

A single-file web app that measures javelin throws from video.

- Upload a clip of a throw. A pose model (MediaPipe Pose Landmarker, loaded from a CDN on first use) tracks the athlete frame by frame in the browser. Nothing is uploaded.
- It scales pixels to metres from the athlete's height and body proportions, finds release at the throwing hand's peak speed, and reports release speed, angle and height.
- The projected distance comes from a ballistic model of the flight.
- Add throws with measured distances and it learns a correction for your camera setup and technique. It reports its own leave-one-out error, so you can see how good the predictions are.
- Manual tracking (tap the javelin in a few frames after release) works when automatic tracking can't, including offline.
- History, calibration data, export/import and metric/imperial units are kept in browser storage.

Open `javelin.html` in Chrome, Edge or Safari, or serve it from any static host. Film side-on from a tripod, with the whole body in frame, at 60 fps or slow motion.
