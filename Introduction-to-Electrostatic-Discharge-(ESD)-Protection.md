## Overview
Electrostatic discharge is the sudden discharge of static electricity built up on insulator materials. This occurs commonly in daily life; for example, touching a doorknob after rubbing your socks on a mat. However, for electronic devices, this is a dangerous phenomenon that can be harmful to the device as well as the safety of people nearby. 

Since there is charge-mobile conductor material in an electronic device, damage due to ESD is not limited to the exposed surface of the device. Additionally, not much charge is required to significantly affect a nanometer-wide piece of insulation between semiconductor materials. Because much ESD damage is permanent, it is important to take measures to protect electronic devices.

ESD can happen to electronics through people, moving objects, and contact with a charged insulator. Even without any physical contact, moving people and objects can still cause ESD in a device due to changing electromagnetic fields and induction. Such a discharge can be a sudden, catastrophic event leading to immediate device failure, or a latent, slow process degrading device performance. While the former is more dangerous, the latter can be difficult to identify and be overlooked during testing.

ESD can be minimized from both the environmental and circuit-based perspective.
Environmentally, it is important to prevent the buildup of charge in a workplace containing electronic parts. This is done with various methods, including providing a ground connection to both workers and surfaces, wearing clothing made from non-static materials, and using a Faraday cage to enclose circuit parts. Within the circuit, paths to direct excess voltage can be incorporated using diodes, varistors, as well as other circuit components. Such measures against ESD are required to protect circuit functionality, performance, and human safety.

## ESD Classification
## Environment Controls
The risk of ESD damage can be minimized by creating an environment with minimal charge accumulation. This approach works best when the device is in a controlled lab environment, such as board fabrication or testing. Any insulator can accumulate charge, making most regular tools and equipment ESD unsafe [2]. To minimize risk, semi-conductive ESD equipment should be used in as many places as possible.

### Grounding Equipment
Most ESD equipment function by grounding the device and person. They present a path to ground through high resistance, allowing for passive charge dissipation [1]. Low resistance paths, such as metal wires, should not be used to avoid electrocution.

Table n. List of Grounding Equipment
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
Air ionizers blow positive and negative ions into the air, making the air highly conductive. This allows for significantly faster charge dissipation compared to air. Air ionizers must be well calibrated to ensure objects do not become charged. For highly sensitive devices, an ionizer should be used with caution as it can cause ESD damage.

### Monitoring Equipment
To ensure ESD equipment is functioning properly, monitoring devices exist.

A continuous monitoring device alerts the user when a piece of equipment is not connected [2]. This is most commonly used for wristbands.

Electrostatic field meter is a non-contact device used to measure static voltage [2]. This device is used to ensure no charges are present on objects.


### Storage
ESD sensitive devices should be stored in specialized containers made of conductive plastic. Typically, these containers come as boxes or bags.

### Equipment and Severity
A full set of ESD equipment can be expensive and inconvenient to use. Depending on various factors, including use case, device sensitivity, and risk tolerance, different equipment should be used. For low risk scenarios, an ESD wristband may suffice. In high risk situations, all equipment should be used.

## Circuit Based Controls

## References


