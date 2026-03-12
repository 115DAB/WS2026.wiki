<p align="center">
  <strong>Group 6 Authors:</strong> Andy Gonzalez | Adam Amir | Ben Ha | Yash Bhagat
</p>

# I. Introduction
The Gilbert Cell is an active RF mixer that performs frequency translation, or mixing, by multiplying two input signals. In a Gilbert Cell mixer, an input RF signal is multiplied by a Local Oscillator, producing signals at the sum and difference frequencies. This allows the signal to be up-converted for transmission or down-converted for reception. The symmetrical double-balanced mixer architecture cancels out the Local Oscillator (LO) and Radio Frequency (RF) signals at the output, suppressing even-order frequencies and common-mode noise. The Gilbert Cell is the fundamental building block for virtually all modern communication systems, such as cell phones, Bluetooth, and Wi-Fi. 


# II. History
The Gilbert Cell Mixer originally comes from a circuit designed and patented by Howard Jones in 1963, which uses the same triple-stacked differential-pair topology. Barrie Gilbert independently produced an expanded design in 1967 while working for Tektronix, implementing a translinear design. Gilbert’s linearized design is more commonly used in multipliers rather than in RF mixers, where his design is shown in Figure 1 with diode-connected BJTs. However, his publication in the IEEE Journal on Solid-State Circuits became so well known for his mathematical analysis of the architecture that the circuit topology became universally known as the Gilbert Cell [1].

<p align="center">
  <img src="https://github.com/user-attachments/assets/5e0c99b8-44e3-4d1d-803a-bcddc97b3b48" width="280" alt="gilbert_multiplier">
  <br>
  <em>Figure 1: Original Four-Quadrant Multiplier Design by Barrie Gilbert [2]</em>
</p>


# III. Circuit Architecture
The Gilbert Cell Mixer architecture consists of three vertically stacked stages: the transconductance stage, the switching stage, and the intermediate frequency stage, as shown in Figure 2. The transconductance stage converts input voltage signals into current signals for the switching stage. The switching stage is then driven by an LO signal to produce a reversed-polarity RF signal at the LO frequency [3]. The output is then taken at the intermediate frequency (IF) stage differentially, also known as the load stage.

<p align="center">
  <img src="https://github.com/user-attachments/assets/88067fad-9bcb-4b9a-8135-56205276e49f" width="300" alt="double_balanced_gilbert_cell">
  <br>
  <em>Figure 2: Architecture of a Conventional Double Balanced Gilbert Cell Mixer [3] </em>
</p>

## A. Transconductance Stage
The transconductance stage serves as the differential bias current for the switching stage. To vary the bias currents with respect to each other, the transconductance stage consists of its own differential pair controlled by the RF input signal. As seen in Figure 3a and Figure 3b, the currents are balanced with respect to the tail current based on the input voltage difference. This current imbalance is what leads to a differential gain, and without this stage, no modulated signal would be processed.

<p align="center">
  <img src="https://github.com/user-attachments/assets/0dcfe482-0763-4a0e-8dfb-2542f7a58a22" width="500" alt="diff_pair_transfer_characteristics">
  <br>
  <em>Figure 3: (a) Differential Pair Schematic (b) Current Transfer Characteristics [4]
</em>
</p>

## B. Switching Stage
The switching stage consists of two cross-connected differential pairs, which allow either an inverting or a non-inverting output relative to the input. This four-transistor stage is driven by the LO and is where the signal multiplication between the LO and RF occurs. If both pairs were to be biased with equal currents, assuming matched transistors, the differential output voltage would be zero. However, a difference in bias currents leads to a differential gain, allowing for a conversion gain proportional to the current difference. Additionally, the phase reversal occurs when the LO signal polarity flips due to the cross connection, allowing for the inverting and non-inverting outputs. Due to this cross-coupled connection, the LO signal itself appears as a common-mode signal that would be ideally removed at the differential output, providing a high LO-IF isolation [5]. This mixing can be seen in Figure 4, where input A represents the RF signal, input B represents the LO signal, and the output signal is taken differentially.

<p align="center">
  <img src="https://github.com/user-attachments/assets/7733011f-6944-4133-b493-4753c0419fa5" width="400" alt="gilbert_cell_waveforms">
  <br>
  <em>Figure 4: Input and output waveforms for the Gilbert Cell Mixer [6]
</em>
</p>

## C. Intermediate Frequency / Load Stage
The final stage of the Gilbert Cell is the load stage, whose primary function is to convert the differential currents back into a differential output voltage. The conversion occurs with the load resistors, although the use of passive loads leads to higher conversion losses and noise figures compared to active loads [7]. As mentioned previously, any common-mode noise or LO signal that ‘leaks’ through the switching stage will be rejected due to the differential output. 


# IV. Design Limitations & Trade-offs

