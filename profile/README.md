# RAMMP

**The Robotic Assistive Mobility and Manipulation Platform:** an open-source robotic power wheelchair with an arm, for people with mobility impairments. It climbs curbs and crosses rough ground, and its arm helps with eating, drinking and reaching things. Everything that builds it is here: the robot's software, its simulator, its firmware and its hardware designs.

<table>
  <tr>
    <td width="50%"><img src="https://rammp-org.github.io/gen-1-2-base.jpg" alt="The RAMMP Gen 1.2 chair: the wheelchair base with the Kinova Gen3 arm mounted on its left side"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/rammp-org/ramms-sim/main/doc/images/readme/hero.webp" alt="RAMMP Gen1 in the RAMMS simulator, with its rider and Kinova arm, climbing a 15 cm curb on a generated downtown street"></td>
  </tr>
  <tr>
    <td align="center"><sub>The chair in the lab</sub></td>
    <td align="center"><sub>The chair in the <a href="https://github.com/rammp-org/ramms-sim">RAMMS simulator</a></sub></td>
  </tr>
</table>

RAMMP is led by the [Human Engineering Research Laboratories (HERL)](https://www.herl.pitt.edu/) at the University of Pittsburgh and funded in part by ARPA-H. The program is at [rammp.tech](https://rammp.tech/).

## 📖 Start with the docs

**[rammp-org.github.io](https://rammp-org.github.io/)** has the developer documentation.

| I want to... | Go to |
| --- | --- |
| See the robot: the chair, the arm, the compute and the sensors | [RAMMP Gen 1.5](https://rammp-org.github.io/platform) |
| Set up a Jetson or a development machine | [Developer setup](https://rammp-org.github.io/setup) |
| Understand how the software fits together | [System architecture](https://rammp-org.github.io/architecture) · [Development flow](https://rammp-org.github.io/development) |
| Build and ship a module to the robot | [Publishing a module](https://rammp-org.github.io/publishing) · [Modules registry](https://rammp-org.github.io/modules) |
| Run robot software without the robot | [RAMMS simulator](https://rammp-org.github.io/ramms) · [RAMMS tools](https://rammp-org.github.io/ramms-tools) |
| Contribute | [Recommended git workflow](https://rammp-org.github.io/git-workflow) |
| Read about the program: mission, standards, licensing, FAQ | [About RAMMP](https://rammp-org.github.io/about) |

## 🧭 The repositories

**On the robot**: ROS 2 modules, run as containers.
[rammp-deployments](https://github.com/rammp-org/rammp-deployments) (what runs on each robot) ·
[sheppy](https://github.com/rammp-org/sheppy) (build, deploy, run) ·
[rammp-interfaces-ros2](https://github.com/rammp-org/rammp-interfaces-ros2) ·
[rammp-rtps](https://github.com/rammp-org/rammp-rtps) ·
[kinova-gen3-ros2](https://github.com/rammp-org/kinova-gen3-ros2) ·
[rammp-teleop](https://github.com/rammp-org/rammp-teleop) ·
[rammp-perception](https://github.com/rammp-org/rammp-perception) ·
[rammp-mapping](https://github.com/rammp-org/rammp-mapping) ·
[rammp-feeding](https://github.com/rammp-org/rammp-feeding) ·
[rammp-drinking](https://github.com/rammp-org/rammp-drinking) ·
[rammp-ui](https://github.com/rammp-org/rammp-ui) (the touchscreen)

**In simulation**: Unreal Engine 5 and MuJoCo, on the robot's own topics.
[ramms-sim](https://github.com/rammp-org/ramms-sim) ·
[ramms-tools](https://github.com/rammp-org/ramms-tools) ·
[UnrealRoboticsLab](https://github.com/rammp-org/UnrealRoboticsLab) ·
[demo-twin](https://github.com/rammp-org/demo-twin)

**In the hardware**: firmware, electronics and mechanical designs.
[rammp-hardware](https://github.com/rammp-org/rammp-hardware) ·
[RAMMP-Electronics](https://github.com/rammp-org/RAMMP-Electronics) ·
[space-ecosystem](https://github.com/rammp-org/space-ecosystem) ·
[pace-racer-fw](https://github.com/rammp-org/pace-racer-fw) ·
[pace-racer-hardware](https://github.com/rammp-org/pace-racer-hardware) ·
[RAMMP-mib-fw](https://github.com/rammp-org/RAMMP-mib-fw)

[Software versions & core repos](https://rammp-org.github.io/software) lists what runs on the robot today.

## 🔭 Where we're headed

**ATOS**, the Assistive Technology Operating System: one middleware for assistive technology, from microcontrollers to phones and wearables, real-time and secure, bridged to ROS 2. [More on the direction](https://rammp-org.github.io/about#where-the-software-is-headed).

## 🏛️ Partners

RAMMP is built by a consortium of universities and companies, led by the University of Pittsburgh's Human Engineering Research Laboratories. [Who does what](https://rammp-org.github.io/partners).

<table>
  <tr>
    <td align="center" width="25%"><a href="https://www.pitt.edu"><picture><source media="(prefers-color-scheme: dark)" srcset="https://rammp-org.github.io/logos/partners/white/pitt.png"><img src="https://rammp-org.github.io/logos/partners/pitt.png" width="160" alt="University of Pittsburgh"></picture></a></td>
    <td align="center" width="25%"><a href="https://www.herl.pitt.edu"><picture><source media="(prefers-color-scheme: dark)" srcset="https://rammp-org.github.io/logos/partners/white/herl.png"><img src="https://rammp-org.github.io/logos/partners/herl.png" width="160" alt="Human Engineering Research Laboratories (HERL)"></picture></a></td>
    <td align="center" width="25%"><a href="https://atdev.tech"><picture><source media="(prefers-color-scheme: dark)" srcset="https://rammp-org.github.io/logos/partners/white/atdev.png"><img src="https://rammp-org.github.io/logos/partners/atdev.png" width="160" alt="ATDev"></picture></a></td>
    <td align="center" width="25%"><a href="https://www.ri.cmu.edu/robotics-groups/robotic-caregiving-and-human-interaction-lab/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://rammp-org.github.io/logos/partners/white/cmu.png"><img src="https://rammp-org.github.io/logos/partners/cmu.png" width="160" alt="Carnegie Mellon University"></picture></a></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="https://emprise.cs.cornell.edu/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://rammp-org.github.io/logos/partners/white/cornell.png"><img src="https://rammp-org.github.io/logos/partners/cornell.png" width="160" alt="Cornell University"></picture></a></td>
    <td align="center" width="25%"><a href="https://robot.neu.edu/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://rammp-org.github.io/logos/partners/white/northeastern.png"><img src="https://rammp-org.github.io/logos/partners/northeastern.png" width="160" alt="Northeastern University"></picture></a></td>
    <td align="center" width="25%"><a href="https://engineering.purdue.edu/DuerstockIAS"><picture><source media="(prefers-color-scheme: dark)" srcset="https://rammp-org.github.io/logos/partners/white/purdue.png"><img src="https://rammp-org.github.io/logos/partners/purdue.png" width="160" alt="Purdue University"></picture></a></td>
    <td align="center" width="25%"><a href="https://www.kinovarobotics.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://rammp-org.github.io/logos/partners/white/kinova.png"><img src="https://rammp-org.github.io/logos/partners/kinova.png" width="160" alt="Kinova"></picture></a></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="https://luci.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://rammp-org.github.io/logos/partners/white/luci.png"><img src="https://rammp-org.github.io/logos/partners/luci.png" width="160" alt="LUCI"></picture></a></td>
    <td align="center" width="25%"><a href="https://about.meta.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://rammp-org.github.io/logos/partners/white/meta.png"><img src="https://rammp-org.github.io/logos/partners/meta.png" width="160" alt="Meta"></picture></a></td>
    <td align="center" width="25%"><a href="https://www.nvidia.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://rammp-org.github.io/logos/partners/white/nvidia.png"><img src="https://rammp-org.github.io/logos/partners/nvidia.png" width="160" alt="NVIDIA"></picture></a></td>
    <td align="center" width="25%"><a href="https://aws.amazon.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://rammp-org.github.io/logos/partners/white/aws.png"><img src="https://rammp-org.github.io/logos/partners/aws.png" width="160" alt="Amazon Web Services"></picture></a></td>
  </tr>
</table>

## 🤝 Get involved

Everyone is welcome, from a partner organization or not. Read the [git workflow](https://rammp-org.github.io/git-workflow), find an issue in the repository you care about, and ask questions in [Discussions](https://github.com/orgs/rammp-org/discussions). Report a security issue privately through the repository's security advisories.

---

<sub>Software is MIT licensed unless a repository says otherwise; documentation is CC-BY-4.0. RAMMP is funded in part by the Advanced Research Projects Agency for Health (ARPA-H). Any opinions, findings, conclusions or recommendations expressed in this material are those of the authors and do not necessarily reflect the views of ARPA-H.</sub>
