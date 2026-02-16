# Low Noise Amplifiers (LNAs)

## Introduction
An LNA (low-noise amplifier) is an electronic amplification device designed to amplify weak signals without introducing significant additional noise. Low-noise amplifiers are used in a wide range of systems, including radio-frequency circuits, wireless communication systems, and radar and satellite communication systems.

Most low-noise amplifiers are designed for weak signals just above the system noise floor. As a result, the component's design and topology can significantly affect the system's overall functionality. Three common performance metrics of an LNA are its **Noise Figure**, **Gain**, and **Linearity**. The most difficult part of designing an LNA is balancing these circuit properties against **power** and **stability**, along with other LNA design goals.

---

## Background

### Transmission Theory
Every wire behaves like a transmission line if the frequency or the dimensions are high enough. A simple wire needs to be modeled with an inductor and a capacitor if lossless. Realistically, it is usually modeled with an inductor, a capacitor, and a resistor.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d3f6bc63-a37a-4405-8bac-c8b94f16f8eb" width="471" />
</p>
<p align="center"><b>Fig. 1.</b> Transmission Line equivalence</p>

In radio-frequency (RF) engineering, **scattering parameters (S-parameters)** are used to characterize a system's efficiency.

<p align="center">
  <img src="https://github.com/user-attachments/assets/cc842cd7-6634-4a41-8b67-5327309a26d9" width="609" />
</p>
<p align="center"><b>Fig. 2.</b> Scattering Parameters Matrix Meaning</p>

Noise in the circuit usually stems from the resistor and the transistor. Resistor noise is modeled as **thermal noise**, and the transistor is modeled using either **thermal** or **flicker noise**.

Thermal noise induces random carrier motion, whereas flicker noise arises from charge-trapping material defects.

<p align="center">
  <img src="https://github.com/user-attachments/assets/3e768313-a393-4aa2-b925-9f3e10893260" width="584" />
</p>
<p align="center"><b>Fig. 3.</b> Thermal Noise of Resistor</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/be3243af-81ed-4b79-9f30-410d12aa5c6c" width="276" />
</p>
<p align="center"><b>Fig. 4.</b> Flicker Noise Current Source Parallel with MOSFET</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/13bddd6d-123d-48eb-a5b0-bd192cbe07eb" width="301" />
</p>
<p align="center"><b>Fig. 5.</b> Flicker Noise Voltage Source in MOSFET Gate</p>

In modern IC design, an active filter with a capacitor op-amp introduces too much noise. Instead, an **inductor** is used for low-noise output, but it is very expensive due to geometric constraints that are significantly larger than those of transistors and the second-order effort required to couple with other inductors.

---

## Key Performance Metrics

### Noise Figure (NF)
A low-noise input device is required. Due to this constraint, one device should dominate NF; therefore, there are only a limited number of topologies to choose from. Noise figure helps determine the efficiency of the amplifier design. Generally, a lower NF value indicates better performance.

<p align="center">
  <img src="https://github.com/user-attachments/assets/6fb8745b-2442-4d94-87cc-e45bbee8c5aa" width="484" />
</p>
<p align="center"><b>Equ. 1.</b> Noise-Parameter of Linear Noisy Two-Port</p>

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

<p align="center">
  <img src="https://github.com/user-attachments/assets/2cf71277-bb5e-4e17-9cc9-da11c4338635" width="634" />
</p>
<p align="center"><b>Equ. 2.</b> Figure of Merit</p>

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

<p align="center">
  <img src="https://github.com/user-attachments/assets/bee71650-55de-4b11-90fd-82f091564622" width="303" />
</p>
<p align="center"><b>Equ. 3.</b> S11 or Input Return Loss</p>

\(Z_{in}\) should equal \(R_0\), so no reflection.

**Stern Factor to measure stability:**

<p align="center">
  <img src="https://github.com/user-attachments/assets/1dbc7fce-24cd-4774-a2c8-6a5c4eb7743e" width="957" />
</p>
<p align="center"><b>Equ. 4.</b> Stern Factor</p>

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
<p align="center">
  <img src="https://github.com/user-attachments/assets/377ed21d-74b0-45ed-996a-646e240d3fbf" width="602" />
</p>
<p align="center"><b>Fig. 6.</b> Common Base/Common Gate with Inductive Load</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/5329948b-3b5a-4c65-888d-479454d86425" width="577" />
</p>
<p align="center"><b>Equ. 5.</b> Noise Factor</p>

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
<p align="center">
  <img src="https://github.com/user-attachments/assets/1bd77f99-ad8a-43b0-8cc7-0d557e217aae" width="532" />
</p>
<p align="center"><b>Fig. 7.</b> Common Source/Common Emitter with Inductive degeneration</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/824a6a8e-70ea-4307-8604-2432f530dbb6" width="418" />
</p>
<p align="center"><b>Equ. 6.</b> NF of Common Source/Common</p>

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
<p align="center">
  <img src="https://github.com/user-attachments/assets/6a99056c-7ef7-455a-bffe-32ab6f84b7eb" width="506" />
</p>
<p align="center"><b>Fig. 8.</b> Common Source with Cascode (L or xfmr feedback)</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/86ae3b58-f397-4b8c-a8c3-f4ac92014122" width="506" />
</p>
<p align="center"><b>Equ. 7.</b> Noise Figure</p>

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
<p align="center">
  <img src="https://github.com/user-attachments/assets/4876d822-90dc-4b5a-933d-e56295152457" width="534" />
</p>
<p align="center"><b>Fig. 9.</b> Noise Figure</p>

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

## Works Cited
1. EE215C B. Razavi Win. 13 HO #2 49 Low-Noise Amplifiers Design Specs, *www.seas.ucla.edu/brweb/teaching/215C_W2013/LNAs.pdf*. Accessed 15 Feb. 2026.  
2. Choong-Yul Cha and Sang-Gug Lee, "A low power, high gain LNA topology," *ICMMT 2000. 2000 2nd International Conference on Microwave and Millimeter Wave Technology Proceedings (Cat. No.00EX364)*, Beijing, China, 2000, pp. 420–423, doi: 10.1109/ICMMT.2000.895710.  
3. "Low-Noise Amplifier Design," *HFIC Chapter 7*, *www.cambridge.org/us/files/8113/6698/2364/HFIC_chapter_7_low-noise_amplifier_design.pdf*. Accessed 15 Feb. 2026.
