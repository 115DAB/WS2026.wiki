# Butterworth Filter 

## **Abstract** 
$\quad$ This article provides a comprehensive overview of a widely used type of filter, the Butterworth filter, which is known for its near-flat, smooth passband response. The origin of the Butterworth filter will be discussed in the article, followed by the mathematical foundation, applications, and design trade-offs. 

## **Introduction** 
$\quad$ Filters are an essential part of electronic circuits, serving as the fundamental mechanism for controlling the frequency spectrum of a signal. Whenever a signal is measured, converted, or processed, a filter is used to eliminate the undesired part of the signal. In theory, an ideal filter would be a rect function in the frequency domain, passing signals perfectly up to a cutoff point and rejecting everything beyond it. However, in real life, such harsh transitions do not exist. Instead, people have to design filters with soft “roll-offs,” where compromises, such as the steepness of the roll-off versus the consistency of the passband gain, have to be made.  

$\quad$ The Butterworth filter is a type of filter optimized for performance in the passband. The concept originates from Stephen Butterworth’s article in October 1930, “On the Theory of Filter Amplifiers” [1]. At the time, most filters were designed based on the “image-parameter” theory, which often struggled with variations in sensitivity across passband frequencies. Butterworth’s new filter design aimed to address this issue by offering a “uniform sensitivity” for the passband frequencies. He achieved this by deriving a magnitude response that is “maximally flat”. Consequently, the filter exhibits no ripples and maintains a smooth, monotonic roll-off into the stopband. For its implementation, Butterworth proposed cascading simple resonant circuits separated by vacuum tube amplifiers.

$\quad$ In the past few decades, the implementation of the Butterworth filter has evolved from vacuum tube amplifiers to solid-state electronics and digital computing [4], [5]. In modern electronics, the response that characterizes the Butterworth filter is usually realized using active filter topologies, such as the Sallen-Key topology [5]. The biggest advantage of the Sallen-Key topology is the lack of inductors, which are naturally bulky and expensive. As a result, the Sallen-Key topology can implement the Butterworth response while keeping the IC as miniature as possible. Furthermore, the transition to the digital era has seen the Butterworth filter adapted into the discrete z-domain. In digital signal processing (DSP), the Butterworth serves as an important role as it does in analog signal processing [4].


## **Mathematical Foundation**

$\quad$ Consider a linear active two-port double-terminated network. This allows us to define the transducer function, which describes how efficiently power is transferred from a source to a load through the network (filter). Maximum power transfer from a source to a load occurs when the source and load resistors are equal [7]. Recalling Ohm's Law and the equation for power, we may write 

$$
I = \frac{V_s}{R_S + R_L} \quad \text{(Eq. 1)}
$$

$$
P_{\max} = I \cdot V_L = \left(\frac{V_s}{R_S + R_L}\right)^2 R_L
= \frac{V_s^2}{4R_S} \quad \text{(Eq. 2)}
$$

$$
P_L = \frac{|V_L|^2}{R_L}\quad \text{(Eq. 3)}
$$

where $$P_{\max}$$ is the maximum transfer with $$R_L$$ and $$R_S$$ as the load and source resistors, respectively. The source and output port voltages $$V_S$$ and $$V_L$$, together with their corresponding currents, characterize the efficiency of power transfer through the network. The efficiency is captured by the transducer function, defined in terms of the ratio between the maximum available source power and the power delivered to the load [7]. This allows us to say 


$$
\frac{P_{\max}}{P_L}
= \left( \frac{1}{2} \sqrt{\frac{R_L}{R_S}} \, \frac{V_S}{V_L} \right)^2 \quad \text{(Eq. 4)}
$$

$$
H(s) = \frac{1}{2} \sqrt{\frac{R_L}{R_S}} \, \frac{V_S}{V_L} \quad \text{(Eq. 5)}
$$


