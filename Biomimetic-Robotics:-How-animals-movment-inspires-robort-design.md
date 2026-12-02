## 1. Introduction

A bluegill sunfish can produce forward thrust on both halves of a fin stroke, even when the fin reverses direction [1]. Watching only the base of the fin makes this surprising. Watching the whole fin gives a better clue: its rays bend, its surface changes shape, and it meets the water at a different angle as the stroke unfolds. The motion of the motor or muscle tells only part of the story.

Animal movement offers engineers a way to think about how a robot's body contributes to its behavior. A fin can bend in response to water, a foot can wrap around a branch on contact, and a running leg can yield when it hits the ground. In each case, the physical response changes what a motor must do and what a controller must measure.

This article examines fish-inspired swimming, bird-inspired perching, and quadruped running through three related elements: **structure, actuation, and control**. Together, these examples show why choosing a material, placing a motor, or routing a tendon can matter as much as choosing a control algorithm.

## 2. Three Elements of Robot Movement

### 2.1 Structure: How does the body respond to a load?

Structure includes a robot's shape, materials, joints, and distribution of mass. One useful property is *compliance*: how readily a part bends or yields when a force is applied. For example, a flexible fin changes shape as water pushes against it. Its tip can move even when the position of its base stays the same [1], [2].

### 2.2 Actuation: How does force reach the environment?

Actuation supplies the force needed for movement. What that force accomplishes depends on the mechanism between the actuator and the environment. A cable crossing several toe joints, for example, can curl several segments with one pull. If one segment touches a branch first, the others can continue closing around it. The route of the cable helps determine the shape of the grasp [3].

### 2.3 Control: What still needs to be measured?

Control uses information to decide what to do next. A foot can wrap around a branch through its mechanics, but closing the toes does not tell the robot whether its body is tipping. That requires feedback. The idea that the body and its surroundings can perform some of the work otherwise left to a controller is called *morphological computation* [4].

Figure 1 shows why the three elements belong in the same design discussion. If an engineer changes a fin's stiffness, the same motor command can produce a different shape. The controller may then need a different command to produce the original swimming force.

