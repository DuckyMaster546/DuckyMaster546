# Daksh Jain

B.S. Computer Science & Engineering student at UCLA, Class of 2030. I work on traffic simulation, computer vision benchmarks, and embedded robotics.

- **Traffic and control simulation:** an NGSIM US-101–calibrated traffic simulator for phantom (stop-and-go) jams, testing whether a small share of cloud-connected automated vehicles can smooth them under realistic conditions.
- **Applied ML and computer vision:** benchmarking MediaPipe's automated pose annotations against manual MPII labels, co-authored and published in the *Journal of Student Research* (2025).
- **Embedded robotics and web tools:** PROS/LemLib and Road Runner competition robot code, an Arduino irrigation controller, and a Next.js recruiting calendar for UCLA business clubs.

Analyst at Bruin Sports Analytics · Founder of SmartBins

## Featured projects

| Project | What it does | Stack |
|---|---|---|
| [**Phantom Jams**](https://github.com/DuckyMaster546/phantom-jams) · [live](https://duckymaster546.github.io/phantom-jams/) · [paper](https://github.com/DuckyMaster546/phantom-jams/blob/main/paper/phantom_jams_405.pdf) | NGSIM US-101–calibrated traffic simulator for phantom (stop-and-go) jams and connected-AV control. On a US-101-matched 2-lane bottleneck, 10% Cloud Look-Ahead AVs add `+74.5 ± 48.5 veh/h` throughput and halve the peak upstream slowdown (`32.2 → 15.2 km/h`); the gain holds under a 10 s cloud delay and 30% dropped updates. Simulation only, one corridor and dataset; 2% and 5% AV shares show no significant gain. 0 collisions across all runs. | Python, NumPy, pandas, matplotlib |
| [**MediaPipe Pose Annotation**](https://github.com/DuckyMaster546/mediapipe-pose-annotation) | Code for my co-authored JSR 2025 paper comparing MediaPipe pose keypoints with manual MPII annotations. Reproduces the paper's metrics (point variance 1,432,488.95, MSE 46,209.32, 98.85% error rate at 50 px) and adds a per-joint view: 29.19% of joints are more than 50 px off. | Python, MediaPipe, TensorFlow/Keras |
| [**Bruin Recruiting Hub**](https://github.com/dxx-912/UBS-Club-Hub) · [live](https://ubs-club-hub.vercel.app/) | Recruiting events and deadlines for UCLA business clubs in one calendar, fed by website, Google Form and Instagram sources through an admin review queue. Team project with Daniel Xing. | Next.js, Supabase, Instagram Graph API |
| [**UCLA Course Planner**](https://github.com/DuckyMaster546/ucla-course-planner) · [live](https://ucla-course-planner.vercel.app/) | Open-source, interactive degree planner for UCLA Samueli Engineering students covering all 10 majors, with freshman and transfer paths, minors, study abroad, and what-if scenarios. One shared planning engine powers the web app, a CLI, and a stateless MCP server that lets AI assistants like Claude, ChatGPT, Gemini, and Grok help plan. Unofficial; not affiliated with UCLA. | TypeScript, Next.js |
| [**VEX High Stakes · Team 19359A**](https://github.com/DuckyMaster546/vex_highstakes_19359A) | 2024–2025 VEX V5 competition robot code: 6-motor drivetrain, tracking-wheel odometry, PID-controlled Lady Brown, colour-sorting intake, and a nine-part programming skills autonomous. Co-developed with Akshat Sehgal ([@the-akze](https://github.com/the-akze)). | C++, PROS 4.1.1, LemLib 0.5.5 |
| [**Smart Irrigation**](https://github.com/DuckyMaster546/Smart-Irrigation) · [Devpost](https://devpost.com/software/smart-irrigation-u3jm96) | Arduino Uno controller that reads soil moisture and DHT11 temperature/humidity, classifies the soil as Dry, Moist or Wet, and drives a pump. Decision logic is covered by 4,127 host-side checks. Team project. | C++, Arduino |
| [**FTC Into the Deep · Road Runner**](https://github.com/DuckyMaster546/FTC-CyberTech-IntoTheDeepRR) | FTC Into the Deep (2024–2025) team code on Road Runner: mecanum drive, dead-wheel localization, tuning OpModes, and sample/specimen autonomous routines. | Java, Road Runner |

## Team & collaborative contributions

**[MediaPipe Pose Annotation](https://github.com/DuckyMaster546/mediapipe-pose-annotation)**
- Co-author of *Viability of Automating Annotation Through MediaPipe's Effectiveness on Pose Points Model Accuracy*, *Journal of Student Research*, Vol. 14, Issue 1 (2025).
- Refactored the original notebooks into a typed `src/pose_annotation/` package with a CLI and pytest suite, and reproduced the paper's annotation metrics.

**[VEX High Stakes · Team 19359A](https://github.com/DuckyMaster546/vex_highstakes_19359A)** — co-developed by Daksh Jain ([@DuckyMaster546](https://github.com/DuckyMaster546)) and Akshat Sehgal ([@the-akze](https://github.com/the-akze))
- Early-season robot code (Aug–Nov 2024): initial project upload, tracking-wheel configuration, intake and clamp code, a chassis fix, and doinker, intake lift and wall stake functions.
- Wrote the repository documentation: hardware and port map, PID constants, driver controls, and an autonomous route breakdown with LemLib route exports for visualization.

**[FTC Into the Deep · Road Runner](https://github.com/DuckyMaster546/FTC-CyberTech-IntoTheDeepRR)** (CyberTech, with [@aditya-v0921](https://github.com/aditya-v0921) and Aadith)
- Authored the Road Runner 1.0.1 rewrite on FTC SDK 10.1.1, including mecanum drive setup, three-dead-wheel odometry tuning, and TeleOp controls.
- Built the `MeepMeep` 4-specimen and 4-sample path-planning simulations and the `CompDay` competition autonomous OpModes, following the earlier [FTC-CyberTech-IntoTheDeep](https://github.com/DuckyMaster546/FTC-CyberTech-IntoTheDeep) season repo.

**[Bruin Recruiting Hub](https://github.com/dxx-912/UBS-Club-Hub)** (with Daniel Xing)
- Built the Phase 3 Instagram sync ([PR #1](https://github.com/dxx-912/UBS-Club-Hub/pull/1), merged): each pipeline run reads clubs' recent public posts through Meta's Business Discovery API (Instagram Graph API) and sends them through the same extraction, dedupe and pending-review flow as websites.
- Handled personal, private and missing accounts as skipped rather than failed, and kept the access token out of URLs and logs.
- Added 18 tests for the Instagram client, handle normalization and error handling; the suite passed 111 tests with lint, typecheck and build.

**[Smart Irrigation](https://github.com/DuckyMaster546/Smart-Irrigation)**
- Developed the code and logic for sensor integration, and edited the demo video (per the [Devpost page](https://devpost.com/software/smart-irrigation-u3jm96)).

## Open-source templates

- [**Digital Hearth Template**](https://github.com/DuckyMaster546/digital-hearth-template) — Open-source template for a private web hub for a couple or loved ones, built with TanStack Start, Supabase, and Vercel.

## Tools

Python · C++ · Java · JavaScript · SQL · Git · Jupyter · NumPy · pandas · matplotlib · OpenCV · MediaPipe · TensorFlow · Next.js · Supabase · Arduino · PROS · LemLib

[LinkedIn](https://www.linkedin.com/in/dkshjain/) · [ORCID](https://orcid.org/0009-0009-6028-9532) · [Instagram](https://www.instagram.com/dksh_jain/) · dakshjain@ucla.edu
