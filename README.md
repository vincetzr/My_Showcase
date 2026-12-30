<h1><picture><source media="(max-width: 540px)" srcset="assets/cover-mobile.webp"><img src="assets/cover.webp" width="100%" alt="Vincent Tanumihardja · Robotics, computer vision and applied AI. The cover follows a TurtleBot3 route recorded in Gazebo."></picture></h1>

<a name="projects"></a>
<p align="center">
  <a href="#refsolver-in-gazebo"><picture><source media="(max-width: 540px)" srcset="assets/index/robot-small.webp"><img width="49%" src="assets/index/robot.webp" alt="RefSolver in Gazebo"></picture></a>
  <a href="#urban-traffic-simulator"><picture><source media="(max-width: 540px)" srcset="assets/index/traffic-small.webp"><img width="49%" src="assets/index/traffic.webp" alt="Urban Traffic Simulator"></picture></a><br>
  <a href="#e-scooter-charging-app"><picture><source media="(max-width: 540px)" srcset="assets/index/scooter-small.webp"><img width="49%" src="assets/index/scooter.webp" alt="E-Scooter Charging App"></picture></a>
  <a href="#audiobook-generator"><picture><source media="(max-width: 540px)" srcset="assets/index/audio-small.webp"><img width="49%" src="assets/index/audio.webp" alt="Audiobook Generator"></picture></a>
</p>

## RefSolver in Gazebo

I tested how a robot navigates a simulated maze when it’s unsure of its position.

<details>
<summary><strong>View replay and results</strong></summary>

`ROS 2` `Gazebo` `Python` `TurtleBot3`