![Diagram linking structure, actuation, and control to robot movement and interaction.](https://github.com/user-attachments/assets/88d77280-65db-4697-a118-ebafa6e0437e)

*Fig. 1. Structure, actuation, and control in biomimetic robotics. The two-way arrows show that a choice in one area can change what the other two must do. For a discussion of the relationship between body mechanics and control, see [4].*

## 3. Fish: Why the Same Stroke Can Produce a Different Force

A fish fin is a membrane supported by slender rays. Moving the base of a ray does not fix the position of its tip. Water pushes against the membrane, and the ray bends under that load. As Figure 2 illustrates, a stiffer ray stays closer to its original shape, while a more flexible ray presents a different surface angle to the water. This matters because force has a direction: changing that angle can change how much of the force acts forward as *thrust* and how much acts vertically as *lift* [2], [5].

![Comparison of a stiffer fin and a more flexible fin bending under water loading.](https://github.com/user-attachments/assets/65958ba2-0fba-4296-97de-d872dc46f193)

*Fig. 2. Fin bending under hydrodynamic loading. With the base fixed, the stiffer fin on the left shows little deflection. The more flexible fin on the right bends farther. The drawing illustrates the mechanism; the measured effects on thrust and lift are reported in [2], [5].*

In one experiment, researchers tested **seven fin-stiffness configurations** at flapping frequencies of **0.5–2.0 Hz** and water speeds of **0–0.27 m/s**. They recorded fin motion in three dimensions and measured thrust and lift. Stiffer rays generally produced a larger combined force under the tested conditions, but the two force components did not increase in the same proportion [2], [5].

For a swimming robot, the useful question is therefore more specific than “Which fin produces the most force?” A robot trying to swim straight needs forward thrust; additional lift may move it off course. Comparing fins at the same stroke and water speed lets an engineer see what stiffness contributes before trying to correct the motion by changing the motor command.

## 4. Birds: How Landing Helps Close a Grasp

Birds can land on branches of different diameters without placing every toe at a predetermined angle. One useful feature to borrow is the way several joints share a pull while settling into different positions. A mechanism with fewer independent drives than movable joints is called *underactuated*. In a robotic foot, this allows the shape of the branch to help determine the final shape of the grasp [3].

The bird-inspired perching robot SNAG uses a tendon-like line routed around the ankle. At touchdown, the leg bends under the landing load. That motion tensions the line and draws the toes around the perch. Some of the energy the leg must absorb on landing therefore also helps it grip. The researchers reported that the grasp wrapped around irregular objects in **less than 50 ms** [3]. This is the time needed to close the grasp, not the time needed to balance the whole robot.

![Comparison of a bird foot and a mechanical gripper, showing how tendons or cables transmit force to the toes.](https://github.com/user-attachments/assets/74767979-21c3-497e-8ce1-89406e627ff0)

*Fig. 3. Biological and mechanical approaches to gripping a perch. On the bird side, (a) shows contact with the branch, (b) illustrates tendon movement near a joint, and (c) traces the tendon to the rear toe. On the robot side, (d) shows a spring mechanism, (e) a locking brake, (f) a cable drum and tensioning unit, and (g) a cable-driven toe with contact pads. For the SNAG perching study discussed in the text, see [3].*

To read Figure 3, follow the tendon on the left and the cable on the right. In both cases, a pull applied away from the branch reaches the points where the toes make contact. Gripping and balancing, however, remain different tasks. On SNAG, once the toes have closed, the ankle locks and an accelerometer on the foot triggers a balancing routine [3]. The mechanism handles the rapid first contact; feedback helps steady the body afterward.

## 5. Quadrupeds: Why a Running Leg Must Also Yield

A running leg has two different jobs within one stride. During *swing*, the foot moves toward its next foothold. During *stance*, it supports the body and pushes against the ground. Placing a heavy motor closer to the body reduces the inertia of the swinging leg: less mass sits far from the joint, where it is hardest to accelerate. At touchdown, the problem changes. The ground now pushes back on the foot, and the transmission affects how easily that force can move the leg [6].

The MIT Cheetah used a motor that produced high torque for its mass, paired with a **5.8:1 gear reduction** [6]. A larger reduction could multiply the torque of a smaller motor, but it would also make the motor harder to turn by pushing on the foot. In an ideal gearbox, the motor rotor's inertia as felt at the joint grows with the **square** of the reduction ratio. The relatively low ratio allowed the leg to yield more readily at impact. The controller could then regulate motor current to adjust joint torque and, through the leg geometry, the force at the foot [6].

![Quadruped diagram showing the center of mass, swinging legs, and upward ground reaction forces at the supporting feet.](https://github.com/user-attachments/assets/7b2d6d0a-adbc-4357-92e5-0accb5d6cef1)

*Fig. 4. Forces during quadruped movement. CoM marks the center of mass. The downward arrow represents the robot's weight, and the upward arrows at the supporting feet show the vertical components of the ground reaction forces. Curved arrows indicate leg swing. For the MIT Cheetah force-control experiments, see [6].*

In bounding tests, the researchers reported foot contacts as short as **85 ms** and peak forces above **450 N** [6]. Figure 4 helps explain why these measurements matter. The curved arrows describe where a leg is moving, while the arrows at the ground describe how the body is being supported. A foot can reach the intended position and still push too hard or too little during its brief contact with the ground.

## 6. What Transfers Beyond an Animal-Shaped Robot?

The three examples suggest a practical design question: **which response should happen immediately through the body, and which should depend on a measurement?** Water bends a fin throughout its stroke. A landing load starts to close a perching foot before a controller needs to estimate the branch diameter. A running leg yields at impact while its motors regulate the push that follows. In each case, the physical design changes the task left to the controller [2]–[6].

Each choice also has a cost. A flexible fin changes shape with water speed, so a stroke tested in still water may produce a different force in a current [2], [5]. Coupled toes can conform to a branch, but their angles cannot all be set independently [3]. A low gear ratio helps the ground move a running leg, but the motor must supply more of the joint torque itself [6]. Soft robots show the same trade-off more generally: a body that adapts readily to contact can also be harder to model and position precisely [4], [7].

These trade-offs suggest how to test a borrowed idea. For a swimming surface, compare forward thrust at the same stroke and flow speed. For a gripper, compare how well it holds objects of different diameters using the same closing command. For a running leg, measure the force during stance as well as the final foot position. None of these tests requires the machine to resemble the animal. Each asks whether a particular biological principle improves the function that matters.

## 7. Conclusion

Fish fins, bird feet, and running legs each reveal something a motor specification alone cannot predict: the direction of a force, the shape of a grasp, or the response to an impact. Their value to robot design lies in these relationships. Once engineers understand which response the body can supply, they can choose an actuator to support it and use feedback for the adjustments that still require information.

## 8. References

[1] G. V. Lauder, E. J. Anderson, J. Tangorra, and P. G. A. Madden, “Fish biorobotics: Kinematics and hydrodynamics of self-propulsion,” *Journal of Experimental Biology*, vol. 210, no. 16, pp. 2767–2780, 2007. [DOI](https://doi.org/10.1242/jeb.000265)

[2] J. Tangorra, C. Phelan, C. Esposito, and G. Lauder, “Use of biorobotic models of highly deformable fins for studying the mechanics and control of fin forces in fishes,” *Integrative and Comparative Biology*, vol. 51, no. 1, pp. 176–189, 2011. [Publisher](https://academic.oup.com/icb/article/51/1/176/639462)

[3] W. R. T. Roderick, M. R. Cutkosky, and D. Lentink, “Bird-inspired dynamic grasping and perching in arboreal environments,” *Science Robotics*, vol. 6, no. 61, Art. no. eabj7562, 2021. [DOI](https://doi.org/10.1126/scirobotics.abj7562)

[4] H. Hauser, T. Nanayakkara, and F. Forni, “Leveraging morphological computation for controlling soft robots: Learning from nature to control soft robots,” *IEEE Control Systems Magazine*, vol. 43, no. 3, pp. 114–129, 2023. [DOI](https://doi.org/10.1109/MCS.2023.3253422)

[5] J. L. Tangorra, G. V. Lauder, I. W. Hunter, R. Mittal, P. G. A. Madden, and M. Bozkurttas, “The effect of fin ray flexural rigidity on the propulsive forces generated by a biorobotic fish pectoral fin,” *Journal of Experimental Biology*, vol. 213, no. 23, pp. 4043–4054, 2010. [DOI](https://doi.org/10.1242/jeb.048017)

[6] P. M. Wensing, A. Wang, S. Seok, D. Otten, J. H. Lang, and S. Kim, “Proprioceptive actuator design in the MIT Cheetah: Impact mitigation and high-bandwidth physical interaction for dynamic legged robots,” *IEEE Transactions on Robotics*, vol. 33, no. 3, pp. 509–522, 2017. [DOI](https://doi.org/10.1109/TRO.2016.2640183)

[7] C. Laschi and M. Cianchetti, “Soft robotics: New perspectives for robot bodyware and control,” *Frontiers in Bioengineering and Biotechnology*, vol. 2, Art. no. 3, 2014. [DOI](https://doi.org/10.3389/fbioe.2014.00003)