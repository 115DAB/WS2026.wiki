## **Introduction**

Current references, often implemented using current mirrors, emerge frequently in analog and mixed signal integrated circuit design. Circuit blocks that generate a near constant current despite fluctuations in supply voltage, temperature, and intrinsic fabrication differences. Within integrated circuits, current mirrors are used to set the quiescent points of amplifiers, oscillators, sensors, and biasing networks. Traditional approaches such as the Widlar current source and/or self biased references use negative feedback and device physics to stabilize currents that (hopefully) are independent of supply variations. [1]

Cutting edge modern IC design pushes these circuits to their limit. Supply voltages decrease yearly, and many many systems now operate on power budgets in the micro or nanowatt range. Within these constraints, device physics, layout, and voltage headroom become much more important. This paper will review classical current mirror layout and connect these current mirrors to modern design approaches, considerations, and low power applications. 

## **History of Current References**

Current and Voltage references predate transistors and integrated circuits, as early models utilized resistors and vacuum tubes to create low stability and accuracy devices. Instead of being used in commercial applications, early references were laboratory standards like the Weston cell and the Clarck cell. These devices used chemical reactions to create a temperature-independent constant voltage output of 1.019V, although it had massive drawbacks, given that it could not be tipped over or connected to a large load, as recovery of the voltage if it ceased would take days or weeks. [6]

As semiconductor physics developed, the first P-N based reference was introduced in the form of the zener diode. The diode was usually placed in parallel with the load and operated in reverse-biased operation, resulting in a reasonably accurate voltage reference that was simple to implement, given the single component count, but that was temperature sensitive, drifted, and required high voltage to operate. Low-voltage diodes were not used for reference purposes as they exhibited even more unpredictable behaviour. Before the move to transistor-based references, there was one last advancement in diode references with the development of the temperature-compensated zener reference. Under this design, negative temperature coefficient rectifier diodes were placed in series to negate the positive temperature coefficient of zener diodes, however this topology had to be run at a specific current, usually at 7.5mA, and had additional costs. [6]

With the invasion of photolithography and the introduction of commercial transistors JFETs and MOSFETs were developed. Soon came monolithic amplifiers and voltage ICs from the designs of Robert J.Widlar using precision current references, although the products still cost around 50$ and were hard to manufacture. Then the final milestone covered in this history section was reached, when in 1969 Widlar and National Semiconductor released the first bandgap-based reference which was a major shift in the industry and helped in the development of monolithic A/D and D/A converters.[6] 
<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/1/11/Westoncell_Volt.png" height="300" >
</p>

<p align="center">
  <em> Drawing of Weston standard Cell from the original US patent.
  Source: <a href="https://commons.wikimedia.org/wiki/File:Westoncell_Volt.png">Wikimedia Commons</a></em>
</p>

 


## **Classical Current References**

Early integrated circuits required stable bias currents to ensure amplifier gain, switching thresholds, and operating points remained relatively stable. Making these precise currents directly from a varying voltage source without huge resistors is challenging. This shortfall motivated the development of transistor based current references, whose overall design and behavior was more influenced by device parameters than supply voltage [1] [2].

One of the earliest examples of this is the Widlar current mirror, which is usually implemented with bipolar junction transistors (BJTs). Widlar solved the large resistor problem by creating emitter degradation on one branch of the mirror. The degradation (resistor) creates a small voltage drop, resulting in a decreased base-emitter voltage of the output transistor. Because the collector current of a BJT requires exponentially on Vbe, even a tiny reduction produces a huge reduction in current. Due to this, Widlar current mirrors can generate microamp or nanoampere currents while using practical resistor values [1].


<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/84/Widlar_Patent.PNG/1280px-Widlar_Patent.PNG" height="280">
</p>

<p align="center">
  <em>Widlar current source patent diagram
  <a href="https://commons.wikimedia.org/wiki/File:Widlar_Patent.PNG">Wikimedia Commons</a></em>
</p>


Another important development in current reference technology is self biased design. These circuits establish their own operating point through negative feedback loops, making the output current much more stable in regards to voltage variations. These architectures are the basis for many modern IC design biasing circuits [2].


## **Modern Current Ref Techniques** 

