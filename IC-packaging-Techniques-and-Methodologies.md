# Introduction

Integrated circuit (IC) packaging refers to the process in which circuitry fabricated on a die is enclosed in supporting material to protect the device and allow for external electrical signals and power to connect with the chip. The casing is referred to as the “package” and the process, “packaging.” Other functions of packaging include dissipating heat produced on the chip and allowing for mechanical connection of the chip to larger systems. 

Packaging techniques are tied intrinsically with the chip’s performance; badly done, it can negate circuit design optimizations, including parasitics, signal integrity, and thermal management. Since nearly all electronic devices today rely on IC’s and therefore IC packaging methodologies, it is important to consider the cost and performance trade-offs involved. 

# History

Early IC’s were packaged in glass, ceramic and metal flat packages appropriately known as flatpacks, arising from the need of protective enclosures and external connections for these devices. They were primarily used by the military after they were developed in the 1960’s by Y. Tao. By the 1970’s, commercial packaging shifted in favor of the Dual Inline Package (DIP) which were popular due to their rectangular shape that allowed for increased density of IC’s.

The increase in VLSI pin count, more than what the DIP could support, led to the development of the pin grid array (PGA) and leadless chip carrier (LCC), which could come with hundreds of pins compared to the common 2 rows of 7 pins a DIP may have. 

Further advances in clock frequencies and transistors led to the development and increase in popularity of surface-mounted chips in the 1980s, where the chips would be mounted directly onto the surface of a printed circuit board (PCB). These components would have much smaller leads or tabs that could be soldered onto the board, which allowed for greater circuit densities and smaller board size. Quad flat packages (QFP), ball grid arrays (BGA) and pin grid arrays (PGA) are examples of such. Although I/O density and electrical performance were improved (since shorter interconnects were used), thermal management became an increasingly large concern.

The 1990s saw the development of flip-chip packaging, also called C4 (Controlled Collapse Chip Connection), where connections across the surface of a die rather than around the periphery, would be placed. This saw improvements in interconnect length and thus, inductance, power delivery, I/O density, and thermal conduction.

# Packaging Types

<p style="text-align:center">
<img width="828" height="393" alt="image" src="https://github.com/user-attachments/assets/b19d1c59-8457-46b6-9d24-b2b89f139f8f" />

DIP, SOP, QFP, and BGA packaging illustration  ([1])</p>

Dual Inline Package (DIP): In this through-hole packaging method, two parallel rows of pins extend perpendicularly from package housing. The pins are spaced 2.54 mm (0.1 inches) apart, allowing DIP ICs to be placed on breadboards and perfboards in addition to PCBs. IC sockets may also be used. Variants of DIP ICs packages typically display four, six, eight, 14, 18, 20, 28, or 40 pins and are of a long rectangular form-factor. [1]

Small Outline Package (SOP): A surface mount packaging method, pins extend from either long side of the rectangular package housing. Spaced 1.27 mm apart or smaller, the pins extend from the side of the package in a gull-wing shape. There are many variations in the SOP family, including Small Outline Integrated Circuit (SOIC), Shrink Small Outline Package (SSOP), Thin Shrink Small Outline Package (TSSOP), and more. This packaging method is widely used in memory chips and amplifiers. [1]

Quad Flat Package (QFP): Similar in design to SOP, this surface mount packaging method features gull-wing leads. Unlike SOP, the pins extend from all four sides of the package, allowing for greater pin density (QFP packages may have anywhere from 30 to 300 leads). Pin pitch is similar to the SOP family–1.27mm or smaller pitches are available. Due to its small size, high pin density, and resistance to mechanical stress, QFP packaged ICs are often used in mobile phones. [3]

Ball Grid Array (BGA): In this surface mount packaging method, balls of solder are arranged in a grid pattern on the underside of the package. The solder balls are self-centering, allowing for less precise placement. The contact pitch is typically 1.27mm, but the use of a grid pattern allows for upwards of 200 individual leads. This packaging method is typically used with high-io IC designs, such as chips for mobile phones. [4]

<center><img width="640" height="385" alt="image" src="https://github.com/user-attachments/assets/08211d8c-67d3-4559-b219-96cf53be42b9" />