where $H(s)$ is the transducer function. We now see a class of filters whose frequency response satisfies the attenuation requirements while remaining physically realizable as passive reactance networks. In lossless reciprocal networks, we can express the magnitude of $$H(s)$$ as 

$$
|H(s)|^2 = {1 + K(s)K(-s)} \quad \text{(Eq. 6)}
$$

where $$K(s)$$ is a real rational function that completely determines the filter's attenuation behavior [6]. To obtain a response that is maximally flat in the passband and monotonically decreasing with frequency, we choose 

$$
K(s)^2 = C_n s^{2n} \quad \text{(Eq. 7)}
$$

where $C_n$ is a constant that depends on the order $$n$$ of the system and $$s$$ is the Laplace variable. Butterworth filters are initially examined in a normalized form to facilitate analysis. Normalization is the process of temporarily setting the cutoff frequency and impedance level to 1 so we can focus only on the shape of the response and the pole locations. For the normalized Butterworth filter, we choose 

$$
K(s) = \pm s^n \quad \text{(Eq. 8)}
$$ 

The integer $$n$$ is the filter order. It tells us how many poles there are and how steeply the filter rolls after the cutoff frequency. In other words, as $$n$$ increases, the transition from passband to stop band becomes sharper. Substituting the normalized $$K(s)$$ into the transducer-power relation, we obtain 

$$
H(s)H(-s) = 1 + K(s)K(-s) = 1 + (\pm s^n)(\pm (-s)^n) = 1 + (-1)^n s^{2n} \quad \text{(Eq. 9)}
$$

The poles occur when the aforementioned equation equals zero [6], but before that, we must recognize the following identity 

$$
-(-1)^n = e^{j(\pi + 2\pi k)}, \quad k \in \mathbb{Z} \quad \text{(Eq. 10)}
$$

This suggests that the poles lie on a unit circle centered at the origin. This pattern is the defining geometric feature of normalized Butterworth filters [6]. Combining the previous steps yields the complete set of roots. As an example, we will do so for $$n$$ = 3. To ensure stability, we retain only those roots $$s_k$$ whose real parts are negative, meaning they lie in the left half-plane.


$$
s_k = e^{j\frac{\pi(2k + n - 1)}{2n}},
\quad k = 1,2,\dots,n  \quad \text{(Eq. 11)}
$$

$$
s_1 = -1,\qquad s_{2,3} = -\frac{1}{2} \pm j\frac{\sqrt{3}}{2} \quad \text{(Eq. 12)}
$$

The complete pair gives 

$$
H_3(s) = {s^3 + 2s^2 + 2s + 1} \quad \text{(Eq. 13)}
$$

where $$H_3(s)$$ is the 3rd-order Butterworth polynomial. This polynomial form is what is ultimately used to analyze the frequency response, scale to a real cutoff frequency, and realize the filter with RC or LC ladder circuits [6]. This leads to the attenuation function

$$
\alpha(\omega) = 10 \cdot \log_{10}\left(1 + \left(\frac{\omega}{\omega_0}\right)^{2n}\right) \quad \text{(Eq. 14)}
$$

where $\omega$ is the angular frequency of the input signal at which we are evaluating the attenuation and $\omega_0$ is the cutoff angular frequency of the Butterworth filter. The attenuation function describes how much a signal is suppressed in magnitude (in dB) as a function of angular frequency in an n-th order Butterworth filter. This focuses on how much the signal’s energy is reduced at different frequencies, since that is usually what engineering specifications are most concerned with. The passband attenuation $$\alpha(\omega_p)$$ is the maximum allowed loss (in dB) inside the passband. It describes how much the signal is allowed to drop before the cutoff frequency. The stop band attenuation $$\alpha(\omega_s)$$ is the minimum required loss (in dB) in the stop band. It is measured at the stop band edge frequency $$\omega_s$$. Before they can be used in the Butterworth magnitude equation, they need to be converted from dB into linear  form [6]. This is achieved through 

$$
K_p = \sqrt{10^{\alpha_p/10} - 1} \quad \text{(Eq. 15)}
$$

