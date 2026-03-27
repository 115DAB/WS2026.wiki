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

# 2 Applications

## 2.1 Bandgap Reference

### 2.1.1 Definitions

A bandgap reference produces a stable DC reference voltage and a low-voltage reference value that does not vary significantly with change in ambient temperature, input supply voltage, or process variations. However, variations in the parameters of individual integrated circuit devices (e.g., transistor gain, threshold voltage, and resistance ) with temperature may result in drift of both bias currents and amplifier gain. By scaling and summing a PTAT and CTAT voltage, the temperature dependencies cancel, producing a nearly temperature independent reference voltage close to the silicon bandgap (~1.2 V). The PTAT and CTAT circuit topologies are shown below in Fig. 2, and the bandgap implementation is shown in Fig. 3.

<div align="center">
<img width="814" height="532" alt="image" src="https://github.com/user-attachments/assets/3f377efd-707f-4d89-957f-87130a852983" />

Figure 2: Fig. 2: PTAT circuit (a) and CTAT circuit (b)

<img width="882" height="502" alt="image" src="https://github.com/user-attachments/assets/829c7186-7007-4d9c-8625-816e8aa02394" />

Figure 3: Bandgap Current Reference
</div>

### 2.1.2 Sensitivity Analysis
Summing the CTAT and PTAT currents, we arrive at the following bandgap current:

<p align="center">
$I_O = \frac{V_{BE}}{R_{CTAT}} + \frac{(kT/q)ln(n)}{R_{PTAT}}$ (4)
</p>

Analyzing the sensitivity of our bandgap current by deriving with respect to temperature:

<p align="center">
$\frac{dI_O}{dT} = \frac{1}{R_{CTAT}}\frac{dV_{BE}}{dT}+\frac{ln(n)}{R_{PTAT}}(k/q)$ (5) 
</p>

<p align="center">
$\frac{dI_O}{dT_O}=0 → \frac{1}{R_{CTAT}}\frac{dV_{BE}}{dT} = -\frac{ln(n)}{R_{PTAT}}(k/q)$ (6)
</p>

V<sub>BE</sub> exhibits an inverse relation to temperature given by:

<p align="center">
$\frac{dV_{BE}}{dT} \simeq -1.8 mV/C^{o}$ (7)
</p>

From (6), the PTAT current sensitivity must be tuned to match the CTAT by adjusting the value of n to yield a current reference that is approximately temperature independent to the first order. Due to the use of op amps, there is sensitivity to offset voltage and open loop gain as well. Improving our open loop gain can reduce our V<sub>BE</sub>. However, operating in higher frequencies will result in an attenuated open loop gain. 

### 2.1.3 Performance Limitations

Depending on the method implementation (MOSFET or BJT), different limitations arise. In this section, we focus on the general limitations with the BJT. One key constraint is headroom. Demonstrated in Fig. 2b, enough voltage must be supplied to keep at least three transistors in forward active. The applied supply voltage is given by:

<p align="center">
$V_{cc}>V_{CE,sat}+2|V_{BE}| \approx 2V$ (8)
</p>

Here, V<sub>CE,sat</sub> represents the minimum collector emitter voltage required to prevent the transistor from entering saturation and to maintain forward active operation. In practice, transistors are not perfectly matched, introducing variations in our reference output. A cascode structure can increase the output resistance of our transistors, reducing Early effect non idealities, improving supply rejection, and limiting coupling of output voltage variations into the reference current.  To mitigate the op amp offset issue and our need to minimize V<sub>BE</sub>, we must increase the value of n, which increases the chip area [6].

## 2.2 LM741 Op-Amp

The LM741 is a general op amp that is utilized in applications including multivibrators, comparators, and DC amplifiers. Its operation primarily revolves around 
internal current mirrors and reference architectures. It contains a differential input state and current mirror bias networks that generate bias as shown in Fig. 4, acting as active loads and scaling current between stages [5]. 
 
<div align="center">
<img width="887" height="596" alt="image" src="https://github.com/user-attachments/assets/836a5415-71c7-4a25-9f06-a5495cabe301" />

Figure 4: LM741 Functional Block Diagram [5]
</div>

At the input stage of the amplifier, a differential pair uses a tail current mirror, where transistors Q3 and Q4 act as active loads, while BJTs Q5, Q6, and Q7 all form a current mirror that supplies a constant bias current to the emitters. This improves the basic two-transistor BJT mirror by reducing base current effects.

The LM741 has classic BJT current mirror architectures that are also subject to non-idealities such as temperature variations and finite output resistance. Its internal architecture doesn’t have a bandgap reference, so the current mirrors  are VBE based rather than bandgap stabilized, causing the BJT collector currents’ temperature to vary exponentially and drift the device’s operating points as expressed in Eq. (9): 

<p align="center">
$I_C=I_se^{V_{BE}/VT}$ (9)
</p>

The device’s design in IC layout and bias design reduces non-idealities, however, the residual effects remain significant and are important to understand in ICs.  

### 2.2.2 Sensitivity Analysis 

Sensitivity is how strongly a system’s output responds to variations in internal and external parameters. In an operational amplifier, the sensitivity shows how much the output voltage changes from small internal fluctuations (e.g., input offset voltage, bias current). The LM741’s input offset voltage (V<sub>OS</sub>) has the most significant sensitivity, representing a small differential input voltage required to produce a zero output.  

The LM741’s typical VOS is around 1mV. With A<sub>v</sub> being defined as the closed loop gain, the output error in a closed loop configuration can be expressed as: 

<p align="center">
$V_{out,error} = (A_v)(V_{OS})$ (10)
</p>