## A. Voltage Headroom
The conventional Gilbert Cell topology requires the vertical stacking of the transconductance stage, the switching quad, and the load stage between the supply rails. This architecture has a serious limitation on the voltage headroom, especially in the modern deep submicron technologies of the 1.2V or 1.8V supply voltages [8]. This "stacking" constraint often leads to a trade-off between the linearity and the conversion gain. A typical active mixer topology can be seen in Figure 5.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d13be69a-c916-498a-858c-4525008edf35" width="400" alt="Stacked">
  <br>
  <em>Figure 5: A typical switching active mixer with a noise source shown at the transconductor input (Standard Stacked) [9]
</em>
</p>

In order to overcome this, a folded Gilbert Cell topology is often used, which can be seen in Figure 6. This architecture isolates the DC bias path of the transconductance and switching stage, which enables the RF stage to be biased with high current for linearity while the switching stage is biased with less current for headroom conservation [8].

<p align="center">
  <img src="https://github.com/user-attachments/assets/9e1aa571-f06b-41dd-b309-d10532b83be1" width="400" alt="Folded">
  <br>
  <em>Figure 6: Baseband Folded Gilbert-Cell Mixer [8]
</em>
</p>

## B. Flicker Noise
In Direct Conversion Receivers (DCR), the RF signal is directly mixed to baseband, which makes the system very sensitive to flicker (1/f) noise produced by the active mixing devices [9]. In a Gilbert Cell, this noise is mainly contributed by the switching quad through two mechanisms: the "direct mechanism", in which low-frequency noise modulates the zero-crossing instants of the LO waveform, and the "indirect mechanism", which is caused by the charging and discharging of parasitic tail capacitance [9]. The switching voltage and output currents can be seen in Figure 7a and Figure 7b.

<p align="center">
  <img src="https://github.com/user-attachments/assets/b2b436a7-f67a-4828-90b3-b9f929e6da6a" width="300" alt="Switch">
  <br>
  <em>Figure 7: (a) Switch input voltage and (b) Mixer output current decomposed into Noiseless response and pulse of noise indicates the Direct Flicker Noise Mechanism [9]
</em>
</p>

To overcome this, designs commonly use PMOS transistors for the switching stage in a folded topology. The PMOS devices have less native flicker noise than NMOS, and the folded structure enables biasing the device at currents close to zero, which greatly suppresses 1/f noise contribution [8]. The resulting waveforms of the voltage and currents can be seen in Figures 8a, 8b, and 8c.

<p align="center">
  <img src="https://github.com/user-attachments/assets/cda92f66-1fe8-4c9e-a066-2654e1759ea8" width="300" alt="Cap">
  <br>
  <em>Figure 8: Waveforms resulting from a square-wave LO: (a) voltage at tail, (b) capacitance current, and (c) output current, indicates Indirect Flicker Noise Mechanism [9]
</em>
</p>

## C. Transistor Mismatch
While the symmetric nature of the double-balanced Gilbert Cell has the ideal characteristic of suppressing even-order distortion and common-mode noise, physical device imperfections limit this performance. Mismatches in the threshold voltage (Vth) or physical dimensions (W/L) of the switching transistors cause an equivalent input DC offset voltage [9]. This offset effectively unbalances the mixer, and low-frequency flicker noise from the transconductance stage, which should ideally be upconverted to the LO frequency, is allowed to "leak" directly to the baseband output [1]. This leakage may result in the Signal-to-Noise Ratio (SNR) degradation in Zero-IF systems, and this is why careful layout matching is required, and often folded topologies must be used, to reduce the switch bias currents [8].

# V. Key Performance Metrics
## A. Conversion Gain
Conversion gain is the ratio of the desired Intermediate Frequency (IF) output amplitude to the RF input amplitude. Instead of having conversion loss like passive mixers, the Gilbert cell is an active mixer, typically providing gain. For the basic BJT Gilbert Cell, the voltage conversion gain is given by equation 1.

<p align="center"> $$A_v = \frac{2}{\pi} g_m R_L \hspace{3cm} (1)$$ </p>

Where $A_v$ is the conversion gain, $g_m$ is the transconductance, and $R_L$ is the load resistance. Higher gain reduces the noise of the next stages, but can limit linearity [10].

## B. Linearity
The linearity of the Gilbert Cell is mainly defined by the 1dB compression point. The 1dB Compression Point is the input power level where the output power level drops 1dB. Signals that exceed this level are subject to clipping, causing severe distortion. This metric defines how much headroom the mixer has [11].

## C. Noise Figure
The Noise Figure is defined as the degradation of the signal-to-noise ratio (SNR) from the input to the output, given in equation 2. 
<p align="center"> $$NF = \frac{SNR_{in}}{SNR_{out}} \hspace{3cm} (2)$$ </p>