$$
K_s = \sqrt{10^{\alpha_s/10} - 1} \quad \text{(Eq. 16)}
$$ 

where $K_p$ is the passband parameter and $K_s$ is the stopband parameter. Expressing the design constraints in terms of $$K_p$$ and $$K_s$$ makes it possible to solve directly for the minimum filter order: 

$$
n \ge
\frac{\log_{10}(K_s/K_p)}
{\log_{10}(\omega_s/\omega_p)} \quad \text{(Eq. 17)}
$$

## **Design Trade-offs**
$\quad$ The Butterworth filter is widely known for its maximally flat passband, meaning minimal attenuation and equal sensitivity for all signals within the designed frequency range. As discussed in the Applications section, this characteristic is essential for systems prioritizing signal purity. However, trade-offs to consider are roll-off sharpness, time-domain distortion, and circuit complexity. These trade-offs will be used to compare against other standard filters: Chebyshev, Elliptic, and Bessel.

### **vs. Chebyshev and Elliptic**
<p align="center">
  <img width="600" height="422" alt="image" src="<img width="588" height="413" alt="image" src="https://github.com/user-attachments/assets/54241939-98fb-41ba-be7b-af2409971f07" />" />
  <br>
  <em> Figure 1. Butterworth vs. Chebyshev frequency response roll-off.
</p>

The primary trade-off between the Butterworth and Chebyshev, Elliptic filters is the steepness of the roll-off. Chebyshev filters achieve a much steeper roll-off than a Butterworth filter of the same order. However, because the poles of a Chebyshev filter are closer to the imaginary axis, it exhibits a higher Q-factor, introducing ripples in the passband that the Butterworth filter excels in attenuating as can be seen in Figure 1 above. For similar reasons, Elliptic filters introduce ripples in the passband and stopband that the Butterworth filter is better at damping. As such, the Butterworth filter is at a disadvantage in applications requiring a sharp cutoff.

### **vs. Bessel**
<p align="center">
  <img width="626" height="243" alt="image" src="https://github.com/user-attachments/assets/ab4fe1c4-4132-4911-b7bb-a4e5234c1f6b" />
  <br>
  <em> Figure 2. Butterworth vs. Bessel output waveform for a square wave input.
</p>

The primary trade-off between the Butterworth and Bessel filters is the time-domain fidelity. Bessel filters are designed to have a maximally flat group delay. This means that all frequency components of a signal are delayed by the same amount, preserving the shape of non-sinusoidal waveforms (eg. square waves, pulses) as can be seen in Figure 2 above. However, keeping the step response linear results in a slower, more gradual roll-off, whereas the Butterworth filter has a faster roll-off. As such, the Butterworth filter is at a disadvantage in applications requiring a smooth step response.

$\quad$ Lastly, a major limitation of the Butterworth topology is its inefficiency in terms of component count. To attenuate a certain frequency, a Chebyshev filter might require a 4th-order circuit, whereas to attenuate the same frequency, a Butterworth filter might require a 6th or 8th-order circuit. This higher order translates to increased circuit complexity, higher power consumption, and a larger physical footprint. As such, the Butterworth filter is at a disadvantage in applications requiring a higher space and power efficiency.

$\quad$ By deriving a transfer function that eliminates passband ripple, Stephen Butterworth provided a solution that bridges the gap between signal fidelity and noise rejection. While it does not offer the aggressive stopband of Chebyshev or Elliptic filters, nor the ideal phase linearity of Bessel filters, the Butterworth design represents an optimal compromise for a wide variety of general-purpose applications.

## **Applications**
The Butterworth filter is widely used in signal processing and electrical engineering applications where a smooth and maximally flat frequency response is desired. Unlike filters that prioritize sharp cutoff characteristics, the Butterworth filter is designed to have no ripples in the passband and a monotonic response from zero frequency up to the cutoff frequency. This makes it especially suitable for applications where signal integrity and amplitude preservation are more important than aggressive attenuation beyond the cutoff.

