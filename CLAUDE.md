# VisionTimer

An iPad Rubik's cube timer that uses the front camera instead of a Stackmat pad. This is a
learning project and a resume project: clean structure, tests, and good engineering practice
matter as much as a working demo.

## How to work with me (read first)

The owner is new to iOS/Swift/Xcode. The goal is to learn **software architecture and design**
(boundaries, responsibilities, testability, concurrency, data flow), not tool mechanics like git.

- **Architecture first.** Before writing code, explain the design: which types exist, what each is
  responsible for, where the boundaries are, and why. Present tradeoffs and a recommendation, and
  let me decide. Prefer the design that is easy to test and swap, and say what makes it so.
- **Keep me in the loop.** Say what you're about to do and why before any action. Never make a
  large change silently. Explain Swift/Xcode-specific concepts as they come up.
- **Don't build ahead.** Work on the current milestone only, in small steps. Agree on the design
  with me before implementing a piece, then implement it and walk me through the result.
- **Git is plumbing: you handle it.** Run git for me: commit small, logical units with clear
  messages, and push, telling me what you did in one line. Never use `--force`, rewrite history,
  or delete branches without asking.
- Surface tradeoffs (e.g. when more reasoning effort or a heavier approach would help) and let me decide.
- **Docs are plain.** Keep the README and other docs concise and factual. No AI-sounding phrasing
  (e.g. "the minimum is a deliberate choice"); write "iPadOS 26 or later".

## Decisions already made

- iPad-only, Swift + SwiftUI, minimum iPadOS 26. Develop on a physical iPad
  (the simulator has no camera).
- Capture: AVFoundation `AVCaptureSession` + `AVCaptureVideoDataOutput`, sample buffer delegate on
  its own queue, `alwaysDiscardsLateVideoFrames` on. Front camera, 1080p, 60 fps with the frame
  duration locked to 1/60 (check `videoSupportedFrameRateRanges`).
- Disable Center Stage (it crops/pans the frame and breaks zone calibration). Lock exposure, focus
  and white balance after calibration; keep exposure short to limit motion blur.
- **Timing uses each frame's `presentationTimeStamp`, never wall-clock time, in processing code.**
  Use the same rule at start and stop so frame-quantization error roughly cancels.
- Detection code takes a frame plus a timestamp and knows nothing about the camera, so recorded
  clips can be replayed through it with `AVAssetReader`.
- Hands detection, two approaches to build and compare: (1) zone differencing against a reference
  frame of the empty mat (no ML), (2) Vision `VNDetectHumanHandPoseRequest`.
- The timer state machine (idle, ready, running, stopped, with debouncing and optional inspection
  time) is a **pure, testable type**: per-frame inputs (hands present/absent + timestamp) in,
  state changes and times out.
- Pipeline: `FrameSource` (live camera / file replay) → `Frame` (pixels + timestamp) →
  `HandDetector` → `ZoneOccupancy` (timestamp + one Bool per zone; no confidence for now) →
  `TimerStateMachine` → `TimerEvent` → pipeline → UI/storage. Protocols only where there are two
  real implementations (`FrameSource`, `HandDetector`); the state machine is a plain struct.
  Detection and the state machine run on the capture queue; only small value types hop to the
  main actor.
- Local storage: SwiftData. Charts framework for graphs. Stats (ao5/ao12/ao100) in plain Swift.
  Scrambles start as random-move; random-state (Kociemba) can wait.

## Modes

1. **Hands mode (first):** two zones; both hands held briefly = ready, a hand leaving starts the
   timer, both hands returning stops it.
2. **Solve mode (later, experimental):** start on cube motion or hand release, stop when the cube
   is stationary and visible faces look solved. The front camera only sees ~1-3 faces.

## Structure

```
VisionTimer/        app target (Xcode synchronized folder; files on disk are in the target)
  Capture/          camera session
  Detection/        HandDetector implementations (zone differencing, Vision hand pose)
  Timing/           pure TimerStateMachine and its event types
  Storage/          SwiftData models
  Views/            SwiftUI
  Sync/             (later) network + AWS sync layer, separate module
infra/              (later) infrastructure-as-code, outside the Xcode project
```

## Swift/Xcode gotchas for this project

- The Xcode 26 template sets `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`, so every type is
  main-actor by default. Camera delegates, the state machine, and detection code must be marked
  `nonisolated`.
- `GENERATE_INFOPLIST_FILE = YES`: there is no Info.plist file. Info keys such as
  `NSCameraUsageDescription` are build settings (`INFOPLIST_KEY_...`), edited on the target's Info tab.
- Don't ignore `project.pbxproj`; do ignore `xcuserdata/`.

## Milestones

1. **First milestone (current):** live front-camera preview at a locked 60 fps that logs each
   frame's `presentationTimeStamp` and the gap between frames, to confirm steady ~16.7 ms spacing
   and no dropped frames. Includes the `NSCameraUsageDescription` key.
   Do not build the state machine, UI polish, solve detection, or AWS work before this works.
2. Zone-differencing detector + replay harness, then Vision hand pose, compared.
3. State machine + unit tests.
4. SwiftData storage, stats, Charts, scrambles.
5. Solve mode experiment.
6. AWS sync (later, see below).

## Reminders / deferred ideas

- Inspection time (Stackmat-style 15 s): skipped for now. Remind me later; it should be a new
  state in the state machine's enum.
- Flicker handling: the state machine resets strictly when a hand leaves while arming. If detector
  noise needs smoothing, add a separate debouncer between detector and state machine, not inside it.

## Later: AWS sync

Only after the timer and local storage work. SwiftData stays the source of truth; sync runs in the
background and the timer never waits on the network; it must work fully offline.
Cognito (auth, no AWS keys in the app), API Gateway + Lambda (REST), DynamoDB (solves keyed by
user and timestamp), optional S3 for clips, all as IaC (CDK or Terraform). Track unsent solves and
handle multi-device conflicts. Prefer `URLSession` over Amplify. Set an AWS budget alert before
creating anything. Design as a separate module so the app has no hard dependency on the network layer.
