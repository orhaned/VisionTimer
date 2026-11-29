# VisionTimer

A computer-vision Rubik's cube timer for iPad. An iPad on a small stand uses its
front camera to watch the table, replacing a Stackmat timer pad and saving table space.

> **Status: early development.** The Xcode project is set up; the camera pipeline is next.
> See the [roadmap](#roadmap).

## Timing modes

1. **Hands mode** (built first): Stackmat-style. Two zones on the table. Both hands held in
   their zones for a brief moment means *ready*, a hand leaving *starts* the timer, and both
   hands returning *stops* it.
2. **Solve mode** (experiment, later): start on cube motion or hand release, stop when the cube
   is stationary and the visible faces look solved. This is harder, because the front camera only
   sees one to three faces.

## Design principles

- **Timing uses each frame's `presentationTimeStamp`, never wall-clock time.** Start and stop use
  the same detection rule ("first frame where the change is detected"), so frame-quantization error
  roughly cancels out.
- **Detection knows nothing about the camera.** It takes a frame plus a timestamp, so recorded
  clips can be replayed through it with `AVAssetReader` for offline threshold tuning and timing tests.
- **The timer state machine is a pure type.** Per-frame inputs go in (hands present or absent, plus a
  timestamp); state changes and times come out. It is unit-tested with input sequences.
- **Capture is deliberate:** 1080p at a locked 60 fps (about 16.7 ms per frame), with Center Stage off
  because it crops and pans the frame and would break zone calibration.
- **Offline first.** Local storage is the source of truth. Any future cloud sync runs in the
  background and the timer never waits on the network.

## Planned approach

| Area | Choice |
| --- | --- |
| UI | SwiftUI |
| Camera | AVFoundation (`AVCaptureSession`, `AVCaptureVideoDataOutput`) |
| Hand detection | Two approaches to build and compare: zone differencing against an empty-mat reference frame, and Vision's `VNDetectHumanHandPoseRequest` |
| Storage | SwiftData (solves, sessions, +2 / DNF penalties) |
| Stats and graphs | Plain Swift (ao5 / ao12 / ao100) and the Charts framework |
| Scrambles | Random-move first; random-state (Kociemba) later |
| Cloud sync (later) | Cognito, API Gateway, Lambda and DynamoDB, defined as infrastructure-as-code |

## Requirements

- Xcode 26 or later
- iPad only, iPadOS 17 or later
- A physical iPad. The Simulator has no camera. Developed on an iPad Air (M3).

## Running

1. Open `VisionTimer.xcodeproj` in Xcode.
2. Under *Signing & Capabilities*, choose your own Team.
3. Select your iPad as the run destination and press Run (⌘R).
4. Allow camera access when prompted.

## Project layout

```
VisionTimer.xcodeproj
VisionTimer/        app source (Xcode synchronizes this folder with the target)
  Capture/          camera session            (planned)
  Detection/        hand detectors            (planned)
  Timing/           timer state machine       (planned)
  Storage/          SwiftData models          (planned)
  Views/            SwiftUI                   (planned)
  Sync/             network and AWS sync      (planned, separate module)
infra/              infrastructure-as-code    (planned, outside the Xcode project)
```

## Roadmap

- [x] Project scaffold and repository
- [ ] Milestone 1: live front-camera preview at a locked 60 fps, logging each frame's timestamp
      and the gap between frames, to verify steady spacing and no dropped frames
- [ ] Zone-differencing hand detector, plus a replay harness for recorded clips
- [ ] Vision hand-pose detector, compared against differencing
- [ ] Timer state machine with unit tests
- [ ] SwiftData storage, stats and charts
- [ ] Scrambles
- [ ] Solve mode (experiment)
- [ ] AWS sync

## License

Not yet chosen.
