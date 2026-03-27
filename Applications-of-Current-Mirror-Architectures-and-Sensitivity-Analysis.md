# 1.1 Introduction

Bias generation establishes a DC operating point for transistors so that circuits operate correctly for amplification. Bias generation is used in current mirrors,  which allows a reference current established in one device to be accurately duplicated or scaled by another. Although the basic two transistor current mirror is simple and compact, its accuracy is limited by practical non-idealities, including device mismatch, temperature variation, finite output resistance (early effect), and voltage headroom [1][3].

This article examines several BJT based current mirror architectures and analyzes their sensitivity to device mismatch, temperature variation, and output voltage. The bandgap reference and the LM741 operational amplifier are presented as case studies to illustrate how current mirror behavior influences bias generation and overall circuit performance, highlighting the design tradeoffs between accuracy, stability, and implementation complexity.


# 1.2 Functions of Current Mirrors

Fig. 1 shows a basic current mirror with two almost identical transistors sharing the same base and emitter notes, the only difference being that one transistor’s collector is connected to the base. The diode connected transistor sets the base-emitter voltage VBE​ because both transistors share the same V<sub>BE</sub>, the second transistor mirrors the current established by the first [1][3]. 
<div align="center">
<img width="320" height="319" alt="image" src="https://github.com/user-attachments/assets/72a2efdf-4aec-42e1-a7b7-5206921596e7" />

