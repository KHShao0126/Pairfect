# Pairfect
 
**AI-assisted coaching for table tennis doubles: single-camera player tracking, after-rally audio cues, and post-game video review on iOS.**
 
<p align="center">
  <img src="assets/teaser.jpg" alt="Pairfect system pipeline and coaching outputs" width="900">
</p>
 
In table tennis doubles, each player has to move with their partner, not only on their own. After every shot the hitter must clear the partner's path, rotate out to the correct side, and recover behind the partner, all within a second or two. Novice and intermediate players find this hard to learn, and most existing AI table tennis tools focus on individual strokes, ball tracking, or match statistics rather than **how two players move together**.
 
Pairfect is an iOS app that watches a doubles pair through one phone camera, checks their footwork against a coach-informed rotation model, and gives feedback in two ways:
 
- **(A) After-rally audio coaching**: short spoken cues (e.g. through AirPods) as soon as a rally ends.
- **(B) Post-game video analysis**: the recorded session with timestamped suggestions, a coordination score, and 2D movement trajectories.
 
---
 
## Features
 
- 📱 **Single-device setup**: runs on one iPhone using the rear wide-angle camera. No external cameras, wearables, or instrumented equipment.
- 📐 **Three-tap table calibration**: tap the left, center, and right points of the table's near edge to set up a table-relative coordinate system, so the rules work across phone positions and table sizes.
- 🧍‍🧍 **Two-player tracking**: Apple Vision human detection with a body-pose fallback, stable Player1/Player2 identities, and automatic detection of the current hitter.
- ⏱️ **Automatic rally segmentation**: rallies start and end based on player motion, so there are no manual start/stop buttons.
- 🗣️ **After-rally audio feedback**: rule-engine events turned into speech with `AVSpeechSynthesizer`.
- 🎬 **Post-game review**: synchronized video playback, AI suggestion cards, a review timeline with event markers, a coordination score, and a 2D court map with movement trails.
- 📂 **Imported video support**: external videos without tracking data are re-analyzed frame by frame.
 
## Doubles Rotation Model
 
Based on interviews with two professional table tennis coaches, Pairfect models doubles rotation as a simple **side-out-and-back** movement: the hitter exits toward the side of the table where they hit, then recovers behind the partner.
 
<p align="center">
  <img src="assets/zone_model.png" alt="Three-zone model: Hitting Zone, Rotation Zones, Ready Zone" width="900">
</p>
 
The area in front of the table is divided into a **Hitting Zone**, two side **Rotation Zones**, and a **Ready Zone**. Pairfect detects the four beginner errors the coaches identified most often:
 
| Error | What it means |
|---|---|
| Stayed in the hitting zone too long | The hitter blocks the partner's space to step in |
| Moved to the wrong side | Rotated out toward the wrong side, so the partner has to compensate |
| Moved straight back after hitting | Skipped the side exit and retreated directly, which risks collisions |
| Stopped on the side after rotating out | Never recovered to the ready zone behind the partner |
 
## How It Works
 
```
Camera (AVFoundation)
   │
   ▼
Vision pipeline ── VNDetectHumanRectanglesRequest
   │                └─ fallback: VNDetectHumanBodyPoseRequest
   ▼
Select 2 foreground players → track identities → smooth boxes
   │
   ▼
Project foot points into calibrated table coordinates → determine hitter
   │
   ├─► Rally segmentation (motion-based start/end)
   ├─► Spatial rule engine (zone-based error events)
   │      └─► After-rally audio cues (AVSpeechSynthesizer)
   └─► Recording (AVAssetWriter, H.264 MOV) + JSON tracking sidecar
                                   │
                                   ▼
                        Post-game review interface
```
 
**Recording and sidecar.** Each session is saved as a standard H.264 `.mov` file with a JSON sidecar next to it. The sidecar holds the sampled player tracks, rally intervals, feedback events, and handedness mode, so the review screen can rebuild the analysis without re-running detection. The video itself stays playable and exportable on its own.
 
