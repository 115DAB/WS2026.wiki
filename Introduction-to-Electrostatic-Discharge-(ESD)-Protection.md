## Overview
Electrostatic discharge is the sudden discharge of static electricity built up on insulator materials. This occurs commonly in daily life; for example, touching a doorknob after rubbing your socks on a mat. However, for electronic devices, this is a dangerous phenomenon that can be harmful to the device as well as the safety of people nearby. 

<p align="center">
<img width="503" height="404" alt="Image" src="https://github.com/user-attachments/assets/9c0afde6-1d01-4f0a-b4b6-281fcad2ec93" />
<br>
<em> Figure 1. ESD from finger to an electronic part. [5] <em>
</p>

Since there is charge-mobile conductor material in an electronic device, damage due to ESD is not limited to the exposed surface of the device. Additionally, not much charge is required to significantly affect a nanometer-wide piece of insulation between semiconductor materials. Because much ESD damage is permanent, it is important to take measures to protect electronic devices.

ESD can happen to electronics through people, moving objects, and contact with a charged insulator. Even without any physical contact, moving people and objects can still cause ESD in a device due to changing electromagnetic fields and induction. Such a discharge can be a sudden, catastrophic event leading to immediate device failure, or a latent, slow process degrading device performance. While the former is more dangerous, the latter can be difficult to identify and be overlooked during testing.

ESD can be minimized from both the environmental and circuit-based perspective.
Environmentally, it is important to prevent the buildup of charge in a workplace containing electronic parts. This is done with various methods, including providing a ground connection to both workers and surfaces, wearing clothing made from non-static materials, and using a Faraday cage to enclose circuit parts. Within the circuit, paths to direct excess voltage can be incorporated using diodes, varistors, as well as other circuit components. Such measures against ESD are required to protect circuit functionality, performance, and human safety. In this paper, we will discuss ESD sensitivity and damage classifications, as well as the environment and circuit-based controls to prevent ESD damage.

## ESD Classification
ESD Sensitivity tells us the maximum voltage a device can handle in the case of an ESD event. There are three main models:


### I. Human Body Model
This model simulates a discharge from a human body. Think of the shocks you feel from your finger after moving around on carpet. We model this by a 100 pF capacitor discharging through a 1500 ohm resistor to ground [1].

Class | Voltage Range
-- | --
0 | <250V
1A | 250 - <500V
1B | 500 - <1000V
1C | 1000 - <2000V
2 | 2000 - <4000V
3A | 4000 - <8000V
3B | >= 8000V

Table 1. Voltage Levels for Human Body Model


### II. Machine Model
The machine model is modeled by a 200 pF capacitor discharging to ground directly, and models a low resistance case of the human body model [1].

Class | Voltage Range
-- | --
M1 | <100V
M2 | 100 - <200V
M3 | 200- <400V
M4 | >= 400V

Table 2. Voltage Levels for Machine Model


### III. Charged Device Model
This model considers the case where a device is discharged through a single pin or connecter directly to ground [1].

Class | Voltage Range
-- | --
C1 | <125V
C2 | 125V- <250V
C3 | 250 - <500V
C4 | 500- <1000V
C5 | 1000 - <1500V
C6 | 1500 - <2000V
C7 | >= 2000V

Table 3. Voltage Levels for Charged Device Model


## ESD Damage
ESD damage is classified into three main groups.

### I. Catastrophic Damage
Catastrophic damage is damage that destroys the device outright. This is caused by high energy ESD events. 

When a device is completely destroyed, completion of a project is completely halted, and measures need to be taken to prevent reoccurrences. This costs time and money to resolve.


### II. Parametric Failure
A parametric failure is one that leaves the device semi-functional. This is most likely caused by medium level events which fail to affect the entire device.

These events can be detected easily and can be prevented, as was the case for catastrophic damage. Money and time are still lost however.

### III. Latent Failure
Latent failures are failures which do not occur until after initial testing, such as in the field. These are usually caused by smaller discharges which are even harder to detect during testing.

These events can be the most dangerous. This is because although the damage is minor, the devices affected can fail when outside the hands of the designers and producers. This can cause system failure, loss of property, or life. 


## Environment Controls
The risk of ESD damage can be minimized by creating an environment with minimal charge accumulation. This approach works best when the device is in a controlled lab environment, such as board fabrication or testing. Any insulator can accumulate charge, making most regular tools and equipment ESD unsafe [2]. To minimize risk, semi-conductive ESD equipment should be used in as many places as possible.

### Grounding Equipment
Most ESD equipment function by grounding the device and person. They present a path to ground through high resistance, allowing for passive charge dissipation [1]. Low resistance paths, such as metal wires, should not be used to avoid electrocution.

