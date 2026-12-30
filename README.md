# Hi, I'm Smit

I'm a master's student in autonomous driving at Hochschule Coburg, Germany, with a background in computer science. I build perception and driver-assistance software, and I test it on real driving data.

**I'm looking for a working student (Werkstudent) position in autonomous driving or AI.**

## Autonomous driving projects

All four build on KITTI, a public dataset recorded on real roads.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/smitsidapara/lidar-object-detection"><img src="images/lidar-object-detection.gif" width="100%" alt="LiDAR Object Detection"></a>
<h3><a href="https://github.com/smitsidapara/lidar-object-detection">LiDAR Object Detection</a></h3>
<p>Finds cars, people and cyclists in LiDAR scans with classic geometry, live in ROS 2. <b>Up to 20 m away, 77% of labelled objects get a box that fits, in about 10-12 ms per scan.</b></p>
<p><code>C++17</code> <code>ROS 2</code> <code>RViz</code> <code>Docker</code> <code>GoogleTest</code></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/smitsidapara/monocular-adas-perception"><img src="images/monocular-adas-perception.gif" width="100%" alt="Monocular ADAS Perception"></a>
<h3><a href="https://github.com/smitsidapara/monocular-adas-perception">Monocular ADAS Perception</a></h3>
<p>Judges distance and time-to-collision from one camera, checked against LiDAR. <b>Median time-to-collision error of 0.49 s and median distance error of 13.8%.</b></p>
<p><code>Python</code> <code>PyTorch</code> <code>YOLO</code> <code>ONNX Runtime</code> <code>OpenCV</code></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/smitsidapara/aeb-test-bench"><img src="images/aeb-test-bench.png" width="100%" alt="AEB Test Bench"></a>
<h3><a href="https://github.com/smitsidapara/aeb-test-bench">AEB Test Bench</a></h3>
<p>Simulates automatic emergency braking with real camera errors, in scenarios modelled on Euro NCAP. <b>Measures what those errors cost: crashes rise from 20% to 43% of the collision cases.</b></p>
<p><code>Python</code> <code>C++17</code> <code>pybind11</code> <code>pytest</code></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/smitsidapara/drive-video-search"><img src="images/drive-video-search.png" width="100%" alt="Driving Video Search"></a>
<h3><a href="https://github.com/smitsidapara/drive-video-search">Driving Video Search</a></h3>
<p>Finds moments in driving video from one sentence, such as "cyclist closer than 10 m". <b>Combines image search with measured LiDAR distance and time-to-collision.</b></p>
<p><code>Python</code> <code>CLIP</code> <code>FastAPI</code> <code>SQLite</code> <code>Docker</code></p>
</td>
</tr>
</table>

## Also

**[Daybreak](https://github.com/smitsidapara/daybreak):** a web app that replaces the stock app of my fitness band. It connects over Bluetooth and keeps all data on your device. [Try it with sample data](https://smitsidapara.github.io/daybreak/). `JavaScript` `Web Bluetooth` `WebGL`

<sub>Images made from the <a href="https://www.cvlibs.net/datasets/kitti/">KITTI Vision Benchmark Suite</a> (Geiger et al., 2013), CC BY-NC-SA 3.0.</sub>