$\quad$ One of the most common applications of the Butterworth filter is in audio signal processing. Because of its flat passband response, the Butterworth filter introduces minimal amplitude distortion to audio signals, preserving sound quality. It is frequently used in audio equalizers, crossover networks, and noise reduction systems where smooth frequency roll-off is preferred over abrupt transitions that could introduce audible artifacts.

$\quad$ In communications systems, Butterworth filters are employed for bandwidth limiting and noise suppression. They are often used as low-pass or band-pass filters to remove high-frequency noise while maintaining the integrity of the transmitted or received signal. The absence of passband ripple helps prevent amplitude distortion, which is critical in analog communication channels and certain modulation schemes.

$\quad$ Butterworth filters are also commonly used in instrumentation and data acquisition systems. Measurement devices such as oscilloscopes, biomedical sensors, and environmental monitoring equipment rely on Butterworth filters to remove unwanted high-frequency noise without distorting the measured signal. For example, in biomedical applications like ECG or EEG signal processing, preserving the true waveform shape is essential for accurate diagnosis, making the Butterworth filter a strong choice.

$\quad$ In control systems, Butterworth filters are often used to smooth sensor signals before they are fed into controllers. Noisy measurements can degrade system stability and performance, and a Butterworth filter provides effective noise reduction while maintaining a predictable phase response. Although it does introduce phase-shift, the smooth roll-off helps avoid sudden phase changes that could destabilize feedback loops.
Overall, the Butterworth filter is favored in applications where a balance between simplicity, smooth frequency response, and minimal signal distortion is required. Its versatility and predictable behavior make it a foundational filter type in analog and digital signal processing across many engineering disciplines.

 
## **Conclusion**

$\quad$ The Butterworth filter is still a useful tool in signal processing because of its maximally flat frequency response and predictable behavior in both analog and digital implementations. Its smooth passband characteristics make it useful in applications that require low amplitude distortion. Even though it lacks the sharp transitions of other filter types, this trade-off frequently results in greater stability and less ripple, both of which are desirable in several practical systems. The Butterworth design's continued use in modern electronics and communication technologies demonstrates its long-term relevance. As such, the Butterworth filter remains a dependable and widely recognized foundation for filter design.

## **References** 
[1] S. Butterworth, "On the Theory of Filter Amplifiers," *Exp. Wireless & Wireless Eng.*, vol. 7, pp. 536–541, Oct. 1930. [Online]. Available: [https://www.changpuak.ch/electronics/downloads/On_the_Theory_of_Filter_Amplifiers.pdf](https://www.changpuak.ch/electronics/downloads/On_the_Theory_of_Filter_Amplifiers.pdf)

[2] “Butterworth, Chebyshev & Bessel Filters: Characteristics, design, and applications,” Oct. 16, 2024. https://analogcircuitdesign.com/butterworth-and-chebyshev-filters/

[3] “Butterworth vs. Chebyshev vs. Bessel vs. Elliptic Filters,” RF Wireless World. https://www.rfwireless-world.com/terminology/butterworth-chebyshev-bessel-elliptic-filters

[4] S. W. Smith, *The Scientist and Engineer's Guide to Digital Signal Processing*, 2nd ed. San Diego, CA: California Technical Publishing, 1999. [Online]. Available: https://www.dspguide.com/ch20.htm

[5] Texas Instruments, "Analysis of the Sallen-Key Architecture," Application Report SLOA024B, Sep. 2002. [Online]. Available: https://www.ti.com/lit/an/sloa024b/sloa024b.pdf

[6] M. E. Van Valkenburg, Analog Dilter Design, New York, NY, USA: Holt, Rinehart and Winston, 1982.

[7] W. H. Hayt, J. E. Kemmerly, and S. M. Durbin, Engineering Circuit Analysis, 9th ed. New York, NY, USA: McGraw-Hill, 2019.