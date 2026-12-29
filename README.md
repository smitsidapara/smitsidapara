# Hi, I'm Smit

I'm a master's student in autonomous driving at Hochschule Coburg, Germany, with a background in computer science. I build driver-assistance software and measure where it fails.

**I'm looking for a working student (Werkstudent) position in autonomous driving or AI.**

## Projects

### [Monocular ADAS Perception](https://github.com/smitsidapara/monocular-adas-perception)

How well can a single camera judge distance and time-to-collision? Checked against LiDAR on real KITTI drives.

[<img src="https://raw.githubusercontent.com/smitsidapara/monocular-adas-perception/HEAD/docs/demo.gif" width="600" alt="Camera view with distance and time-to-collision labels, next to a bird's-eye view comparing camera and LiDAR">](https://github.com/smitsidapara/monocular-adas-perception)

- Median distance error of 13.8% and median time-to-collision error of 0.49 s
- Detection, tracking, depth, Kalman filter and sensor calibration, with ONNX Runtime for speed

`Python` `PyTorch` `YOLO` `ONNX Runtime` `OpenCV`

### [AEB Test Bench](https://github.com/smitsidapara/aeb-test-bench)

When does automatic emergency braking avoid a crash? A simulator that replays the real camera errors from the first project.

[<img src="https://raw.githubusercontent.com/smitsidapara/aeb-test-bench/HEAD/docs/crash_rate.png" width="600" alt="Crash rate by speed for a perfect sensor, a filtered perfect sensor and real camera errors">](https://github.com/smitsidapara/aeb-test-bench)

- Crashes rise from 20% of the collision cases with a perfect sensor to 43% with real camera errors
- Scenarios modelled on Euro NCAP rear-end tests, with confidence intervals and tests on every push

`Python` `C++17` `pybind11` `pytest` `GitHub Actions`

### [Daybreak](https://github.com/smitsidapara/daybreak)

A web app that replaces the stock app of my fitness band. It connects over Bluetooth and keeps all data on your device. [Try it with sample data](https://smitsidapara.github.io/daybreak/)

[<img src="https://raw.githubusercontent.com/smitsidapara/daybreak/HEAD/docs/cover.jpg" width="600" alt="Daybreak's Today screen at four times of day">](https://smitsidapara.github.io/daybreak/)

`JavaScript` `Web Bluetooth` `WebGL`
