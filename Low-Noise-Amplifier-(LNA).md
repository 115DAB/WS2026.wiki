# Low Noise Amplifiers (LNAs)

## Introduction
An LNA (low-noise amplifier) is an electronic amplification device designed to amplify weak signals without introducing significant additional noise. Low-noise amplifiers are used in a wide range of systems, including radio-frequency circuits, wireless communication systems, and radar and satellite communication systems.

Most low-noise amplifiers are designed for weak signals just above the system noise floor. As a result, the component's design and topology can significantly affect the system's overall functionality. Three common performance metrics of an LNA are its **Noise Figure**, **Gain**, and **Linearity**. The most difficult part of designing an LNA is balancing these circuit properties against **power** and **stability**, along with other LNA design goals.

---

## Background

### Transmission Theory
Every wire behaves like a transmission line if the frequency or the dimensions are high enough. A simple wire needs to be modeled with an inductor and a capacitor if lossless. Realistically, it is usually modeled with an inductor, a capacitor, and a resistor.

**Fig. 1. Transmission Line equivalence**

In radio-frequency (RF) engineering, **scattering parameters (S-parameters)** are used to characterize a system's efficiency.

**Fig. 2. Scattering Parameters Matrix Meaning**

Noise in the circuit usually stems from the resistor and the transistor. Resistor noise is modeled as **thermal noise**, and the transistor is modeled using either **thermal** or **flicker noise**.

Thermal noise induces random carrier motion, whereas flicker noise arises from charge-trapping material defects.

- **Fig. 3. Thermal Noise of Resistor**
- **Fig. 4. Flicker Noise Current Source Parallel with MOSFET**
- **Fig. 5. Flicker Noise Voltage Source in MOSFET Gate**

In modern IC design, an active filter with a capacitor op-amp introduces too much noise. Instead, an **inductor** is used for low-noise output, but it is very expensive due to geometric constraints that are significantly larger than those of transistors and the second-order effort required to couple with other inductors.

---

## Key Performance Metrics

### Noise Figure (NF)
A low-noise input device is required. Due to this constraint, one device should dominate NF; therefore, there are only a limited number of topologies to choose from. Noise figure helps determine the efficiency of the amplifier design. Generally, a lower NF value indicates better performance.

**Equ. 1. Noise-Parameter of Linear Noisy Two-Port**  
**Noise Factor / F**
\[
F = \frac{\mathrm{SNR}_{in}}{\mathrm{SNR}_{out}}
\]

Noise figure measures the degradation of the signal-to-noise ratio (SNR) caused by the LNA.

**Variables:**
- **Fmin:** Theoretical minimum noise when admittance matches  
- **Rn:** Sensitivity of the noise factor of the given device  
- **Ys:** Source admittance looking into the network  
- **Yopt:** Optimum source admittance  

---

### Gain
Gain is the amplification factor of the LNA's input signal. In analog systems, gain is usually measured in decibels:

\[
G_{dB} = 20 \log_{10}\left(\frac{V_{out}}{V_{in}}\right)
\]

The amount of amplification gain is usually a trade-off. High gain results in strong output signals; however, this could also introduce additional noise and distortion into the signal if not properly accounted for. The gain must be high enough to minimize mixer noise.

---

### Linearity
Linearity refers to the accuracy with which the amplifier preserves the input signal without distortion. LNA was designed to be as linear as possible at the signal input, except for code-division multiple access (CDMA) applications. CDMA relies on spread spectrum techniques, which are resistant to nonlinear distortion.

Linearity is measured by the **input-referred 3rd-order intercept point (IIP3)**, which generates the strength of third-order intermodulation distortion (IM3) when two nearby tones are input.

If two signals of different fundamental frequencies \(f_1\) and \(f_2\) are added, intermodulation products at \(2f_1 - f_2\) and \(2f_2 - f_1\) are generated. If IM3 is low, filtering becomes difficult due to overlap with fundamental frequencies.

---

### Figure of Merit (FoM)
Achieving low noise is trivial with increasing power consumption; therefore figure of merit (FoM) is employed to measure device performance.

**Equ. 2. Figure of Merit**
- **G:** Gain of device  
- **IIP3:** Input-Referred 3rd Order Intercept Point (measure linearity)  
- **F − 1:** Excess noise factor  
- **PDC:** DC power consumption  

---

### Input Matching
The LNA must match the input device to prevent reflections, per transmission-line theory.

---

### Stability
LNA interfaces with real-world elements; it must remain stable with any source impedance and all frequencies. Impedance matching is very important because, according to transmission line theory, reflections can corrupt the incoming signal. The standard of LNA load should be **50 Ω** to match the transmission line.

**Equ. 3. S11 or Input Return Loss**  
\(Z_{in}\) should equal \(R_0\), so no reflection.

