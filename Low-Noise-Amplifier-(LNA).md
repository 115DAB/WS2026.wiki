# Low Noise Amplifiers (LNAs)

## Introduction

A low-noise amplifier (LNA) is an amplification device designed to amplify weak signals without introducing significant additional noise. Low-noise amplifiers are used in a wide range of systems, including radio-frequency circuits, wireless communication systems, and radar and satellite communication systems.

Most low-noise amplifiers are designed for weak signals just above the system noise floor. As a result, the component's design and properties can significantly affect the system's overall functionality. In this article, we investigate how LNA topologies balance these circuit properties with power, stability, and other competing design requirements.

## Background

Noise in the circuit usually stems from the resistor and the transistor. Resistor noise is modeled as thermal noise, and the transistor is modeled using either thermal or flicker noise (Figure 2). Thermal noise induces random carrier motion, whereas flicker noise arises from charge-trapping material defects. [5]

<div align="center">
<img width="584" height="166" alt="Figure 2 - Thermal Noise of a Resistor" src="https://github.com/user-attachments/assets/b79081e0-88b3-4283-80df-f83210d7e808" />
<br><em>Figure 2. Thermal Noise of a Resistor [5]</em>
</div>

<div align="center">
<table>
<tr>
<td align="center"><img width="276" height="212" alt="Figure 3a" src="https://github.com/user-attachments/assets/db5d3ba4-9304-40cf-9bae-bbfab5e2a6bc" /><br><em>Figure 3(a). Flicker Noise Current Source<br>Parallel with MOSFET [5]</em></td>
<td align="center"><img width="301" height="240" alt="Figure 3b" src="https://github.com/user-attachments/assets/b06e78d5-bb3e-4da6-979e-091caf5114bd" /><br><em>Figure 3(b). Flicker Noise Voltage Source<br>in MOSFET Gate [5]</em></td>
</tr>
</table>
</div>

A regular OP-Amp cannot be used because it uses many transistors, which contribute significant noise to the system, as can be seen in Figures 3a and 3b, where there are two noise sources from transistors. Instead, an inductor is used for a low-noise output, but it is very expensive due to geometric constraints that are significantly larger than those of transistors and the second-order effort required to couple with other inductors. Inductors are usually modeled with series resistance that contributes to thermal noise, unlike transistors, which suffer from both thermal and flicker noise. LNA primarily uses inductors and a minimum of transistors to amplify the signal, providing impedance matching and significantly reducing noise compared to an OP-Amp. [5]

## Key Performance Metrics

To evaluate an LNA architecture's ability to balance physical limitations against signal integrity, designers rely on the following metrics. The primary challenge in LNA design is meeting design specifications while ensuring that other metrics remain within reasonable ranges.

### I) Noise Figure (NF)

Noise figure is one of the most important metrics in LNA design, since it evaluates the degradation of the signal-to-noise ratio (SNR). Therefore, a lower NF value generally indicates better performance because it means the LNA is adding less noise to the signal. The **noise factor** \(F\) of a linear noisy two-port network is defined as [2]

$$
F=\frac{\mathrm{SNR}_{in}}{\mathrm{SNR}_{out}}
$$

**Equation (1).**

The **noise figure** is the noise factor expressed in decibels:

$$
NF = 10\log_{10}(F)
$$

**Equation (2).**

Using transistor noise parameters, the noise factor can also be written as [3]

$$
F = F_{\min} + \frac{R_n}{G_s}\left|Y_s - Y_{opt}\right|^2
$$

**Equation (3).**

where:

- **\(F_{\min}\):** Theoretical minimum noise factor when the source admittance is optimally matched.
- **\(R_n\):** Equivalent noise resistance, indicating the sensitivity of the noise factor to source mismatch.
- **\(Y_s\):** Source admittance looking into the network.
- **\(G_s\):** Real part of the source admittance.
- **\(Y_{opt}\):** Optimum source admittance.
- **\(F = \mathrm{SNR}_{in}/\mathrm{SNR}_{out}\):** Linear noise factor.

### II) Gain

Gain is the LNA's amplification factor. In RF circuits, gain is usually expressed as **power gain** in decibels:

$$
G_{dB} = 10\log_{10}\left(\frac{P_{out}}{P_{in}}\right)
$$

**Equation (4).**

In simplified discussions, voltage gain may also be written as

$$
G_{v,dB} = 20\log_{10}\left(\frac{V_{out}}{V_{in}}\right)
$$

**Equation (5).**

Amplifier gain has many design trade-offs. High gain is usually desired because it improves the strength of the output signal. However, excessive gain could also introduce additional noise and distortion into the signal if not properly accounted for. The gain of the LNA must be high enough to suppress the additional noise contributions of subsequent stages, particularly the mixer. [1]

### III) Figure of Merit

LNA design must simultaneously balance several competing and often interrelated performance metrics. For example, reducing noise could lead to an excessive increase in power consumption. Therefore, a figure of merit (FoM), such as that shown in Equation (6), is used to measure device performance. [2]

$$
\mathrm{FoM}_{LNA} = \frac{G \times IIP3 \times f_T}{(F - 1)\times P_{DC}}
$$

**Equation (6).**

where:

