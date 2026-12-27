# Daksh Jain

B.S. Computer Science & Engineering student at UCLA, Class of 2030. I work on traffic simulation, computer vision benchmarks, and embedded robotics.

- **Traffic and control simulation:** finding stop-and-go waves on I-405 through the Sepulveda Pass in Caltrans PeMS loop-detector data, and testing whether bilateral vehicle control damps them.
- **Applied ML and computer vision:** benchmarking MediaPipe's automated pose annotations against manual MPII labels, co-authored and published in the *Journal of Student Research* (2025).
- **Embedded robotics and web tools:** PROS/LemLib and Road Runner competition robot code, an Arduino irrigation controller, and a Next.js recruiting calendar for UCLA business clubs.

Analyst at Bruin Sports Analytics · Founder of SmartBins

## Featured projects

| Project | What it does | Stack |
|---|---|---|
| [**Phantom Jams on the 405**](https://github.com/DuckyMaster546/phantom-jams-405) | Ring-road simulation and PeMS wave-detection pipeline for backward-moving stop-and-go waves on I-405. In the 30-car demo, one car starting 0.8 m/s slower produces jam waves moving upstream at −13.69 km/h; switching to bilateral control cuts the speed spread from 16.66 to 0.01 km/h. Real-data, incident-filtered results are pending CHP incident logs. | Python, NumPy, pandas, matplotlib |
| [**MediaPipe Pose Annotation**](https://github.com/DuckyMaster546/mediapipe-pose-annotation) | Code for my co-authored JSR 2025 paper comparing MediaPipe pose keypoints with manual MPII annotations. Reproduces the paper's metrics (point variance 1,432,488.95, MSE 46,209.32, 98.85% error rate at 50 px) and adds a per-joint view: 29.19% of joints are more than 50 px off. | Python, MediaPipe, TensorFlow/Keras |
| [**Bruin Recruiting Hub**](https://github.com/dxx-912/UBS-Club-Hub) · [live](https://ubs-club-hub.vercel.app/) | Recruiting events and deadlines for UCLA business clubs in one calendar, fed by website, Google Form and Instagram sources through an admin review queue. Team project with Daniel Xing. | Next.js, Supabase, Instagram Graph API |
| [**VEX High Stakes · Team 19359A**](https://github.com/DuckyMaster546/vex_highstakes_19359A) | 2024–2025 VEX V5 competition robot code: 6-motor drivetrain, tracking-wheel odometry, PID-controlled Lady Brown, colour-sorting intake, and a nine-part programming skills autonomous. | C++, PROS 4.1.1, LemLib 0.5.5 |
| [**Smart Irrigation**](https://github.com/DuckyMaster546/Smart-Irrigation) · [Devpost](https://devpost.com/software/smart-irrigation-u3jm96) | Arduino Uno controller that reads soil moisture and DHT11 temperature/humidity, classifies the soil as Dry, Moist or Wet, and drives a pump. Decision logic is covered by 4,127 host-side checks. Team project. | C++, Arduino |
| [**FTC Into the Deep · Road Runner**](https://github.com/DuckyMaster546/FTC-CyberTech-IntoTheDeepRR) | FTC Into the Deep (2024–2025) team code on Road Runner: mecanum drive, dead-wheel localization, tuning OpModes, and sample/specimen autonomous routines. | Java, Road Runner |

### Tech I work with

**Languages:** Python · C++ · Java · JavaScript · SQL

**Tools & libraries:** Git · Jupyter · OpenCV · MediaPipe · TensorFlow Lite · NumPy · pandas · matplotlib

Reach out! [LinkedIn](https://www.linkedin.com/in/dkshjain/) | [Instagram](https://www.instagram.com/dksh_jain/) | dakshjain@ucla.edu
