## 1. Introduction

A bluegill sunfish can produce forward thrust on both halves of a fin stroke, even when the fin reverses direction [1]. Watching only the base of the fin makes this surprising. Watching the whole fin offers a clue: its rays bend, its surface changes shape, and it meets the water at a different angle as the stroke unfolds. The movement at the base tells only part of the story.

Animal movement gives engineers a reason to pay attention to what a robot's body does on its own. Water bends a fin. Landing on a branch helps close a bird-inspired foot. The ground pushes back on a running leg. In each case, the physical response changes what a motor needs to do and what a controller needs to measure.

This article examines swimming, perching, and running through three elements of robot design: **structure, actuation, and control**. The examples show how a choice about one element, such as the stiffness of a fin or the route of a tendon, changes the work left to the other two.

## 2. Three Elements of Robot Movement

### 2.1 Structure: How does the body respond to a force?

Structure includes a robot's shape, materials, joints, and distribution of mass. One useful property is *compliance*: how readily a part bends or yields under a load. A flexible fin, for example, changes the surface it presents to the water as the current pushes against it. Knowing the position of its base is not enough to know the position of its tip [1], [2].

### 2.2 Actuation: How does force reach the environment?

Actuation supplies the force needed for movement. Where that force goes depends on the mechanism connecting the actuator to the environment. A cable crossing several toe joints can curl several segments with one pull. If one segment touches a branch first, other joints can continue closing around it. The cable routing helps determine how one input produces several different joint movements [3].

### 2.3 Control: What still needs to be measured?

Control uses information to decide what to do next. A robotic foot can wrap around a branch through its mechanics, but a closed grasp does not tell the robot whether its body is tipping. That requires feedback. The idea that a body and its surroundings can perform some of the work otherwise left to a controller is called *morphological computation* [4].

Figure 1 connects the three elements. Consider what happens if an engineer replaces a flexible fin with a stiffer one. The motor can still make the same stroke, but the fin will bend differently. If the goal is to maintain the original swimming force, the controller may need to change the stroke as well.