I built a ROS 2 bridge and controller to connect [RefSolver](CREDITS.md#refsolver) to a TurtleBot3 in Gazebo. I compared each command with the target cell and the robot’s final position.

**Step 39.** The planner chose north, but the model simulated a slip east. The robot stopped **3.3 mm** from the centre of the eastern cell.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/refsolver/step-39.png">
  <img src="assets/refsolver/step-39.gif" width="100%" alt="A map and chase camera show the simulated TurtleBot3 moving east after a north command at step 39, then returning west.">
</picture>

*Navigation1, seed 233 · 5× motion speed with shorter planning pauses · [Watch the full 73-step run](assets/refsolver/seed-233.gif)*

**512 trials.** I ran the same 256 seeds in each environment, allowing up to 180 steps and 30 seconds of planning per step.

| Outcome | Model only | Gazebo |
| --- | ---: | ---: |
| Reached a goal | 85 (33.2%) | 78 (30.5%) |
| Entered a danger zone | 127 | 129 |
| Solver error | 14 | 18 |

The robot reached the expected cell on all 19,435 steps, including steps without movement. Across 16,121 moves, average position error was **4.2 mm**. The difference in goal rates was inconclusive (Fisher’s exact test, p = 0.569).

[![Distributions of discounted reward, position error and heading error. The reward comparison excludes trials with solver errors.](assets/refsolver/benchmark.png)](assets/refsolver/benchmark.png)

*The reward comparison excludes trials with solver errors.*

[↑ All projects](#projects)

</details>

## Urban Traffic Simulator

I’m exploring whether a fully automated city could avoid rush-hour traffic jams.

<details>
<summary><strong>View simulations and results</strong></summary>

`SUMO` `Python` `JavaScript` `OpenStreetMap`

Smart street lamps detect queues, signals adjust their timing and cars share braking warnings. District controllers suggest detours while a central controller checks routes across districts.

**City grid.** During an eight-minute road blockage, the central service, one district controller and one sensor were offline. A neighbouring district could still send detours.

Connecting all passenger cars reduced average time stopped by **29.5%**, from 60.2 to 42.4 seconds per trip. Motorcycles stayed independent. The test measured car connectivity, one part of full automation.

<a href="assets/traffic/connectivity.webp"><picture>
  <source media="(max-width: 540px)" srcset="assets/traffic/connectivity-small.webp">
  <img src="assets/traffic/connectivity.webp" width="100%" alt="Average time stopped per trip fell from 60.2 seconds with no connected cars to 53.2 at 30% connectivity, 47.5 at 60% and 42.4 at 100%.">
</picture></a>

Across ten matched schedules (11,000 trips per setting), mean trip time fell from 548.6 to 529.5 seconds. Hard braking rose slightly. On clear roads, waiting stayed close to 28 seconds at every connectivity level.

**Jakarta.** At Bundaran HI, I let cars enter separate open lanes together. In five minutes, entries rose from **50 to 111** and the average number waiting fell from 46.6 to 8.8.

<a href="assets/traffic/roundabout.gif"><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/traffic/results.webp">
  <img src="assets/traffic/roundabout.gif" width="100%" alt="Two simulated runs at Bundaran HI. The original controller leaves a queue on Sudirman. With parallel entry, more vehicles join the circle.">
</picture></a>

*Last 20 seconds at 1.25× · Orange means stopped, green means moving · [Final frame](assets/traffic/results.webp) · Map © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)*

Both runs started at 08:00 with 4,275 vehicles on 9,842 road sections, weekday demand, seed 563 and no incidents.

| Measure | Original | Parallel entry |
| --- | ---: | ---: |
| Entries at Bundaran HI in 5 min | 50 | 111 |
| Completed trips across the network in 5 min | 3,697 | 3,678 |
| Entries at Bundaran HI in 15 min | 153 | 323 |
| Completed trips across the network in 15 min | 12,706 | 12,855 |

The shorter queue was a local result. The network completed 19 fewer trips after five minutes and 149 more after fifteen.

[↑ All projects](#projects)

</details>

## E-Scooter Charging App

Riders can find a compatible charger and track a simulated charge from scan to receipt.

<details>
<summary><strong>View app walkthrough</strong></summary>

`React` `Leaflet` `Zustand` `Tailwind CSS`

I built this mobile web app in Bahasa Indonesia for riders in Jakarta. The demo uses real store locations and simulated chargers, availability and prices.

**Scan & Charge.** A Gesits rider chooses Jalan Lontar. The last screen shows five minutes of charging in 12 seconds.

<p align="center">
  <a href="assets/e-scooter-charging-app/station.webp"><img width="32%" src="assets/e-scooter-charging-app/station.webp" alt="The Jalan Lontar station shows three of four slots available and lists Gesits as compatible."></a>
  <a href="assets/e-scooter-charging-app/scan.webp"><img width="32%" src="assets/e-scooter-charging-app/scan.webp" alt="Scan and Charge offers a camera scan or a demo without a QR code."></a>
  <a href="assets/e-scooter-charging-app/session.gif"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/e-scooter-charging-app/receipt.webp"><img width="32%" src="assets/e-scooter-charging-app/session.gif" alt="Charging progress, energy and running cost, ending with a 2.5 kWh receipt for Rp 4.500."></picture></a>
</p>

*The [receipt](assets/e-scooter-charging-app/receipt.webp) shows 2.5 kWh × Rp 1.800/kWh = **Rp 4.500**. Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).*

**Profile and plans.** Riders can switch tabs without losing their selected scooter or stop. Each receipt stays linked to the original station. Plans are for comparison only.

<p align="center">
  <a href="assets/e-scooter-charging-app/account.webp"><img width="38%" src="assets/e-scooter-charging-app/account.webp" alt="Sample Gesits rider profile with a demo wallet and recent charges."></a>
  <a href="assets/e-scooter-charging-app/plans.webp"><img width="38%" src="assets/e-scooter-charging-app/plans.webp" alt="Harian, Bulanan and Rider Pro plans with example prices and energy limits."></a>
</p>

[↑ All projects](#projects)

</details>

## Audiobook Generator

Turn PDFs, Word documents and notes into audiobooks on your device.

<details>
<summary><strong>Listen to a sample</strong></summary>

`WebAssembly` `Web Workers` `IndexedDB` `Text-to-speech`

**[Listen to Alice’s Adventures in Wonderland](assets/audiobook/alice.mp3?raw=true)** · 39 seconds · MP3 · Hadley, a synthetic voice

<p align="center">
  <a href="assets/audiobook/read-along.gif"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/audiobook/chapter.webp"><img width="56%" src="assets/audiobook/read-along.gif" alt="An underline follows the narration word by word in Down the Rabbit-Hole."></picture></a>
  <a href="assets/audiobook/mobile.webp"><img width="40%" src="assets/audiobook/mobile.webp" alt="The mobile reader with playback speed, 15-second skips, a sleep timer and a bookmark button."></a>
</p>

*Choose a voice, edit the text and start listening while the rest of the chapter loads.*

**Read along.** The voice model returns audio without word timestamps. I used pauses and estimated word lengths to time the underline and let readers jump to any line.

**Resume and export.** The browser saves each finished section, its audio and the reader’s place. If conversion stops, it resumes from the last finished section. Readers can export a single MP3 with chapter marks, individual chapters or a ZIP with a playlist.

[↑ All projects](#projects)

</details>

---

**Vincent Tanumihardja** · [@vincetzr](https://github.com/vincetzr) · [Credits and reuse](CREDITS.md)