Where $SNR_{IN}$ is the input SNR, and $SNR_{OUT}$ is the output SNR. The Double-Side Band (DSB) Noise Figure includes noise from the signal band and the image band. The Single-Side Band (SSB) Noise Figure filters out the image band noise. This results in an NF that is slightly higher than the DSB Noise Figure. For this reason, the DSB NF is commonly cited in datasheets because it appears lower, making the mixer look more effective. Switching the quad transistor also generates noise, called the Flicker Noise. Taking this noise into account is critical in Direct Conversion Receivers and CMOS implementations [5].

## D. Power Consumption vs. Headroom
The Gilbert Cell stacks three layers of active devices: The current source, the RF pair, and the switching quad. This feeds into a subsequent load. Maintaining high linearity usually conflicts with modern low-power and voltage requirements [9].

# VI. Modern Applications
The design trade-offs and performance metrics of Gilbert Cell mixers ultimately shape how they are implemented in practical RF systems. These characteristics make the topology particularly well-suited for several modern communication architectures.

## A. Direct Conversion Receivers
Direct conversion receivers (zero-IF receivers) are widely used because they remove the need for intermediate frequency stages and the bulky image-rejection and IF filters required in heterodyne architectures. The function of a zero-IF receiver is that the RF signal is mixed directly down to baseband, placing an immense burden on the mixer used. For a DCR to properly recover the initial signal, it must perform adequate I/Q demodulation. A topology that includes a single mixer would cause spectral folding in which the upper and lower sidebands overlap and collapse on top of each other. A double-balanced Gilbert Cell Mixer is often used for its fully differential property, allowing for phase information to be protected from distortion and orthogonal projections for I and Q signal components. A full implementation of this cell with low flicker noise is shown in Figure 9. However, using a Gilbert Cell for DCR comes with its own hurdles. Namely, LO leakage from the Gilbert Cell that reflects off the antenna and back into the mixer creates an unwanted DC offset. In addition, a working DCR requires that the two Gilbert Cells be perfectly identical, risking a warping of data if this isn’t the case. 
<p align="center">
  <br>
<img width="385" height="330" alt="Screenshot 2026-02-15 233745" src="https://github.com/user-attachments/assets/9daf2420-3051-41d6-9132-a3eeb0a6ddac" />
<br>
  <em>Figure 9: A proposed design for the implementation of a Gilbert Cell Mixer that limits the effect of low flicker noise on SNR for a direct conversion receiver [12].
</em>
</p>

## B. Variable Gain Amplifiers
VGA’s are employed in many analog and RF applications to maximize overall system dynamic range. Without gain control, extreme signals are either buried in noise or driven into compression. VGAs allow the system to adapt dynamically, maintaining optimal signal level throughout the system. Typical VGA design goals include a constant bandwidth across a wide gain range, linear dB gain control, low NF, low distortion, and low power consumption [13]. Multiplier-based VGAs’ signals are multiplied by a control voltage, providing smooth gain variation. For this implementation, Gilbert cells are especially attractive as they inherently provide differential operation and four-quadrant multiplication. 

## C. Software Defined Radio
New research proposes the use of Gilbert Mixers as a reconfigurable block used in making software-defined radios, as seen in Figure 10. This use is characterized by its ability to provide wideband performance and a high level of integration, aspects that are essential for modern communication systems. For SDR systems, a single mixer operating within a wideband would be able to convert multiple RF signals to a single IF signal, reducing cost and design complexity. While there are currently no industrial standards defined for SDR’s, their mixers require them to be able to maintain high image rejection ratios, low noise figure, and provide linear operation while maintaining stability [14]. Gilbert mixers are commonly used in SDR’s receiver architecture as they provide high bandwidth and wideband performance without degradation in the performance parameters. 

<p align="center">
  <br>
<img width="529" height="448" alt="Screenshot 2026-02-15 220453" src="https://github.com/user-attachments/assets/1d57078c-4f69-4444-abb3-fb31026c7d9d" />
<br>
  <em>Figure 10: A proposed design for a reconfigurable Gilbert Mixer for SDR’s. The mixer is merged with an LNA employing gm-boosting and current bleeding techniques, allowing the design to attain high CG, low noise figure, and low power consumption [15].
</em>
</p>


# VII. Conclusion
The Gilbert Cell Mixer is still the foundation of the contemporary RF integrated circuit design. With its two-sided architecture, it provides better port-port isolation and even-order distortion suppression than many other topologies. While the move to deep submicron technologies in the manufacturing of these chips has presented some challenging issues in terms of restricted headroom for voltage and susceptibility to flicker noise in Direct Conversion Receivers, the topology has proven to be very adaptable. The folded Gilbert Cell and the strategic utilization of PMOS switching pairs are innovations that can be used to address these limitations and balance the gain, linearity, and noise performance trade-offs. With wireless standards ever moving towards software-defined and wideband systems, the Gilbert Cell can combine high integration with strong performance, which will make it a key building block in the next generation of communication architecture.