The output error is proportional to the amplifier gain, meaning that a higher gain amplifies the effect of the internal offset voltage.

The LM741l is also sensitive to input bias current and temperature variations. An input bias current of typically 80 nA goes through the input resistors, resulting in additional voltage errors. For example, with a 100 kΩ input resistor: 

<p align="center">
$V_{error}= (I_B)(R) = (80 nA)(100 kΩ) =  8mV$ (11)
</p>

This error is comparable to the offset voltage, showing how large input resistances are highly sensitive to bias current effects, so compensation techniques (e.g., additional matching resistor on non-inverting input) are needed. 

Given in (7), the LM741’s built-in bipolar junction transistors (BJTs) are affected by temperature. This alters the transistor parameters in its bipolar differential input stage, which disarranges the balance of the input transistor pair. In addition, the offset voltage (V<sub>OS</sub>) drifts 
with temperature. The offset drift can be expressed as:

<p align="center">
$\frac{dV_{OS}}{dT}$ (12)
</p>

If the temperature changes by ΔT, the change in offset voltage can be expressed as: 

<p align="center">
$ΔV_{OS} = (\frac{dV_{OS}}{dT})ΔT$ (13)
</p>

The offset voltage, being amplified by the closed-loop gain, has the resulting output shift as:

<p align="center">
$ΔV_{out} = (A_y)(ΔV_{OS})$ (14)
</p>

Since the input bias current increases with temperature, it produces extra voltage error across the input resistors: 

<p align="center">
$V_{error} = I_BR$ (15)
</p>

For that reason, temperature differences can cause drift in both offset voltage and bias current, which leads to amplified output errors in high-gain configurations.  

### 2.2.3 Performance Limitations

A major limitation for the LM741 is its internal compensation and bipolar transistor design, specifically its finite bandwidth that is characterized by the gain-bandwidth product (GBW). The closed loop bandwidth is expressed as:
 
<p align="center">
$BW = \frac{GBW}{A_V}$ (17)
</p>

This demonstrates the GBW product relationship between gain and bandwidth, where increasing gain reduces the usable bandwidth. Another limitation is the slew rate, the maximum rate of output changing, and is around 0.5 Vµs. A sine wave’s maximum frequency without a slew rate distortion can be found through: 

<p align="center">
$SR = 2πf V_{peak}$ (18)
</p>

This can be expressed as Eq. (18), where exceeding the slew rate can cause the output waveform to distort: 

<p align="center">
$f_{max}=\frac{SR}{2πf V_{peak}}$ (19)
</p>

# 3. Discussion

The LM741’s limited input common-mode range restricts its output swing, making it unsuitable for high speed, high frequency, low voltage, or rail to rail applications. It is also more temperature sensitive than a bandgap reference, with an input offset drift of ~15 µV/°C, causing a 1.5 mV shift over 100 °C that can introduce errors in high-gain precision circuits [5].

In contrast, bandgap reference circuits are designed to minimize temperature sensitivity by combining CTAT and PTAT voltages, resulting in a nearly constant output voltage across temperature variations. 

Overall, the bandgap reference is ideal for precise bias and reference generation, but it is more complex, requires more silicon area, and needs higher voltage headroom compared with the simpler, though less stable, LM741.

# 4. Conclusion

The development of stable and reliable analog circuits and devices continues to be an ongoing effort due to the demand for stable operation under real-world conditions. The bandgap reference provides precise biasing and temperature stability, though it requires more complex design and higher voltage headroom. The LM741 is an ideal component for basic signal amplification and internal frequency compensation for standard configurations, but could be limited by temperature variations and finite bandwidth. Current mirrors are fundamental devices for bias generation and scaling current; however, their performance is limited by several non-idealities. Understanding these limitations and employing appropriate design techniques are both critical to the advancement of accurate and robust analog systems. 

# References
[1] A. Haft-Baradaran, “Basic and advanced current references,” University of Toronto, Tech. Rep., 2001. [Online]. Available: https://www.eecg.utoronto.ca/~kphang/papers/2001/haft_ref.pdf

[2] M. Mansoor C. B., G. Hanumantha Rao, and S. Rekha, “Low Power Fast Settling Switched Capacitor PTAT Current Reference Circuit for Low Frequency Applications,” *Advances in Science, Technology and Engineering Systems Journal*, vol. 5, no. 6, pp. 865–870, Nov. 2020. [Online]. Available: https://www.astesj.com/publications/ASTESJ_0506103.pdf

[3] W. Leach, Jr., Professor,  “Current Mirrors,” ECE 3050 Lecture Notes, Georgia Institute of Technology, Atlanta, GA, USA, 2008. [Online]. Available: https://leachlegacy.ece.gatech.edu/ece3050/notes/bjt/bjtmirr.pdf

[4] S. Sanchez, “Bandgap Reference Circuits,” ECE 607, Department of Engineering, Texas A&M University, College Station, TX, USA, 2009. [Online]. Available: https://people.engr.tamu.edu/s-sanchez/607%20Lect%204%20Bandgap-2009.pdf 

[5] Texas Instruments, “LM741 Operational Amplifier Datasheet,” SNOS285E, 2016. [Online]. Available: https://www.ti.com/lit/ds/symlink/lm741.pdf

[6] B. Razavi, “The Design of a Low-Voltage Bandgap Reference,” *IEEE Solid-State Circuits Magazine*, vol. 13, no. 3, pp. 6–16, Summer 2021. [Online]. Available: https://www.seas.ucla.edu/brweb/papers/Journals/BR_SSCM_3_2021.pdf

# Word Count
Word Count: 1861