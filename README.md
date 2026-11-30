# Eurobot 2022: Autonomous Robot (Mechanical Design, Embedded Code and Motion)

Team project at the **French Robotics Cup (Eurobot 2022)**, as part of the first-year student team of
**Centrale Marseille**. In this competition, fully autonomous robots complete scoring tasks against an
opponent within a time-limited match.

📄 [Official Eurobot 2022 rules (EN)](https://www.coupederobotique.fr/wp-content/uploads/Eurobot2022_Rules-EN.pdf)

| | |
|:---:|:---|
| <img src="images/robot-front-view.jpg" alt="Robot, front view" width="240"><br><sub>The robot on the competition table.</sub> | **At a glance**<br><br>• Autonomous robot built by first-year students<br>• Task: collect the relic, place it in a receptacle, avoid the opponent<br>• My focus: Lidar cover, concept work and Arduino (C++) code<br>• Sensing: Lidar and wheel encoders<br>• Tower: beacon support at the height required by the rules |

## Challenge

In the 2022 edition (theme: archaeology), each team had to build a robot able to:

- collect the team's **relic** (called the *statuette* in the rules) from its pedestal,
- place it in a **receptacle** (the *display cabinet* in the rules) that lights up when the relic is placed,
- swap it with the official **replica** (a wooden cube) on the pedestal,
- **avoid the opposing robot** throughout, since an avoidance system is mandatory.

Teams design and build their own relic and receptacle.

## My contributions

| Area | What I did |
|---|---|
| **Lidar cover and tower** | Co-designed the 3D-printed Lidar cover in SolidWorks, and the tower mounted on top of it to reach the required height |
| **Relic, gripper and receptacle** | Contributed to the concept of all three: shapes, technical drawings and design ideas. Reviewed the 3D prints |
| **Receptacle circuit** | Conceived the electrical circuit that lights the LEDs when the relic is placed, including the switch that opens it, as the rules require |
| **Embedded software** | Wrote part of the Arduino code (C++) and the wheel-encoder code, using the hardware connections (Arduino, wheel encoders, Lidar), so the robot could fetch the relic, drop it in the receptacle and avoid the opponent |
| **Motion** | Contributed to the movement calculation using the wheels and encoders, and measured how much the wheels slipped |

## Robot overview

| | |
|:---:|:---:|
| <img src="images/robot-internals.jpg" alt="Inside the robot" width="200"><br><sub>Inside the robot: Arduino board, wiring, a wheel with its encoder, the rear caster and the Lidar under its 3D-printed cover.</sub> | <img src="images/robot-top-view.jpg" alt="Top of the robot" width="300"><br><sub>Top of the robot at an earlier stage, before the emergency stop button was fitted: Lidar cover and the yellow removable plug that starts the robot when pulled out, as the rules require a pull-to-start device.</sub> |

The final robot carries the red emergency stop button on top, as the rules require (visible in the
photo at the top of this page). It is also fitted with a rear caster wheel for stability, and shows the
Centrale Marseille, Fablab Marseille and robotics club badge on its tower.

## Lidar cover and tower

The rules set a height requirement, so the robot needed a tower. We designed a **3D-printed cover**
that holds the Lidar and leaves **windows** in its walls, so the sensor can still detect the
opposing robot and the game elements.

| | |
|:---:|:---:|
| <img src="images/lidar-cover-cad.jpg" alt="Lidar cover in SolidWorks" width="340"><br><sub>SolidWorks model of the Lidar cover. The windows keep the Lidar's field of view open.</sub> | <img src="images/lidar-cover-prototype-slicer.jpg" alt="Early prototype of the Lidar cover" width="340"><br><sub>Early prototype of the cover in the slicer, before the fixing tabs were added.</sub> |

A **tower** was added on top of the cover to reach the minimum height: it is the robot's **beacon
support**. The rules require a flat top surface 430 mm above the playing area, so that the opposing
team can fix its beacon there, and the top of our tower is covered with Velcro for that purpose.

| | |
|:---:|:---:|
| <img src="images/height-tube-cad.jpg" alt="Tower in SolidWorks" width="300"><br><sub>First idea: a large tube modeled in SolidWorks.</sub> | <img src="images/lidar-cover-and-tube.jpg" alt="Cover with tower" width="180"><br><sub>Final assembly: the cover carries a PVC