**Stern Factor to measure stability:**

**Equ. 4. Stern Factor**  
If \(K > 1\) and \(|\Delta| < 1\), the amplifier is **unconditionally stable**. Stable means it will not oscillate.

---

### Bandwidth
The bandwidth must accommodate the full signal bandwidth. The LNA also requires good selectivity to reject interference from neighboring channels while amplifying the desired channel. Another bandwidth factor is the tuning range, the range over which the LNA can be adjusted to achieve the desired frequency.

---

### Power Consumption
The device should have minimum power consumption, but there is a trade-off between noise and linearity.

---

## Topology

### Common Base / Common Gate with Inductive Load
**Fig. 6. Common Base/Common Gate with Inductive Load**

**Equ. 5. Noise Factor**

**Pros:**
- Broadband input matches with \(1/g_m = 50\ \Omega\)  
- Good linearity because the source input  
- Good stability  
- Wideband  

**Cons:**
- NF is worse than CS  
- High power consumption because the input impedance requires a high bias  
- Small gain  

**Application:**
- Broadband receivers, transimpedance  
- UWB, instrumentation front ends where matching is required  
- Noise-canceling  

---

### Common Source / Common Emitter with Inductive Degeneration
**Fig. 7. Common Source/Common Emitter with Inductive degeneration**

**Equ. 6. NF of Common Source/Common**

This topology load is tuned at the band to match the input network.

**Pros:**
- Best NF  
- High gain at resonance caused by \(R_p\); the transistor is still loaded  
- Lower power compared to gain  
- Good selectivity by rejecting out-of-band and capable of being tuned  

**Cons:**
- Narrowband: bandwidth is limited for desired frequency  
- On-chip inductors  
- Sensitive to parasitics  

**Application:**
- WLAN, GPS, BLE, Sub-6 cellular bands  
- High sensitivity front ends with selectivity or tuning capability  

---

### Common Source with Cascode (L or Transformer Feedback)
**Fig. 8. Common Source with Cascode (L or xfmr feedback)**

**Equ. 7. Noise Figure**

This topology is similar to CS/CB but adds a cascode stage to increase gain and consumes more power.

**Pros:**
- Good NF  
- High gain  
- Good reverse isolation and stability  
- Input match inductive degeneration without using a resistor  
- Not sensitive to the local oscillator  

**Cons:**
- Narrowband  
- High amount of inductors  
- Headroom constraints because cascode  
- Highly dependent on inductors  

**Application:**
- Cellular, GNSS, ISM, WLAN  
- High-performance narrowband LNA  

---

### Additional Topologies
**Fig. 9. Noise Figure**

**Future addition:**  
There are other topologies, such as broadband topologies, including **noise-cancelling** and **reactance-cancelling** LNAs. There is also a way to design an LNA.

---

## Simulation Results
*(Add plots/tables/results here when available.)*

---

## Applications & Topologies
- Wireless communication (WiFi)  
- Satellite communication  
- Radar systems  

---

## Conclusion
As discussed, Low Noise Amplifier design is critical in any application due to its proximity to the noise floor. Without introducing additional noise, LNAs must amplify weak signals and are primarily responsible for a system’s overall sensitivity and robustness.

A LNA’s performance is determined by a combination of noise figure, gain, linearity, input matching, stability, bandwidth, and power. On one hand, the noise figure measures how well the LNA suppresses SNR. On the other hand, the LNA must also present sufficient gain to diminish the noise contribution of future blocks. Input matching is also principal in avoiding reflections and ensuring unconditional stability to prevent oscillations.

The topologies mentioned above address these various tradeoffs. For example, common-gate stages have higher noise figure and power but provide stability and matching whereas inductively degenerated common-source LNAs are narrowband and sensitive to parasitics but have low noise figure and high gain. LNA design is dependent on the application and the environment with which it operates.

---



---

## Works Cited
1. EE215C B. Razavi Win. 13 HO #2 49 Low-Noise Amplifiers Design Specs, *www.seas.ucla.edu/brweb/teaching/215C_W2013/LNAs.pdf*. Accessed 15 Feb. 2026.  
2. Choong-Yul Cha and Sang-Gug Lee, "A low power, high gain LNA topology," *ICMMT 2000. 2000 2nd International Conference on Microwave and Millimeter Wave Technology Proceedings (Cat. No.00EX364)*, Beijing, China, 2000, pp. 420–423, doi: 10.1109/ICMMT.2000.895710.  
3. "Low-Noise Amplifier Design," *HFIC Chapter 7*, *www.cambridge.org/us/files/8113/6698/2364/HFIC_chapter_7_low-noise_amplifier_design.pdf*. Accessed 15 Feb. 2026.
