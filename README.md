<h1><picture><source media="(max-width: 540px)" srcset="assets/cover-mobile.webp"><img src="assets/cover.webp" width="100%" alt="Vincent Tanumihardja · Robotics, computer vision and applied AI. The cover follows a TurtleBot3 route recorded in Gazebo."></picture></h1>

<p align="center">
  <a href="#refsolver-in-gazebo"><strong>RefSolver in Gazebo</strong></a> &nbsp; · &nbsp;
  <a href="#e-scooter-charging-app"><strong>E-Scooter Charging App</strong></a>
</p>

## RefSolver in Gazebo

`ROS 2` `Gazebo` `Python` `TurtleBot3`

I built the ROS 2 bridge and controller that let [RefSolver](CREDITS.md#refsolver) drive a simulated TurtleBot3. To separate planning from execution, I logged the planner’s decision, the motion model’s target and the position the robot actually reached.

**Watch step 39.** The planner chose north. The model simulated a slip to the east, and the robot stopped **3.3 mm** from the centre of that eastern cell.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/refsolver/step-39.png">
  <img src="assets/refsolver/step-39.gif" width="100%" alt="A map and chase camera show the simulated TurtleBot3 moving east after a north command at step 39, then returning west.">
</picture>

*Navigation1, seed 233 · 5× motion speed with shorter planning pauses · [Watch the full 73-step run](assets/refsolver/seed-233.gif)*

Across **16,121 simulated moves**, the robot stopped an average of **4.2 mm** from the target cell centre. It reached the expected cell on every logged step, yet reached a goal in only **78 of 256 trials**. The planner still had to find a safe route with limited information about the robot’s location.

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

## E-Scooter Charging App

`React` `Leaflet` `Zustand` `Tailwind CSS`

I built a mobile web app in Bahasa Indonesia for e-scooter riders. Before leaving for a stop, a rider can check scooter compatibility, available slots and the price per kWh. During a charge, the meter shows the running cost in rupiah.

**Follow a rider in Jakarta.** A Gesits rider picks the Jalan Lontar stop, opens Scan & Charge and starts a simulated five-minute session. The last screen replays it in 12 seconds.

<p align="center">
  <a href="assets/e-scooter-charging-app/station.webp"><img width="32%" src="assets/e-scooter-charging-app/station.webp" alt="The Jalan Lontar station shows three of four slots available and lists Gesits as compatible."></a>
  <a href="assets/e-scooter-charging-app/scan.webp"><img width="32%" src="assets/e-scooter-charging-app/scan.webp" alt="Scan and Charge offers a camera scan or a demo without a QR code."></a>
  <a href="assets/e-scooter-charging-app/session.gif"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/e-scooter-charging-app/receipt.webp"><img width="32%" src="assets/e-scooter-charging-app/session.gif" alt="Charging progress, energy and running cost, ending with a 2.5 kWh receipt for Rp 4.500."></picture></a>
</p>

*The [receipt](assets/e-scooter-charging-app/receipt.webp) shows 2.5 kWh × Rp 1.800/kWh = **Rp 4.500**. Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).*

I used store locations from OpenStreetMap and simulated the chargers, availability, compatibility and prices. The demo runs without charging hardware or payment processing.

<details>
<summary><strong>Explore the scooter profile and charging plans</strong></summary>

Riders can switch tabs without losing their scooter or selected stop. I tied each charging session to its starting station so the receipt always names the right stop. The plans screen lets riders compare options without activating a subscription.

<p align="center">
  <a href="assets/e-scooter-charging-app/account.webp"><img width="38%" src="assets/e-scooter-charging-app/account.webp" alt="Sample Gesits rider profile with a demo wallet and recent charges."></a>
  <a href="assets/e-scooter-charging-app/plans.webp"><img width="38%" src="assets/e-scooter-charging-app/plans.webp" alt="Harian, Bulanan and Rider Pro plans with example prices and energy limits."></a>
</p>

</details>

---

**Vincent Tanumihardja** · [@vincetzr](https://github.com/vincetzr) · [Credits and reuse](CREDITS.md)
