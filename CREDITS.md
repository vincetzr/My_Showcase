# Project credits

[Back to the showcase](README.md)

## RefSolver

Edward Kim, Yohan Karunanayake and Hanna Kurniawati introduced RefSolver and the Navigation1 benchmark in [*Reference-Based POMDPs*](https://papers.neurips.cc/paper_files/paper/2023/file/7ffb2b550ff6a75c536b279348a93fb0-Paper-Conference.pdf) at NeurIPS 2023. Their work builds on pomdp_py by Kaiyu Zheng and Stefanie Tellex. The TurtleBot3 Burger simulation model comes from [ROBOTIS](https://github.com/ROBOTIS-GIT/turtlebot3_simulations) under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

I built the ROS 2 integration, motion controller and experiment scripts. The cover traces the measured grid positions from seed 233 on a simplified map. Both replays use that successful run. The shorter clip spans 01:12–01:25 of the full replay. The table reports all 256 trials in each setting.

<details>
<summary>License notice from the navigation project</summary>

This notice applies to the underlying navigation project.

```text
MIT License

Copyright (c) 2023 RDLLab
Copyright (c) 2024-2026 vincetzr (ROS 2 / Gazebo bridge and experiment scripts)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

## Traffic simulation

**Connected passenger cars.** The chart uses the revised [Eclipse SUMO](https://sumo.dlr.de/) simulations on a synthetic 5 × 5 km grid. The route illustration shows how a detour works. It is separate from the Jakarta replay.

I used the same ten traffic schedules (seeds 101–110) for each connection level. The comparison covers 11,000 scheduled trips per setting, including motorcycles. The grid used traffic-responsive signals, local backup routing and speed advice for groups of connected cars. At 100%, every passenger car could receive advice. Motorcycles remained independent.

Waiting time counts seconds spent stopped, excluding scheduled stops. I averaged the ten run means for each setting and calculated the 29.5% reduction before rounding. The comparison with clear roads uses the separate normal-traffic runs at 0%, 60% and 100% connectivity.

**Jakarta roundabout.** The map uses data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) from the [JakSim extract](https://github.com/alexandephilia/JakSim/blob/e3985e71266cfe8767d741f878751410de3b1711/public/data/jakpus.json.gz), available under the [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/). The vehicles, roadside sensors, demand and control decisions are simulated.

The replay shows the final 20 seconds of two five-minute simulations, with positions interpolated between one-second samples. The counters start at 08:00, exclude vehicles already on the roundabout and count entries from Thamrin and Sudirman. A vehicle travelling below 0.1 m/s counts as stopped.

## E-Scooter Charging App

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/). The app places virtual charging points at stores for the demonstration. A pin does not indicate that a store operates a charger.

The screens use a sample profile, licence plate, balance, charging history and plans. Store names and brand marks belong to their respective owners.

## Audiobook sample

The reading comes from “Down the Rabbit-Hole” in Lewis Carroll’s *Alice’s Adventures in Wonderland* (1865). The original English text is in the public domain. The app generated the narration with the synthetic Hadley voice from [Gradium’s Phonon 31M](https://huggingface.co/gradium/phonon-31m-en). The waveform on the project card shows the amplitude of the recorded sample over time.

The 39-second MP3 and the silent screen recording are separate excerpts. The recording demonstrates estimated word timing in the reader.

## Reuse

© 2026 Vincent Tanumihardja. All rights reserved for original portfolio text and graphics. Third-party material retains its own terms.