As ICs have slowly moved towards portable and battery powered systems, the requirements for current mirrors have not changed but the challenges associated with creating them have. Many many modern applications operate at tiny supply voltage ranges, often micro or nanowatt. With these tiny limitations, classical current references intended for higher voltage operation will become inefficient or not operate correctly. 

Due to this problem, sprouted out one of the most important developments in modern reference design; MOS subthreshold operation. When a MOSFET operates below its threshold voltage, the drain current acts similarly to a BJT. The drain exhibits exponential dependence on the gate voltage. This property allows circuit designers to generate very very small currents using a tiny voltage difference, allowing everything to be copasetic and compact [3]. 

However, operating within this subthreshold voltage introduces new challenges. Leakage currents, slight device impurities, and temperature stability become increasingly important the lower power you go. Circuits that normally function at milliampere levels, as previously mentioned, become unstable and inefficient at smaller amperages. Due to this careful layout, compensation, and startup design are desirable factors to look out for. 

As a result of this, modern analog and mixed signal priorities have shifted greatly.  Absolute precision accuracy is no longer paramount, and many circuits prioritize efficiency relying on calibration or trimming to recover accuracy. 


## **Cutting Edge Design**

The need for reliable operation at low power has driven serious innovation in current reference design. A hot spot for this as previously mentioned, is reduction of voltage headroom requirements. Bandgap reference circuits typically require ~1.2V which is extremely incompatible with modern low voltage systems. To address this, designers have developed sub bandgap and low headroom reference architectures that are capable of operation significantly below 1V [3]. 

<p align="center">
  <span style="background-color:white; padding:12px; display:inline-block;">
    <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/13/Bandgap-reference.svg/1280px-Bandgap-reference.svg.png" height="300">
  </span>
</p>

<p align="center">
  <em>Bandgap reference principle — 
  <a href="https://commons.wikimedia.org/wiki/File:Bandgap-reference.svg">Wikimedia Commons</a></em>
</p>


Temperature compensation techniques have also made bounds forwards. Classical references relied on first order cancellation of temperature effects, but modern day designs incorporate complex curvature or additional compensation networks to improve the overall stability and performance across vast temperature ranges. These methods increase circuit complexity, they make up for it by allowing virtually no temperature drift. 


## **Biomedical & Low Power Applications**

An important and very relevant application of current mirrors is their critical roles in biomedical devices and low power systems. Devices such as wearable health monitors, implantable defibrillators, and neural interfaces all rely heavily on portable power and efficient circuit design. 

To meet these harsh requirements, designers virtually always start their designs in the subthreshold domain. Circuit operation taking place in the nanoampere or picoampere range being fed extremely important data, consuming extremely low power. In many of these biomedical applications, current mirrors are used to bias amplifiers, sensor interfaces, or analog to digital converters that view extremely small signals coming from the patient. Any drift or interference can potentially affect the data provided by the patient leading to an incorrect differential diagnosis. Things such as electrocardiograms need to be precise 100% of the time, as an incorrect set of data from a faulty current mirror can have serious complications for the treatment of the patient.


## **Conclusions**

Current references remain fundamental building blocks of analog design. Older, classical architectures like the Widlar mirror have shown us effective methods for stable current, but are no longer used in the modern era. 

The continued shrinking of supply voltages and growing importance of efficiency has pushed the development of current references greatly. Techniques such as subthreshold biasing and improved temperature stability allow modern circuits to reliably operate under extreme conditions.

As integrated circuits move towards lower and lower power, current reference design becomes increasingly important, balancing device fabrication, circuit topology, and layout to achieve desired performance. 

## **References**
[1] B. Razavi, *Design of Analog CMOS Integrated Circuits*. McGraw-Hill.

[2] D. Johns and K. Martin, *Analog Integrated Circuit Design*. Wiley.

[3] A. Wang, B. Calhoun, and A. Chandrakasan, “Subthreshold design for ultra-low-power systems,” IEEE Journal of Solid-State Circuits.

[4] “Bandgap voltage reference,” Wikipedia, https://en.wikipedia.org/wiki/Bandgap_voltage_reference

[5] “Widlar current source,” Wikipedia, https://en.wikipedia.org/wiki/Widlar_current_source

[6]L. T. Harrison, Current Sources and Voltage References: A Design Reference for Electronics Engineers. Elsevier, 2005.

[7] “Weston cell,” Wikipedia, https://en.wikipedia.org/wiki/Weston_cell 
