<h1><picture><source media="(max-width: 540px)" srcset="assets/cover-mobile.webp"><img src="assets/cover.webp" width="100%" alt="Vincent Tanumihardja · Robotics, computer vision and applied AI. The cover follows a TurtleBot3 route recorded in Gazebo."></picture></h1>

<a name="projects"></a>
<p align="center">
  <a href="#refsolver-in-gazebo"><picture><source media="(max-width: 540px)" srcset="assets/index/robot-small.webp"><img width="49%" src="assets/index/robot.webp" alt="RefSolver in Gazebo"></picture></a>
  <a href="#urban-traffic-simulator"><picture><source media="(max-width: 540px)" srcset="assets/index/traffic-small.webp"><img width="49%" src="assets/index/traffic.webp" alt="Urban Traffic Simulator"></picture></a><br>
  <a href="#e-scooter-charging-app"><picture><source media="(max-width: 540px)" srcset="assets/index/scooter-small.webp"><img width="49%" src="assets/index/scooter.webp" alt="E-Scooter Charging App"></picture></a>
  <a href="#audiobook-generator"><picture><source media="(max-width: 540px)" srcset="assets/index/audio-small.webp"><img width="49%" src="assets/index/audio.webp" alt="Audiobook Generator"></picture></a>
</p>

## RefSolver in Gazebo

`ROS 2` `Gazebo` `Python` `TurtleBot3`