![Diagram connecting structure, actuation, and control in robot movement.](https://github.com/user-attachments/assets/88d77280-65db-4697-a118-ebafa6e0437e)

*Fig. 1. Structure, actuation, and control in biomimetic robotics. The two-way arrows show that a design choice in one area can change what the other two must do. For the relationship between body mechanics and control, see [4]. Illustration generated with Google Gemini.*

## 3. Fish: Why the Same Stroke Can Produce a Different Force

A fish fin is a membrane supported by slender rays. When a ray moves at its base, its tip does not simply follow the same path. Water pushes against the membrane, and the ray bends under that load. Figure 2 compares a stiffer fin with a more flexible one. The bases are fixed and the blue arrows point in the same direction, but the flexible fin bends farther. That difference matters because the orientation of the fin affects the direction of the force it exchanges with the water [2], [5].

![Two fins on fixed bases under hydrodynamic loading. The stiffer fin on the left shows small deflection, while the flexible fin on the right shows larger deflection.](https://github.com/user-attachments/assets/2ad31f58-e564-4c1a-a855-d707af72e390)


*Fig. 2. Effect of fin stiffness under comparable hydrodynamic loading. The blue arrows indicate the direction of loading. The stiffer fin on the left bends less than the flexible fin on the right. The drawing illustrates the difference in bending; experimental measurements of fin motion and force are reported in [2], [5]. Illustration generated with Google Gemini.*

In one experiment, researchers tested **seven fin-stiffness configurations**. They moved the fins at **0.5–2.0 Hz**, varied water speed from **0 to 0.27 m/s**, recorded fin motion in three dimensions, and measured thrust and lift. Stiffer rays generally produced a larger combined force under the tested conditions, but the forward component, *thrust*, and the vertical component, *lift*, did not increase in the same proportion [2], [5].

For a robot trying to swim straight, that distinction matters more than a single number for total force. Extra thrust may help drive the robot forward, while extra lift may move it off course. Comparing the two components at the same stroke and flow speed helps an engineer decide whether to change the fin itself or the command that drives it.

## 4. Birds: How Landing Helps Close a Grasp

A branch rarely meets every toe at the same time. Its diameter and surface shape determine which part of a foot touches first. A useful feature of bird-inspired grasping is that several toe joints can share a pull while settling at different angles. A mechanism with fewer independent drives than movable joints is called *underactuated*. The object being grasped helps determine the final joint positions [3].

Figure 3 compares two ways of carrying a pulling force to a contact surface. On the left, a tendon runs along the bird's foot toward the toes. On the right, a cable passes around a drum and into the robotic gripper. Following the orange paths makes the connection easier to see: the pull begins away from the branch or bar, but its effect appears where the toes close around it.

![A biological bird foot gripping a branch beside a cable-driven robotic gripper holding a bar. Orange lines show the tendon and cable paths.](https://github.com/user-attachments/assets/857e55ab-71fd-4afe-8a7f-243f66dcedc1)

*Fig. 3. Tendon-driven and cable-driven grasping. On the bird foot, (a) identifies contact with the branch, (b) a tendon at a joint, and (c) the tendon leading toward the rear toe. On the gripper, (d) identifies the spring mechanism, (e) the locking brake, (f) the cable drum and tensioning unit, and (g) a cable-driven toe with contact pads. The gripper is a general schematic, not an exact drawing of the SNAG robot studied in [3]. Illustration generated with Google Gemini.*

The bird-inspired perching robot SNAG illustrates how this principle can be used during landing. A tendon-like line is routed around the ankle. When the leg bends at touchdown, that motion tensions the line and draws the toes around the perch. Some of the energy the robot must absorb on landing therefore helps it grip. The researchers reported that the grasp wrapped around irregular objects in **less than 50 ms** [3].

Closing the toes and balancing the body are separate tasks. After SNAG grips the branch, the ankle locks and an accelerometer on the foot triggers a balancing routine [3]. The mechanism can respond to the first contact without calculating a separate angle for every toe. Feedback then helps with a different question: now that the feet are holding, is the body stable?

## 5. Quadrupeds: Why a Running Leg Must Also Yield

A running leg has two jobs within one stride. During *swing*, the foot moves toward its next foothold. During *stance*, it supports the body and pushes against the ground. Placing a heavy motor closer to the body makes the leg easier to swing because less mass sits far from the joint. At touchdown, the direction of the interaction changes: the ground now pushes on the foot, and the transmission affects how readily the leg can yield [6].

The MIT Cheetah used a motor that produced high torque for its mass, paired with a **5.8:1 gear reduction** [6]. A larger reduction could multiply the torque of a smaller motor, but it would also make the motor harder to turn by pushing on the foot. In an ideal gearbox, the motor rotor's inertia as felt at the joint grows with the **square** of the reduction ratio. The Cheetah's relatively low ratio helped the leg yield at impact. The controller could regulate motor current to adjust joint torque and, through the leg geometry, the force at the foot [6].

![Quadruped diagram showing the center of mass, leg swing, and upward ground reaction forces at the supporting feet.](https://github.com/user-attachments/assets/7b2d6d0a-adbc-4357-92e5-0accb5d6cef1)

*Fig. 4. Forces during quadruped movement. CoM marks the center of mass. The downward arrow represents the robot's weight, and the upward arrows at the supporting feet show the vertical components of the ground reaction forces. The curved arrows indicate leg swing. For the MIT Cheetah force-control experiments, see [6]. Illustration generated with Google Gemini.*

In bounding tests, the researchers reported foot contacts as short as **85 ms** and peak forces above **450 N** [6]. Figure 4 shows why tracking foot position alone would miss part of the behavior. The curved arrows describe where a leg is moving; the arrows at the feet describe how the ground supports the body. A foot can arrive at its planned position and still push too hard or too little during its brief time on the ground.

## 6. What Transfers Beyond an Animal-Shaped Robot?

The three examples suggest a practical design question: **which response should happen directly through the body, and which should depend on a measurement?** A fin bends continuously as water loads it. A perching foot begins to grip as the landing leg bends. A running leg yields at impact while its motors regulate the push that follows. Changing a physical part changes the task left to the controller [2]–[6].

Each choice also has a cost. A flexible fin changes shape with water speed, so a stroke tested in still water may produce a different force in a current [2], [5]. Coupled toes can conform to a branch, but their angles cannot all be selected independently [3]. A low gear ratio makes the leg easier to move from the outside, but the motor must supply more of the joint torque itself [6]. Soft robots illustrate the same trade-off: a body that adapts readily to contact can also be harder to model and position precisely [4], [7].

These trade-offs suggest different ways to test a design. For a swimming surface, compare forward thrust at the same stroke and water speed. For a gripper, compare how well it holds objects of different diameters with the same closing command. For a running leg, measure the force during stance as well as the final foot position. A gripper does not need to look like a bird for the first contact with an object to help shape its grasp. What transfers is the relationship between the mechanism and the task.

## 7. Conclusion

Fish fins, bird feet, and running legs each reveal something a motor specification alone cannot predict: the direction of a swimming force, the shape of a grasp, or the response to an impact. Their value to robotics lies in these relationships. Once engineers understand what response the body can supply, they can choose an actuator to support it and reserve feedback for the adjustments that still require information.

## 8. References

[1] G. V. Lauder, E. J. Anderson, J. Tangorra, and P. G. A. Madden, “Fish biorobotics: Kinematics and hydrodynamics of self-propulsion,” *Journal of Experimental Biology*, vol. 210, no. 16, pp. 2767–2780, 2007. [DOI](https://doi.org/10.1242/jeb.000265)

[2] J. Tangorra, C. Phelan, C. Esposito, and G. Lauder, “Use of biorobotic models of highly deformable fins for studying the mechanics and control of fin forces in fishes,” *Integrative and Comparative Biology*, vol. 51, no. 1, pp. 176–189, 2011. [Publisher](https://academic.oup.com/icb/article/51/1/176/639462)

[3] W. R. T. Roderick, M. R. Cutkosky, and D. Lentink, “Bird-inspired dynamic grasping and perching in arboreal environments,” *Science Robotics*, vol. 6, no. 61, Art. no. eabj7562, 2021. [DOI](https://doi.org/10.1126/scirobotics.abj7562)

[4] H. Hauser, T. Nanayakkara, and F. Forni, “Leveraging morphological computation for controlling soft robots: Learning from nature to control soft robots,” *IEEE Control Systems Magazine*, vol. 43, no. 3, pp. 114–129, 2023. [DOI](https://doi.org/10.1109/MCS.2023.3253422)

[5] J. L. Tangorra, G. V. Lauder, I. W. Hunter, R. Mittal, P. G. A. Madden, and M. Bozkurttas, “The effect of fin ray flexural rigidity on the propulsive forces generated by a biorobotic fish pectoral fin,” *Journal of Experimental Biology*, vol. 213, no. 23, pp. 4043–4054, 2010. [DOI](https://doi.org/10.1242/jeb.048017)

[6] P. M. Wensing, A. Wang, S. Seok, D. Otten, J. H. Lang, and S. Kim, “Proprioceptive actuator design in the MIT Cheetah: Impact mitigation and high-bandwidth physical interaction for dynamic legged robots,” *IEEE Transactions on Robotics*, vol. 33, no. 3, pp. 509–522, 2017. [DOI](https://doi.org/10.1109/TRO.2016.2640183)

[7] C. Laschi and M. Cianchetti, “Soft robotics: New perspectives for robot bodyware and control,” *Frontiers in Bioengineering and Biotechnology*, vol. 2, Art. no. 3, 2014. [DOI](https://doi.org/10.3389/fbioe.2014.00003)
