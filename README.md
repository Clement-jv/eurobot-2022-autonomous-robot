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
| <img src="images/height-tube-cad.jpg" alt="Tower in SolidWorks" width="300"><br><sub>First idea: a large tube modeled in SolidWorks.</sub> | <img src="images/lidar-cover-and-tube.jpg" alt="Cover with tower" width="180"><br><sub>Final assembly: the cover carries a PVC tube.</sub> |

**Decision:** printing a tube of that size was too expensive. We dropped the printed version and used
a standard PVC pipe instead, which was cheaper and just as stiff.

## Relic, gripper and receptacle

### Relic and gripper

| | |
|:---:|:---:|
| <img src="images/relic-slicer.jpg" alt="Relic in the slicer" width="320"><br><sub>The relic in the slicer: a cube sized to fit the receptacle almost exactly, with a flat tab that the robot's pliers grab to pick it up.</sub> | <img src="images/gripper-slicer.jpg" alt="Gripper in the slicer" width="260"><br><sub>The gripper arms in the slicer, before printing.</sub> |

### Receptacle (prototype)
The receptacle shown in the photos is a **prototype**, built to test the relic and the electrical
connection. When the relic is placed, it touches two metal contacts and closes a circuit that lights
several LEDs. A switch opens the circuit, since the rules require every circuit
to have an emergency switch.

| | |
|:---:|:---:|
| <img src="images/receptacle-cad.jpg" alt="Receptacle in SolidWorks" width="170"><br><sub>SolidWorks model of the receptacle. The back plate at the top balances the receptacle, and the groove lets it slide onto the table so it cannot move and has a single possible position.</sub> | <img src="images/receptacle-underside.jpg" alt="Receptacle underside" width="190"><br><sub>Prototype underside: the groove for mounting on the table and the wing for stability.</sub> |
| <img src="images/receptacle-top-view.jpg" alt="Receptacle, top view" width="260"><br><sub>Prototype, top view: two contacts, battery holder, wires, LEDs and the ON/OFF switch.</sub> | <img src="images/receptacle-side-view.jpg" alt="Receptacle, side view" width="240"><br><sub>Prototype, side view: the two contacts that the relic closes.</sub> |

## Motion and navigation

- **Odometry:** wheel encoders estimate the robot's position from wheel rotation.
- **Challenge, wheel slip:** on the playing surface, the robot **slipped sideways**, which we had not
  anticipated. Encoder readings no longer matched the real motion and the calculated position drifted
  from the true one. I measured how much the wheels slipped and contributed to the movement
  calculation to account for it.
- **Obstacle avoidance:** Lidar data lets the robot detect and avoid the opponent, as the rules require.
- **Software:** Arduino board programmed in **C++**.

**Outcome:** the robot could move between the relic, the receptacle and the pedestal, complete its task
cycle, and avoid the opposing robot.

## Solutions explored

**Localization with ArUco markers.** We studied locating the robot by reading the black-and-white
ArUco markers placed on the playing area (one is visible on the table in the photo at the top of this
page), to correct the drift caused by slip. We eventually gave up on this approach.

## What I learned

- **Requirements drive the design.** The rules (height, beacon support, emergency stop, avoidance) fixed the constraints of every part, so they had to be translated into design inputs before any solution was chosen.
- **Models guide, prototypes validate.** A theoretical model was enough for early design, but only prototypes and tests on the real surface exposed problems such as wheel slip.
- **Early ideas get revised.** Our first idea, a printed tower, was replaced by a PVC tube. Being ready to change a choice is part of the engineering.

## Tools and skills

SolidWorks · 3D printing (slicing and print review) · Arduino · C++ · wheel encoders and odometry ·
Lidar · electrical circuit design

## Team

Centrale Marseille first-year students, Eurobot 2022.