- **\(G\):** Linear gain of device
- **\(f_T\):** LNA bandwidth
- **\(IIP3\):** Input-referred third-order intercept point, which measures linearity
- **\(F - 1\):** Excess noise factor
- **\(P_{DC}\):** DC power consumption

This figure of merit combines several metrics to reward designs that achieve high gain, linearity, and bandwidth, while keeping excess noise factor and power consumption low. No single FoM captures all necessary design constraints, so different FoM expressions are used depending on the system's specific requirements. [1]

## Topology

### Common Base / Common Gate (CB/CG) with Inductive Load

<div align="center">
<img width="602" height="467" alt="Figure 6 - CB/CG with Inductive Load" src="https://github.com/user-attachments/assets/7de529fa-a859-435f-9b01-45533d3b641d" />
<br><em>Fig. 6. Common Base/Common Gate with Inductive Load [3]</em>
</div>

$$
F = 1 + g_m R_s + \left(\frac{R_s}{R_1}\right)\left(1+\frac{1}{g_m R_s}\right)^2
$$

**Equation (7).**

If expressed in decibels, the corresponding noise figure is

$$
NF = 10\log_{10}(F)
$$

**Equation (8).**

The CB/CG topology is mainly used for noise cancellation due to its good broadband input matching, with

$$
R_{in} \approx \frac{1}{g_m}
$$

**Equation (9).**

For impedance matching to a \(50\,\Omega\) source, this implies

$$
\frac{1}{g_m} \approx 50\,\Omega
$$

**Equation (10).**

to ensure minimal reflection. [4] The source input offers good linearity, stability, and wideband performance, but has low gain, which is why the NF is poor. A static voltage bias is required to maintain the turn-on of the transistor, which contributes to significant power consumption to achieve impedance matching. [3 & 4]

### Common Source / Common Emitter (CS/CE) with Inductive Degeneration

<div align="center">
<img width="532" height="458" alt="Figure 7 - CS/CE with Inductive Degeneration" src="https://github.com/user-attachments/assets/6dd3a8f6-2789-4109-8420-ef2d97159505" />
<br><em>Fig. 7. Common Source/Common Emitter with Inductive Degeneration [3]</em>
</div>

$$
F = 1 + g_m R_s \left(\frac{\omega_0}{\omega_T}\right)^2
$$

**Equation (11).**

If expressed in decibels, the corresponding noise figure is

$$
NF = 10\log_{10}(F)
$$

**Equation (12).**

The CS/CE has a high gain at resonance, which lowers the NF and rejects out-of-band signals. Since their input inductor allows carrier frequency to be tuned, as shown in Figure 7, two inductors cause it to exhibit narrowband behavior and be more sensitive to parasitic effects. [3 & 4]

## Comparison

Common-Base/Common-Gate (CB/CG) topologies offer superior broadband impedance matching, often utilizing a static bias voltage, which makes them highly effective for transimpedance applications, noise-canceling architectures, and broadband receiver designs [2, 4]. In contrast, Common-Source/Common-Emitter (CS/CE) configurations provide high sensitivity within a narrowband profile [2]. This allows CS/CE architectures to be easily tuned to specific operational frequencies, making them ideal for communication standards that require frequent carrier frequency shifts, such as WLAN, GPS, BLE, and Sub-6 GHz cellular applications [2].

## Conclusion

As discussed, Low Noise Amplifier design is critical in any application due to its proximity to the noise floor. Without introducing additional noise, LNAs must amplify weak signals and are primarily responsible for a system's receiver. A LNA's performance is determined by a combination of noise figure, gain, linearity, input matching, stability, bandwidth, and power. The noise figure measures how well the LNA suppresses the SNR and must also provide sufficient gain to reduce the noise contribution from subsequent blocks. Input matching is also a principal means of avoiding reflections and ensuring unconditional stability to prevent oscillations. The topologies mentioned above address various tradeoffs. For example, common-gate stages have a higher noise figure and power but provide stability and matching, whereas inductively degenerated common-source LNAs are narrowband and sensitive to parasitics but have a low noise figure and high gain. LNA design depends on the application and the environment in which it operates.

## Works Cited

1. EE215C B. Razavi Win. 13 HO #2 49 Low-Noise Amplifiers Design Specs, www.seas.ucla.edu/brweb/teaching/215C_W2013/LNAs.pdf. Accessed 15 Feb. 2026.
2. Choong-Yul Cha and Sang-Gug Lee, "A low power, high gain LNA topology," *ICMMT 2000. 2000 2nd International Conference on Microwave and Millimeter Wave Technology Proceedings* (Cat. No.00EX364), Beijing, China, 2000, pp. 420–423, doi: 10.1109/ICMMT.2000.895710.
3. *7. Low-Noise Amplifier Design*, www.cambridge.org/us/files/8113/6698/2364/HFIC_chapter_7_low-noise_amplifier_design.pdf. Accessed 15 Feb. 2026.
4. M. Steer, "2.2: Transmission Line Theory," *Engineering LibreTexts*, Jun. 23, 2023, eng.libretexts.org/Bookshelves/Electrical_Engineering/Electronics/Microwave_and_RF_Design_II_-Transmission_Lines(Steer)/02:_Transmission_Lines/2.02:_Transmission_Line_Theory. Accessed 14 Mar. 2026.
5. Texas Instruments, *Noise Analysis in Operational Amplifier Circuits*, Application Report SLVA043B, 2007.
