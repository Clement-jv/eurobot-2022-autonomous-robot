# Eurobot 2022: Autonomous Robot (Mechanical Design, Embedded Code and Motion)

Team project at the **French Robotics Cup (Eurobot 2022)**, as part of the first-year student team of
**Centrale Marseille**. In this competition, fully autonomous robots complete scoring tasks against an
opponent within a time-limited match.

📄 [Official Eurobot 2022 rules (EN)](https://www.coupederobotique.fr/wp-content/uploads/Eurobot2022_Rules-EN.pdf)

| | |
|---|---|
| ![Robot on the playing field](images/robot-on-playing-field.jpg) | ![Robot, front view](images/robot-front-view.jpg) |
| *The robot on the competition table, with the Lidar cover, the tower, the emergency stop and the starter plug.* | *Same robot from another angle: encoded drive wheel, rear caster and the club and Fablab Centrale Marseille badge.* |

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
| **Lidar cover and tower** | Took an active part, with teammates, in designing the 3D-printed Lidar cover (SolidWorks) and in the tube added on top of it to reach the required height |
| **Relic, gripper and receptacle** | Shaped the concept with the team: shape, drawings and ideas. I also reviewed the 3D prints. The CAD modeling was shared within the team and was not my main task |
| **Receptacle circuit** | Imagined the circuit, including the switch that opens it. The wiring was built by teammates |
| **Embedded software** | Wrote part of the Arduino code (C++) and the wheel-encoder code, so the robot could fetch the relic, drop it in the receptacle and avoid the opponent |
| **Motion** | Contributed to the movement calculation using the wheels and encoders, and measured how much the wheels slipped |
| **Integration** | The wiring inside the robot was connected by teammates. I followed the connections closely, since the code depends on them |

Each task was shared by several of us. I focused on the Lidar cover, the concept work and the code,
while teammates also worked on those tasks and took charge of the areas I barely touched, such as the
wiring and the sensor integration.

## Robot overview

![Inside the robot](images/robot-internals.jpg)
*Inside the robot: Arduino board, wiring, a wheel with its encoder, the rear caster and the Lidar under its 3D-printed cover.*

![Top of the robot](images/robot-top-view.jpg)
*Top of the robot at an earlier stage, before the emergency stop button was fitted: Lidar cover and the yellow removable plug that starts the robot when pulled out, as the rules require a pull-to-start device.*

The final robot carries the red emergency stop button on top, as the rules require (visible in the
first photos). It is also fitted with a rear caster wheel for stability.

## Lidar cover and tower

The Lidar position inherited from the earlier work of second-year students did not account for the
height requirements of the rules. When the team discovered this, we designed a **3D-printed cover**
that holds the Lidar and leaves **windows** in its walls, so the sensor can still detect the
opposing robot and the game elements.

![Lidar cover in SolidWorks](images/lidar-cover-cad.jpg)
*SolidWorks model of the Lidar cover. The windows keep the Lidar's field of view open.*

![Early prototype of the Lidar cover](images/lidar-cover-prototype-slicer.jpg)
*Early prototype of the cover in the slicer, before the fixing tabs were added.*

A **tower** was added on top of the cover to reach the minimum height: it is the robot's **beacon
support**. The rules require a flat top surface 430 mm above the playing area, so that the opposing
team can fix its beacon there, and the top of our tower is covered with Velcro for that purpose.

| | |
|---|---|
| ![Tower on SolidWorks](images/height-tube-cad.jpg) | ![Cover with tower](images/lidar-cover-and-tube.jpg) |
| *First idea: a large tube modeled in SolidWorks.* | *Final assembly: the cover carries a PVC tube.* |

**Decision:** printing a tube of that size was too expensive. We dropped the printed version and used
a standard PVC pipe instead, which was cheaper and just as stiff.

## Relic, gripper and receptacle

### Relic and gripper
![Relic in the slicer](images/relic-slicer.jpg)
*The relic in the slicer: a cube sized to fit the receptacle almost exactly, with a flat tab that the robot's pliers grab to pick it up.*

![Gripper in the slicer](images/gripper-slicer.jpg)
*The gripper arms in the slicer, before printing.*

### Receptacle
The receptacle receives the relic. When the relic is placed, it touches two metal contacts and closes
a circuit that lights several LEDs. A switch opens the circuit, since the rules require every circuit
to have an emergency switch.

![Receptacle in SolidWorks](images/receptacle-cad.jpg)
*SolidWorks model. The back plate at the top balances the receptacle, and the groove lets it slide
onto the table so it cannot move and has a single possible position.*

| | |
|---|---|
| ![Receptacle, top view](images/receptacle-top-view.jpg) | ![Receptacle, side view](images/receptacle-side-view.jpg) |
| *Top view: two contacts, battery holder, wires, LEDs and the ON/OFF switch.* | *Side view: the two contacts that the relic closes.* |

![Receptacle underside](images/receptacle-underside.jpg)
*Underside: the groove for mounting on the table and the wing for stability.*

## Motion and navigation

- **Odometry:** wheel encoders estimate the robot's position from wheel rotation.
- **Challenge, wheel slip:** the team had not anticipated that the robot would **slip sideways** on
  the playing surface. Encoder readings then no longer matched the real motion, and the calculated
  position drifted from the true one. I measured how much the wheels slipped and contributed to the
  movement calculation to account for it.
- **Obstacle avoidance:** Lidar data lets the robot detect and avoid the opponent, as the rules require.
- **Software:** Arduino board programmed in **C++**.

**Outcome:** the robot could move between the relic, the receptacle and the pedestal, complete its task
cycle, and avoid the opposing robot.

## Solutions explored

**Localization with ArUco markers.** We studied locating the robot by reading the black-and-white
ArUco markers placed on the playing area (one is visible on the table in the photos), to correct the
drift caused by slip. We eventually gave up on this approach.

## What I learned

- A design constraint found late can force a redesign. Reading the rules early would have avoided
  rework on the Lidar cover.
- A theoretical model is not enough. Wheel slip showed that encoder-based odometry has to be
  validated against measurements on the real surface.
- Cost matters in engineering choices. We replaced a printed tube with a PVC pipe.
- Studying a solution and choosing to drop it is also an engineering decision.

## Tools and skills

SolidWorks · 3D printing (slicing and print review) · Arduino · C++ · wheel encoders and odometry ·
Lidar · electrical circuit design

## Team

Centrale Marseille first-year students, Eurobot 2022.
````

Use the copy button on the code block, not a manual selection, so the line breaks and the image syntax come through intact.