**Imported videos.** If a video has no sidecar, Pairfect samples frames with `AVAssetReader`, re-runs the Vision pipeline, and estimates positions from bounding-box foot points with a simple perspective compensation, since no table calibration is available.
 
## Post-Game Review
 
<p align="center">
  <img src="assets/video_review.jpg" alt="Video review interface with AI suggestion and timeline" height="520">
  &nbsp;&nbsp;
  <img src="assets/coordination_score.jpg" alt="Coordination score card" height="380">
</p>
 
The review screen combines synchronized video, AI suggestion cards, timeline markers that jump to each detected event, and a 2D court map. A **coordination score** gives an at-a-glance summary:
 
```
Total Penalty              = Σ (Error Count_i × Error Weight_i)
Average Penalty per Rally  = Total Penalty / Rally Count
Coordination Score         = 100 − Average Penalty per Rally × 10
```
 
Error weights, from highest to lowest: wrong exit direction > direct retreat to the ready zone > failing to clear the hitting zone > missing ready-zone recovery.
 
## Tech Stack
 
| | |
|---|---|
| Language / UI | Swift 5, SwiftUI |
| Camera & recording | AVFoundation (`AVCaptureSession`, `AVAssetWriter`, `AVAssetReader`) |
| Player detection | Vision (`VNDetectHumanRectanglesRequest`, `VNDetectHumanBodyPoseRequest`) |
| Playback | AVKit |
| Video import | PhotosUI, CoreTransferable |
| Speech feedback | `AVSpeechSynthesizer` |
 
## Getting Started
 
**Requirements**
- A Mac with Xcode
- A physical iPhone (the iOS Simulator has no camera)
 
**Run**
1. Clone this repository and open the Xcode project.
2. Select your iPhone as the run destination and set your own signing team.
3. Build and run, then allow camera access when prompted.
 
**Recording a session**
1. Mount the phone in **landscape** near the table, behind the two players, so both are in frame.
2. Select the players' handedness mode.
3. Tap the **left**, **center**, and **right** points of the table's near edge. Recording starts automatically.
4. Play. Rallies are detected automatically, and audio feedback plays after each one.
5. Save the session and open it from the in-app video library to review.
 
> Note: the current rule engine implements the right-handed / right-handed rotation pattern.
 
## User Study
 
We compared Pairfect with unaided self-review of gameplay videos in a counterbalanced within-subject study with **6 participants (3 doubles teams)**. Each condition included three drills (alternating wide placement, one-side pressure, short–long alternation) and an 11-point match.
 
| Dimension (4-point Likert) | Mean |
|---|---|
| Ease of understanding | 3.67 |
| Error awareness | 3.40 |
| Helpfulness | 3.00 |
| Confidence in positioning | 3.00 |
| Feedback timing | 2.83 |
| Mental demand | 3.67 |
 
- **4 of 6** participants preferred the **hybrid** audio + post-game format.
- Timestamped suggestions made positioning errors easier to find and revisit than self-review.
- Participants saw Pairfect as a **coaching aid, not a coach replacement**. They asked for shorter audio cues and better handling of necessary or unusual movements.
 
## Limitations & Future Work
 
- One phone camera can't reliably see the whole table or track the ball, so feedback currently covers **player positioning and rotation only**, not ball trajectory, placement, or spin.
- Necessary or unusual recovery movements are sometimes flagged as errors. A future version could let players or coaches dismiss or relabel feedback.
- Planned directions: serve and receive training, spin-recognition exercises, and richer sensing (multiple cameras, higher frame rates, depth, or lightweight wearable markers).
 
## Authors
 
- **Kai-Hsin Shao**\* (National Taiwan University)
- **Wei-Si Chen**\* (National Taiwan University)
- **Mike Y. Chen** (National Taiwan University)
 
\* Equal contribution
 
## Citation
 
```bibtex
@misc{shao2026pairfect,
  title  = {Pairfect: AI-Assisted Coaching for Table Tennis Doubles},
  author = {Shao, Kai-Hsin and Chen, Wei-Si and Chen, Mike Y.},
  year   = {2026},
  note   = {National Taiwan University}
}
```