I built a ROS 2 bridge and motion controller for [RefSolver](CREDITS.md#refsolver) to drive a simulated TurtleBot3. I logged each decision, the target cell and the robot’s final position to tell planning errors from motion errors.

**At step 39**, the planner chose north. The motion model simulated a slip to the east. The robot stopped **3.3 mm** from the centre of the eastern cell.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/refsolver/step-39.png">
  <img src="assets/refsolver/step-39.gif" width="100%" alt="A map and chase camera show the simulated TurtleBot3 moving east after a north command at step 39, then returning west.">
</picture>

*Navigation1, seed 233 · 5× motion speed with shorter planning pauses · [Watch the full 73-step run](assets/refsolver/seed-233.gif)*

Across **16,121 moves**, the average position error was **4.2 mm**. The robot reached the expected cell on every logged step, yet found a goal in only **78 of 256 trials**. The planner still had to choose a safe route with limited information about the robot’s location.

<details>
<summary><strong>Compare the 512 navigation trials</strong></summary>

I ran the same 256 random seeds in the planner’s own model and in Gazebo. Each trial allowed up to 180 steps, with 30 seconds of planning per step.

| Outcome | Model only | Gazebo |
| --- | ---: | ---: |
| Reached a goal | 85 (33.2%) | 78 (30.5%) |
| Entered a danger zone | 127 | 129 |
| Solver error | 14 | 18 |

The goal rates differed by 2.7 percentage points. The comparison was inconclusive (Fisher’s exact test, p = 0.569). The motion logs showed zero cell mismatches over 19,435 steps, including steps without movement. These results apply to simulation.

[![Distributions of discounted reward, position error and heading error. The reward comparison excludes trials with solver errors.](assets/refsolver/benchmark.png)](assets/refsolver/benchmark.png)

The reward plot excludes trials with solver errors. The other two plots show position and heading error per move in Gazebo.

</details>

[↑ All projects](#projects)

## Urban Traffic Simulator

`SUMO` `Python` `JavaScript` `OpenStreetMap`

**My goal is a city without traffic jams, even at rush hour.** I built this simulator to explore a fully automated transport system where every vehicle and traffic light coordinates with the rest of the city.

Imagine a lane closes. Smart street lamps detect a growing queue. Signals adjust their timing, nearby cars share braking warnings and district controllers suggest detours before the queue blocks the next junction. A central controller looks for alternatives across districts.

**In a simulated road blockage with control outages, travellers spent 29.5% less time stopped** when every passenger car was connected. Average waiting fell from 60.2 to 42.4 seconds per trip across the network.

<a href="assets/traffic/connectivity.webp"><picture>
  <source media="(max-width: 540px)" srcset="assets/traffic/connectivity-small.webp">
  <img src="assets/traffic/connectivity.webp" width="100%" alt="Average time stopped per trip fell from 60.2 seconds with no connected cars to 53.2 at 30% connectivity, 47.5 at 60% and 42.4 at 100%.">
</picture></a>

*11,000 simulated trips per setting. This test covered one part of full automation. Passenger cars could receive advice, while motorcycles operated independently.*

**In a separate Jakarta simulation**, I tested a different idea. At Bundaran HI, a single car could reserve the whole merge. Letting vehicles enter separate open lanes together raised the number entering in five minutes from **50 to 111**. The average number waiting fell from **46.6 to 8.8**.

<a href="assets/traffic/roundabout.gif"><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/traffic/results.webp">
  <img src="assets/traffic/roundabout.gif" width="100%" alt="Two simulated runs at Bundaran HI. The original controller leaves a queue on Sudirman. With parallel entry, more vehicles join the circle.">
</picture></a>

*Last 20 seconds at 1.25× · Orange means stopped, green means moving · [Final frame](assets/traffic/results.webp) · Map © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)*

<details>
<summary><strong>How I tested the network and the junction</strong></summary>

**City grid.** I replayed the same ten schedules at four levels of passenger-car connectivity. Each schedule contained 1,100 trips. A vehicle blocked a road for eight minutes while the central service, one district controller and one roadside sensor were offline. A neighbouring district could still issue detours.

Connecting every passenger car reduced average waiting in all ten comparisons. The average trip took **529.5 seconds**, down from **548.6**. Cars still stopped, and the network saw slightly more hard braking per 100 vehicle-km. In a separate clear-road test, waiting stayed close to 28 seconds at every connectivity level.

**Jakarta.** I modelled 9,842 road sections between Monas and Senayan. Both roundabout tests started at 08:00 with 4,275 vehicles, weekday demand, random seed 563 and no incidents.

| Measure | Original | Parallel entry |
| --- | ---: | ---: |
| Entries at Bundaran HI in 5 min | 50 | 111 |
| Completed trips across the network in 5 min | 3,697 | 3,678 |
| Entries at Bundaran HI in 15 min | 153 | 323 |
| Completed trips across the network in 15 min | 12,706 | 12,855 |

The shorter queue was a local result. The network completed **19 fewer trips** after five minutes and **149 more** after fifteen. One pair of runs cannot establish a citywide improvement.

</details>

[↑ All projects](#projects)

## E-Scooter Charging App

`React` `Leaflet` `Zustand` `Tailwind CSS`

I built a mobile web app in Bahasa Indonesia that lets riders check whether a charger fits their scooter, see how many slots are free and compare prices per kWh.

A Gesits rider in Jakarta picks the Jalan Lontar stop and opens Scan & Charge. The third screen replays **five minutes of charging in 12 seconds**.

<p align="center">
  <a href="assets/e-scooter-charging-app/station.webp"><img width="32%" src="assets/e-scooter-charging-app/station.webp" alt="The Jalan Lontar station shows three of four slots available and lists Gesits as compatible."></a>
  <a href="assets/e-scooter-charging-app/scan.webp"><img width="32%" src="assets/e-scooter-charging-app/scan.webp" alt="Scan and Charge offers a camera scan or a demo without a QR code."></a>
  <a href="assets/e-scooter-charging-app/session.gif"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/e-scooter-charging-app/receipt.webp"><img width="32%" src="assets/e-scooter-charging-app/session.gif" alt="Charging progress, energy and running cost, ending with a 2.5 kWh receipt for Rp 4.500."></picture></a>
</p>

*The [receipt](assets/e-scooter-charging-app/receipt.webp) shows 2.5 kWh × Rp 1.800/kWh = **Rp 4.500**. Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).*

The demo uses real store locations. I simulated the chargers, availability and prices. No payment or charging hardware is involved.

<details>
<summary><strong>Explore the scooter profile and charging plans</strong></summary>

Riders can switch tabs without losing their scooter or selected stop. I tied each charging session to its starting station so the receipt always names the right stop. The plans screen lets riders compare options without activating a subscription.

<p align="center">
  <a href="assets/e-scooter-charging-app/account.webp"><img width="38%" src="assets/e-scooter-charging-app/account.webp" alt="Sample Gesits rider profile with a demo wallet and recent charges."></a>
  <a href="assets/e-scooter-charging-app/plans.webp"><img width="38%" src="assets/e-scooter-charging-app/plans.webp" alt="Harian, Bulanan and Rider Pro plans with example prices and energy limits."></a>
</p>

</details>

[↑ All projects](#projects)

## Audiobook Generator

`WebAssembly` `Web Workers` `IndexedDB` `Text-to-speech`

I built a browser app that turns PDFs, Word documents and notes into narrated chapters on the reader’s device. Readers can correct the text, choose a voice and start listening while the app narrates the rest of the chapter.

**[Listen to Alice’s Adventures in Wonderland](assets/audiobook/alice.mp3?raw=true)** · 39 seconds · MP3 · Hadley, a synthetic voice

<p align="center">
  <a href="assets/audiobook/read-along.gif"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/audiobook/chapter.webp"><img width="56%" src="assets/audiobook/read-along.gif" alt="An underline follows the narration word by word in Down the Rabbit-Hole."></picture></a>
  <a href="assets/audiobook/mobile.webp"><img width="40%" src="assets/audiobook/mobile.webp" alt="The mobile reader with playback speed, 15-second skips, a sleep timer and a bookmark button."></a>
</p>

*The underline follows the narration. Readers can jump to any line or save a single MP3 with chapter marks.*

<details>
<summary><strong>How the reader follows speech and resumes long books</strong></summary>

The voice model returns sound without word timestamps. I matched pauses in the audio to breaks in the text, then estimated each word’s duration between those pauses. The underline and line selection use those estimates.

The browser saves each finished section, its audio and the reader’s position locally. If conversion stops, it resumes from the last finished section. Readers can export individual chapters or a ZIP with a playlist.

</details>

[↑ All projects](#projects)

---

**Vincent Tanumihardja** · [@vincetzr](https://github.com/vincetzr) · [Credits and reuse](CREDITS.md)