Pin Grid Array (https://commons.wikimedia.org/wiki/File:XC68020_bottom_p1160085.jpg)</center>


Pin Grid Array (PGA): This through-hole packaging technique is commonly used for microprocessors. The IC is placed within a ceramic package, with an array of pins arranged in a grid pattern on the bottom of the ceramic. The pins may be directly soldered to a PCB or inserted into a corresponding socket. Due to its association with microprocessors, PGA packaged ICs are often used in datacenters, AI, and communications industries. [2]

# Manufacturing Methods and Materials

The packaging process uses materials that must protect both the integrated circuit and its interconnecting devices from physical and electrical damage. Organic substrates like Bismaleimide-Triazine Resin serve as an inexpensive electrical insulator, while ceramic substrates like Aluminum Nitride have both strong structural integrity and excellent thermal conductivity. These provide a rigid base for the circuit to sit on. 

Next, underfill materials such as epoxy resins and silicones are used to fill in the empty space between the circuit and substrate. These materials are similarly chosen for their thermal and structural stability and adhesive properties. 

Finally, encapsulation materials are used to fully cover up the circuit and expose only the wanted I/O ports. Epoxy Molding Compound forms the familiar, black plastic of a packaged IC. Liquid Crystal Polymer is also used for high frequency applications that demand low dielectric loss and high thermal conductivity. In addition, a dedicated metal heat spreader can be placed on top to protect highly switching areas of the circuit from overheating. 

For interconnects, gold wire bonding and lead free solder link the chip to other devices while having high electrical conductivity and low corrosion. Traditional methods of wire bonding take up very little physical space while covering large distances. This allows for extremely precise connections, but fails under higher temperatures or humidity. In contrast, flip chip mounts the entire chip face down onto a PCB and melts solder to connect every joint all at once. To avoid the difficulties of later mounting chips, wafer-level packaging molds the chip die directly to the PCB, thus removing the need for a substrate. Silicon interposers, bridges, and redistribution layers allow for even more compact packaging, allowing multiple chips to be directly stacked on top of each other. 

# Impact on circuit performance

While device performance can be optimized through circuit design techniques and topologies, utilizing the correct packaging also plays a crucial role in determining device outcomes. The main concerns with regards to the impact of packaging on performance include thermal management, electrical performance, reliability, and many more. 

Thermal management is one of the key contributors to circuit performance and longevity since heat is a strain on circuits and a leading cause of noise. Packaging material and mechanical structure can hasten heat transfer through conduction and convection to ensure components are functioning at safe temperatures at all times.

Reliability under mechanical and environmental stress further ensures IC performance by protecting internal connections, bonding, and seals, especially for applications in harsh environments with extreme climate, humidity, corrosiveness, radiation, and mechanical shocks. 

# Recent Developments

Modern-day advanced packaging techniques include stacking multiple die in a vertical or horizontal fashion and packaging them together, known as system-in-package (SIP), which is valuable in space-constrained environments, and 2.5D or 3D IC packaging. The former utilizes silicon interposers to allow for adjacent placement of dies, while the latter utilizes through-silicon vias (TSV) to place components at high density between dies.

# Conclusion

IC development not only involves circuit design and optimization, but also requires careful selection of packaging type, material, and manufacturing process. As packaging techniques continue to advance towards smaller form factors and higher functionality alongside the scaling of chips, designing ICs with packaging in mind becomes increasingly crucial. It is therefore important to learn about IC packaging, understand the trade-offs between various package types, and design with these considerations in mind. 

# References
1. https://www.electronicsforu.com/resources/dip-smd-qfp-bga-ic-packages
2. https://www.nextpcb.com/blog/top-9-most-common-ic-packaging-types 
3. https://www.yic-electronics.com/blog/Everything-You-Need-to-Know-About-QFP-Quad-Flat-4.Package.html
5. https://www.intel.com/content/dam/www/public/us/en/documents/packaging-databooks/packaging-chapter-14-databook.pdf
6. https://www.asml.com/en/news/stories/2021/semiconductor-manufacturing-process-steps
7. https://anysilicon.com/the-ultimate-guide-to-semiconductor-packaging/
8. https://www.mckinsey.com/industries/semiconductors/our-insights/advanced-chip-packaging-how-manufacturers-can-play-to-win
9. https://en.wikipedia.org/wiki/Integrated_circuit_packaging
10. EEM216A Packaging, Dejan Markovic
11. https://www.samaterials.com/blog/thermal-management-materials-for-electronic-packaging.html