Table 4. List of Grounding Equipment
Equipment | Purpose
-- | --
Anti-static Wristband | A conductive wristband to ground skin.
Smock | Conductive outer clothing that dissipates charge on cloth.
Conductive Table Mat or Table | Table mat or table that grounds tools and devices placed on top.
Conductive Ground Mat | A mat placed on the floor to ground shoes.
ESD Shoes | Conductive shoes connect the ground mat to the body.
ESD Chair | A conductive chair dissipates charge on cloth.
Grounded Soldering Iron | Grounding ensures charge does not accumulate on soldering tips.

### Humidity
Humidity level has a significant impact on the risk of ESD. High humidity increases the conductivity of air, allowing for passive charge dissipation. A relative humidity of 30% to 70% is recommended [1]. If humidity is below 30%, a humidifier may help.

### Air Ionizer
Air ionizers blow positive and negative ions into the air, making the air highly conductive [2]. This allows for significantly faster charge dissipation compared to air. Air ionizers must be well calibrated to ensure objects do not become charged. For highly sensitive devices, an ionizer should be used with caution as it can cause ESD damage [1].

### Monitoring Equipment
To ensure ESD equipment is functioning properly, monitoring devices exist.

A continuous monitoring device alerts the user when a piece of equipment is not connected [2]. This is most commonly used for wristbands.

An electrostatic field meter is a non-contact device used to measure static voltage [2]. This device is used to ensure no charges are present on objects.


### Storage
ESD sensitive devices should be stored in specialized containers made of conductive plastic. Typically, these containers come as boxes or bags.

### Equipment and Severity
A full set of ESD equipment can be expensive and inconvenient to use. Depending on various factors, including use case, device sensitivity, and risk tolerance, different equipment should be used. For low risk scenarios, an ESD wristband may suffice. In high risk situations, all equipment should be used [1].

## Circuit Based Controls
A significant component of ESD system protection depends on circuit design. 

### Transient Voltage Suppressor (TVS)
In a printed circuit board design, selecting an appropriate TVS is critical. A TVS is an array of diodes that exhibits high impedances for typical voltages, but shunts transients that exceed a normal range. By doing so, destructive current is grounded before it can cause problems [4].  
<p align="center">
<img width="237" height="263" alt="Image" src="https://github.com/user-attachments/assets/12527128-2ff9-4dc6-89ea-92837fbee879" />
<br>
<em> ESD protection scheme with TVS [4]. <em>
</p>

### Vias
Printed circuit boards in modern layouts rely on vias, layer to layer routing that minimizes board area. This proves to be a critical variable in ESD protection. Generally, placing a via between the ESD source and TVS is detrimental, as it creates a bottleneck in discharging an ESD event, but cannot be entirely avoided due to modern design constraints. As such, routing techniques are employed to minimize ESD voltage at protected ICs.
<p align="center">
<img width="895" height="221" alt="Image" src="https://github.com/user-attachments/assets/1922024b-ec19-40b8-87f3-19befb8b2960" />
<br>
<em> Via routing [4]. <em>
</p>

### Grounding Schemes
Grounding schemes are another essential component for ESD protection. Having an independent TVS ground that is separate from other ground pins in a design generally provides a robust solution for ESD, but is difficult to achieve in high speed designs across multiple ground planes, which are needed to dissipate the ESD current without increasing ESD voltage. Thus, best practice design generally follows using a common ground for protected circuits. 
<p align="center">
<img width="825" height="424" alt="Image" src="https://github.com/user-attachments/assets/854a2c27-76f2-4f21-b2c1-cf96d750b039" />
<br>
<em> Ground plane stitching scheme [4]. <em>
</p>

## Conclusion
Effective ESD protection is a complex and invaluable measure that must be taken seriously in modern electronics. By understanding the primary sensitivity models, incorporating environmental control measures, and designing circuit-based safeguards, device integrity can be properly maintained.

## References
[1] “WORKMANSHIP MANUAL FOR ELECTROSTATIC DISCHARGE CONTROL,” NASA, National Aeronautics and Space Administration Washington, DC 20546, Accessed: Feb. 15, 2026. [Online]. Available: https://standards.nasa.gov/standard/NASA/NASA-HDBK-873921

[2] “A Complete Guide to ESD Protection,” uk.rs-online.com. https://uk.rs-online.com/web/content/discovery/ideas-and-advice/esd-protection-guide

[3] “EOS/ESD Fundamentals Part 1 | EOS/ESD Association, Inc.,” www.esda.org. https://www.esda.org/esd-overview/esd-fundamentals/part-1-an-introduction-to-esd/

[‌4] “ESD Protection Layout Guide | Texas Instruments,” [www.ti.com](http://www.ti.com/). https://www.ti.com/lit/an/slva680a/slva680a.pdf?ts=1771177610834&ref_url=https%253A%252F%252Fwww.google.com%252F

[5] "Images of ESD Damage," Desco.com. https://desco.blog/2013/07/09/images-of-esd-damage-2/