Fig. 1: Basic BJT Current Mirror
</div>
In the ideal case, the reference current must supply the output current and the base currents of both transistors, giving Eq. (1). Rearranging Eq. (1) yields  Eq. (2): 
<p align="center">
$I_{REF} = I_O + (2I_O / &#946)$ (1)
</p>

<p align="center">
$I_O = \frac{I_{REF}}{1+(2/&#946)}$ (2)
</p>

Thus, I<sub>O</sub> < I<sub>REF</sub> because part of the current supplies the base currents. Only when beta -> infinity does I<sub>O</sub> = I<sub>REF</sub>. Including the early effect changes Eq. (1) to become:

<p align="center">
$I_O = \frac{I_{REF}}{1+(2/&#946)}(1+\frac{V_{CB}}{V_A})$ (3)
</p>

This results in a finite output resistance, meaning the current isn’t perfectly constant.  Current mirrors are widely used to provide stable bias currents, act as active loads, and control gain in analog circuits such as differential amplifiers and operational amplifiers [1][3]. Since stable biasing is important in many analog circuits, this project focuses on applications in a bandgap reference and the LM741 operational amplifier [1][3].

# Applications

## 1. Bandgap Reference

### What is it?
A bandgap reference is a circuit that generates a stable DC reference voltage that is largely independent of temperature, supply voltage, and process variations. In integrated circuits, device parameters such as transistor gain, threshold voltage, and resistance change with temperature, which can cause bias currents and amplifier gains to drift. A bandgap reference considers this problem by combining two voltages with opposite temperature coefficients. The base-emitter voltage of a BJT (V<sub>BE</sub>)  decreases with temperature and therefore has a negative temperature coefficient (CTAT), while the thermal voltage V<sub>T</sub>=kT/q increases with temperature and has a positive temperature coefficient (PTAT). By properly scaling and summing a PTAT voltage with a CTAT voltage, the temperature dependencies cancel, producing a nearly temperature-independent reference voltage. This voltage is approximately equal to the extrapolated silicon bandgap voltage (~1.2 V).
<div align="center">
<img width="814" height="532" alt="image" src="https://github.com/user-attachments/assets/3f377efd-707f-4d89-957f-87130a852983" />

Figure 2: PTAT Circuit (Left) and CTAT Circuit (Right)

<img width="882" height="502" alt="image" src="https://github.com/user-attachments/assets/829c7186-7007-4d9c-8625-816e8aa02394" />

Figure 3: Bandgap Current Reference
</div>

### Goal
In modern integrated circuit design, it is essential to develop reference circuits that are robust against process, voltage, and temperature (PVT) variations while operating in various conditions. For instance, during heavy computational load, device temperature increases due to power dissipation, while supply voltage may fluctuate or decrease because of battery discharge, load transients, or regulator limitations.

### Sensitivity Analysis
By summing the CTAT and PTAT current, we will arrive at the following bandgap current.
<p align="center">
$I_O = \frac{V_{BE}}{R_{CTAT}} + \frac{(kT/q)ln(n)}{R_{PTAT}}$
</p>
We can analyze the sensitivity of our bandgap current by deriving with respect to temperature:
<p align="center">
$\frac{dI_O}{dT} = \frac{1}{R_{CTAT}}\frac{dV_{BE}}{dT}+\frac{ln(n)}{R_{PTAT}}(k/q)$
</p>
<p align="center">
$\frac{dI_O}{dT_O}=0 → \frac{1}{R_{CTAT}}\frac{dV_{BE}}{dT}= -\frac{ln(n)}{R_{PTAT}}(k/q)$
</p>
Since V<sub>BE</sub> has the following inverse relation to temperature, ∂V<sub>BE</sub>/∂T = -1.8mV/°C, we can tune our PTAT current sensitivity to match the CTAT by adjusting the value of n to yield us a reference that is pretty much independent of temperature to the first order. 

Due to the use of op-amps, there is a sensitivity to offset voltage and open loop gain. Improving our open loop gain can reduce our ΔV<sub>be</sub>. However, as we know, operating in higher frequencies will decrease our open loop gain. 

### Performance Limitations
Depending on the method implementation, i.e mosfet or BJT, there are different types of limitations. However, in this section, we will mainly discuss the general limitations that come with the BJT build. A major consideration is headroom. As seen in the figure, we must have enough supply voltage to keep at least three transistors in the forward-active region. 
<p align="center">
$V_{cc}>V_{CE,sat}+2|V_{BE}|≈2V$
</p>
In real world scenarios, transistors are also not perfectly matched, so there are variations in our reference output. A cascode structure can be used to increase the output resistance of our transistors. This decreases non-idealities due to Early Effect, enhances supply rejection, and reduces the coupling of output voltage variations into the reference current.  To limit the effect of the op amp offset issue and our need to minimize |V<sub>BE</sub>|, we must increase the value of n [6]. This means that the issue of chip space is a matter of concern for engineers.

## 2. LM741 Op-Amp

### What is it?
Along with the topology of bandgap circuits, the LM741 is a general op-amp that is integrated with applications such as multivibrators, comparators, and DC amplifiers, primarily from internal current mirror and reference architectures. Internally, the LM741 consists of a differential input stage and current mirror bias networks as shown in Figure 3, which is heavily relied on for bias generation, active loads, and current scaling between stages.  
<div align="center">
<img width="887" height="596" alt="image" src="https://github.com/user-attachments/assets/836a5415-71c7-4a25-9f06-a5495cabe301" />

Figure 4: LM741 Functional Block Diagram
</div>
For example, at the input portion of the amplifier there exists a differential input stage with an added tail current mirror. At the tail, transistors Q3 and Q4 act like an active load just before the current mirror identified with BJT’s Q5, Q6, and Q7, providing constant current for the emitters of the differential pair BJT’s. This current source topology is an improved BJT mirror design where the third transistor Q7 mitigates their base currents for more precise mirroring, compared to the simple two BJT current source where base current leakages can be significant. 

The LM741 IC has classic BJT current mirror architectures that are also subject to non-idealities such as device mismatch, temperature variations, and finite output resistance. For instance, internal architecture does not include a bandgap reference, making the current mirrors V<sub>BE</sub>-based rather than bandgap-stabilized. This permits the collector currents,
<p align="center">
$I_C=I_se^{V_{BE}/VT}$
</p>
of the BJT’s to vary exponentially with temperature, drifting the device's operating points. While the devices’ architecture mitigates non-idealities through IC layout and bias design, the residual effects are nonetheless considerably visible, making it important to generally understand in IC’s.   

### Goal
Our interests in these concepts and topologies within applications reside towards sensitivities such as temperature effects, device matching, and finite output resistance. The LM741 is a device that illustrates how practical current mirror implementations exhibit such sensitivities and how analog design mitigates, but does not eliminate these effects. Understanding such circuit constraints is vital to progress the robustness and reliability of analog devices. 

### Sensitivity Analysis 
Sensitivity refers to the strength of a system’s output response to variations in internal and external parameters. An operational amplifier’s sensitivity specifies on how much the output voltage changes which is because of a small internal imperfections (e.g. input offset voltage, bias current).  

The LM741’s input offset voltage (V<sub>OS</sub>), is the most significant sensitivity and has a small differential voltage that must be applied between the inputs to force the output to zero. The most common offset voltage for the LM741 is around 1 mV. The output error due to offset voltage, in a closed-loop configuration can be expressed as: 
<p align="center">
$V_{out,error} = (A_v)(V_{OS})$
</p>
where A<sub>v</sub> is the closed-loop gain. This expression showcases the sensitivity’s output to offset voltage is equal to the gain of the amplifier. Since gain increases, the output is more sensitive to internal offset voltage. 

The LM741l is also sensitive to input bias current and temperature variations. The input bias current being around 80 nA, flows through the input resistors and produces added voltage errors. If the input resistor is 100 kΩ:
<p align="center">
$V_{error}= (I_B)(R) = (80 nA)(100 kΩ) =  8mV$ 
</p>
This error is comparable to the offset voltage and shows how large input resistances are highly sensitive to bias current effects. On account of this, compensation techniques (e.g. adding a matching resistor on the non-inverting input) are often needed. 

The LM741’s built-in bipolar junction transistors (BJTs) are affected by temperature which alters the transistor parameters in its bipolar differential input stage. The BJT’s base-emitter voltage decreases with temperature at approximately 
<p align="center">
$\frac{dV_{BE}}{dT}≈ -2 mV/C°$
</p>
This change disarranges the balance of the input transistor pair and the offset voltage (VOS) drifts with temperature. The offset drift can be expressed as: 
<p align="center">
$\frac{dV_{OS}}{dT}$ (μVC°)
</p>
If the temperature changes by ΔT, the change in offset voltage can be expressed as: 
<p align="center">
$ΔV_{OS} = (\frac{dV_{OS}}{dT})ΔT$
</p>
The offset voltage being amplified by the closed-loop gain A<sub>y</sub>, has the resulting output shift as:
<p align="center">
$ΔV_{out} = (A_y)(ΔV_{OS})$
</p>
Since the input bias current increases through temperature, produces extra voltage error across input resistors: 
<p align="center">
$V_{error} = I_BR$
</p>
For that reason, temperature differences can cause drift in both offset voltage and bias current, which leads to amplified output errors in high-gain configurations. 

### Performance Limitations
The LM741 operational amplifier’s internal compensation and bipolar transistor design are among the many causes of several fundamental performance limitations. The finite-bandwidth being one of its biggest limitations, is characterized by the gain-bandwidth product (GBW). The closed-loop bandwidth is expressed as: 
<p align="center">
$BW = \frac{GBW}{A_V}$
</p>
where A<sub>V</sub> is the closed-loop gain. This equation showcases the gain-bandwidth product relationship between the gain and bandwidth, where increasing gain will reduce usable bandwidth. Another limitation is the slew rate, which refers to how fast the output voltage can change. The typical slew rate in an LM741 is approximately 0.5 V/µs. A sine wave’s maximum frequency  without a slew-rate distortion can be found through: 
<p align="center">
$SR = 2πf V_{peak}$
</p>
and can also be expressed as: 
<p align="center">
$f_{max}=\frac{SR}{2πf V_{peak}}$
</p>
If the required slope increases beyond the slew rate, the output waveform becomes distorted as a result of it. Having a limited input common-mode range, the LM741 is restricted from fully swinging its output to the supply rails. These limitations are what make the LM741 to be unsuitable for high-frequency, high-speed, low-voltage, or rail-to-rail applications. 

# Conclusion
The development of stable and reliable analog circuits and devices continues to be an ongoing effort due to the demand for stable operation under real-world conditions. Current mirrors are fundamental devices for bias generation and scaling current; however, their performance is limited by several non-idealities (e.g. mismatch in devices, temperature variation, finite output resistance). Exploring both bandgap reference circuits and the LM741 operational amplifier illustrates how sensitive these facts are to circuit stability/performance. Understanding these limitations and employing appropriate design techniques are both critical to the advancement of accurate and robust analog systems. 

# References
[1] A. Haft-Baradaran, “Basic and advanced current references,” University of Toronto, Tech. Rep., 2001. [Online]. Available: https://www.eecg.utoronto.ca/~kphang/papers/2001/haft_ref.pdf

[2] M. Mansoor C. B., G. Hanumantha Rao, and S. Rekha, “Low Power Fast Settling Switched Capacitor PTAT Current Reference Circuit for Low Frequency Applications,” *Advances in Science, Technology and Engineering Systems Journal*, vol. 5, no. 6, pp. 865–870, Nov. 2020. [Online]. Available: https://www.astesj.com/publications/ASTESJ_0506103.pdf

[3] W. Leach, Jr., Professor,  “Current Mirrors,” ECE 3050 Lecture Notes, Georgia Institute of Technology, Atlanta, GA, USA, 2008. [Online]. Available: https://leachlegacy.ece.gatech.edu/ece3050/notes/bjt/bjtmirr.pdf

[4] S. Sanchez, “Bandgap Reference Circuits,” ECE 607, Department of Engineering, Texas A&M University, College Station, TX, USA, 2009. [Online]. Available: https://people.engr.tamu.edu/s-sanchez/607%20Lect%204%20Bandgap-2009.pdf 

[5] Texas Instruments, “LM741 Operational Amplifier Datasheet,” SNOS285E, 2016. [Online]. Available: https://www.ti.com/lit/ds/symlink/lm741.pdf

[6] B. Razavi, “The Design of a Low-Voltage Bandgap Reference,” *IEEE Solid-State Circuits Magazine*, vol. 13, no. 3, pp. 6–16, Summer 2021. [Online]. Available: https://www.seas.ucla.edu/brweb/papers/Journals/BR_SSCM_3_2021.pdf

# Word Count
Word Count: 1861