### Word Count: 1967

# References
[1] P. T. de Boer, "Gilbert Cell Mixers," PA3FWM’s Technical Notes, May 2023. [Online]. Available:[ https://pa3fwm.nl/technotes/tn34-gilbert-cell-mixer.html](https://pa3fwm.nl/technotes/tn34-gilbert-cell-mixer.html).

[2] B. Gilbert, "A precise four-quadrant multiplier with subnanosecond response," IEEE J. Solid-State Circuits, vol. 3, no. 4, pp. 365–373, Dec. 1968, doi: 10.1109/JSSC.1968.1049924.

[3] G. Piccinni, G. Avitabile, G. Coviello, and C. Talarico, "Gilbert cell mixer design based on a novel systematic approach for nanoscale technologies," in 2017 IEEE 18th Wireless and Microwave Technology Conference (WAMICON), Cocoa Beach, FL, USA, 2017, pp. 1–4, doi: 10.1109/WAMICON.2017.7930249.

[4] H. Ghasemian, S. Karami, E. Abiri, and M. Taherzadeh-Sani, "Design of a Low Power Analog and Multi-shaped Fully Programmable Twin-Cell Membership Function Generator Circuit in 65 nm CMOS Technology," Circuits, Syst., Signal Process., vol. 40, pp. 2–21, 2021, doi: 10.1007/s00034-020-01463-1.

[5] B. Patel and A. Mankad, "Design of Gilbert Cell Mixer Using CMOS Technology," Int. J. Adv. Manag. Technol. Eng. Sci., vol. 8, no. 4, pp. 633–638, Apr. 2018.

[6] K. Fedick and C. Christoffersen, "Effect of Wavelet Selection on Periodic Steady-State Analysis," IEEE Access, vol. 8, pp. 63319–63328, 2020, doi: 10.1109/ACCESS.2020.2983736.

[7] J. P. Silver, "Gilbert Cell Mixer Design Tutorial," RFIC.co.uk, pp. 1–20. [Online]. Available:[ https://picture.iczhiku.com/resource/eetop/sHIgZwqrAFezaBvC.pdf](https://picture.iczhiku.com/resource/eetop/sHIgZwqrAFezaBvC.pdf).

[8] S. Samadhiya and R. Khatri, "Design and Analysis of Low-power, Low voltage 3.5-10GHz Folded Gilbert cell Mixer for UWB Application," in 2011 International Conference on Multimedia, Signal Processing and Communication Technologies, 2011, pp. 204–207.

[9] H. Darabi and A. A. Abidi, "Noise in RF-CMOS Mixers: A Simple Physical Model," IEEE J. Solid-State Circuits, vol. 35, no. 1, pp. 15–25, Jan. 2000, doi: 10.1109/4.818916.

[10] "The Importance of Input Linearity for Optimizing RF Receiver Designs," Qorvo Design Hub Blog, Oct. 2018. [Online]. Available:[ https://www.qorvo.com/design-hub/blog/the-importance-of-input-linearity-for-optimizing-rf-receiver-designs](https://www.qorvo.com/design-hub/blog/the-importance-of-input-linearity-for-optimizing-rf-receiver-designs)

[11] "IP3 and Intermodulation Guide," Analog Devices Technical Articles, n.d. [Online]. Available:[ https://www.analog.com/en/resources/technical-articles/ip3-and-intermodulation-guide.html](https://www.analog.com/en/resources/technical-articles/ip3-and-intermodulation-guide.html)

[12] M. Abdelghany, A. I. A. Galal, R. K. Pokharel, H. Kanaya, and K. Yoshida, "A low flicker noise direct conversion receiver for the IEEE 802.11a wireless LAN standard," in APMC 2009 - Asia Pacific Microwave Conference 2009, 2009, pp. 1647–1650, doi: 10.1109/APMC.2009.5384336.

[13] S. Palermo, "Lecture 25: Variable Gain Amplifiers (VGAs)," ECEN 474: Analog VLSI Circuit Design, Texas A&M University, Fall 2010.

[14] S. Mehta, X. J. Li, and M. Donelli, "Design and Analysis of a Reconfigurable Gilbert Mixer for Software-Defined Radios," Sensors (Basel), vol. 21, no. 8, p. 2711, Apr. 2021, doi: 10.3390/s21082711.

[15] C. Poole, "Lecture 17: Microwave Mixers," Microwave Electronics, Dept. of Electronic Engineering, Univ. of Nottingham, 2016. [Online]. Available:[ https://www.clivepoole.com/wp-content/uploads/2016/07/Lecture-17-Microwave-Mixers.pdf](https://www.clivepoole.com/wp-content/uploads/2016/07/Lecture-17-Microwave-Mixers.pdf)
