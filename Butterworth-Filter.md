# Butterworth Filter 

## **Abstract** 
$\quad$ This article provides a comprehensive overview of a widely used type of filter, the Butterworth filter, which is known for its near-flat, smooth passband response. The origin of the Butterworth filter will be discussed in this article, followed by the mathematical foundation, applications, and design trade-offs. The Butterworth design will be compared to other common filter types, such as Chebyshev, Ellipitic, and Bessel filters, to highlight the trade-offs between passband ripple, roll-off steepness, and time-domain fidelity, all of which influence filter selection in practical signal processing systems. 

## **Introduction** 
$\quad$ Filters are an essential part of electronic circuits, serving as the fundamental mechanism for controlling the frequency spectrum of a signal. Whenever a signal is measured, converted, or processed, a filter is used to eliminate the undesired part of the signal. In theory, an ideal filter would be a rect function in the frequency domain, passing signals perfectly up to a cutoff point and rejecting everything beyond it. However, in real life, such harsh transitions do not exist. Instead, people have to design filters with soft “roll-offs,” where compromises, such as the steepness of the roll-off versus the consistency of the passband gain, have to be made.    

$\quad$ The Butterworth filter is a type of filter optimized for performance in the passband. The concept originates from Stephen Butterworth’s article in October 1930, “On the Theory of Filter Amplifiers” [1]. At the time, most filters were designed based on the “image-parameter” theory, which often struggled with variations in sensitivity across passband frequencies. Butterworth’s new filter design aimed to address this issue by offering a “uniform sensitivity” for the passband frequencies. He achieved this by deriving a magnitude response that is “maximally flat”. Consequently, the filter exhibits no ripples and maintains a smooth, monotonic roll-off into the stopband. For its implementation, Butterworth proposed cascading simple resonant circuits, a concept that can be represented by the generic Butterworth low-pass ladder network shown below in Figure 1, separated by vacuum tube amplifiers. 

<p align="center">
  <img width="500" height="250" alt="GenericBWFilter" src="https://github.com/user-attachments/assets/abb3a7aa-44d7-49f5-9224-6ad6a9f2a9e0" />
  <br>
  <em> Figure 1. Generic two-port representation of a Butterworth low-pass filter 
</p>

$\quad$ In the past few decades, the implementation of the Butterworth filter has evolved from vacuum tube amplifiers to solid-state electronics and digital computing [4], [5]. In modern electronics, the response that characterizes the Butterworth filter is usually realized using active filter topologies, such as the Sallen-Key topology [5]. The biggest advantage of the Sallen-Key topology is the lack of inductors, which are naturally bulky and expensive. As a result, the Sallen-Key topology can implement the Butterworth response while keeping the IC as miniature as possible. Furthermore, the transition to the digital era has seen the Butterworth filter adapted into the discrete z-domain. In digital signal processing (DSP), the Butterworth serves as an important role as it does in analog signal processing [4].


## **Mathematical Foundation**

$\quad$ Consider a linear active two-port double-terminated network. The transducer function  describes how efficiently power is transferred from a source to a load through the network (filter). Maximum power transfer from a source to a load occurs when the source and load resistors are equal [7]. The maximum power transfer is given by Eq (1) with $$R_L$$ and $$R_S$$ as the load and source resistors, respectively.

$$
P_{\max} = I \cdot V_L = \left(\frac{V_s}{R_S + R_L}\right)^2 R_L
= \frac{V_s^2}{4R_S} \quad \text{(1)}
$$

The power delivered to the load can be expressed in terms of the load voltage $V_L$
 and $R_L$ as shown in Eq (2). 

$$
P_L = \frac{|V_L|^2}{R_L} \quad \text{(2)}
$$

The source and load voltages $$V_S$$ and $$V_L$$, together with their corresponding currents, characterize the efficiency of power transfer through the network [7]. The efficiency is captured by the transducer function, defined in terms of the ratio between Eq (1) and Eq (2), as shown in Eq (3). The transducer function can therefore be defined as Eq (4). 

$$
\frac{P_{\max}}{P_L}
= \left( \frac{1}{2} \sqrt{\frac{R_L}{R_S}} \, \frac{V_S}{V_L} \right)^2 \quad \text{(3)}
$$

$$
H(s) = \frac{1}{2} \sqrt{\frac{R_L}{R_S}} \, \frac{V_S}{V_L} \quad \text{(4)}
$$


A class of filters whose frequency response satisfies the attenuation requirements while remaining physically realizable as passive reactance networks is now considered. In lossless reciprocal networks, the magnitude of $$H(s)$$ can be expressed as shown in Eq (5). 

$$
|H(s)|^2 = H(s)H(-s) = {1 + K(s)K(-s)} \quad \text{(5)}
$$

$$K(s)$$ is a real rational function that completely determines the filter's attenuation behavior [6]. To obtain a response that is maximally flat in the passband and monotonically decreasing with frequency, we choose Eq (6). 

$$
K(s)^2 = C_n s^{2n} \quad \text{(6)}
$$

$C_n$ is a constant that depends on the order $$n$$ of the system and $$s$$ is the Laplace variable. Butterworth filters are typically analyzed in a normalized form to simplify analysis. Normalization refers to setting the cutoff frequency and impedance level to 1 so that the analysis depends only on the shape of the response and the pole locations. For the normalized Butterworth filter, we choose Eq (7).  

$$
K(s) = \pm s^n \quad \text{(7)}
$$ 

The integer $$n$$ represents the filter order, which determines the number of poles and how steeply the filter rolls after the cutoff frequency. In other words, as $$n$$ increases, the transition from passband to stop band becomes sharper. Substituting (7) into (5) yields (8). 

$$
H(s)H(-s) = 1 + K(s)K(-s) = 1 + (\pm s^n)(\pm (-s)^n) = 1 + (-1)^n s^{2n} \quad \text{(8)}
$$

The poles occur when Eq (8) is set to zero [6], but before that, the following identity must be recognized.

$$
-(-1)^n = e^{j(\pi + 2\pi k)}, \quad k \in \mathbb{Z} \quad 
$$

This identity suggests that the poles lie on a unit circle centered at the origin. This pattern is the defining geometric feature of normalized Butterworth filters [6]. Combining the previous steps yields the complete set of roots. As an example, we will do so for $$n$$ = 3. To ensure stability, we retain only those roots $$s_k$$ whose real parts are negative, meaning they lie in the left half-plane.


$$
s_k = e^{j\frac{\pi(2k + n - 1)}{2n}},
\quad k = 1,2,\dots,n  \quad 
$$

$$
s_1 = -1,\qquad s_{2,3} = -\frac{1}{2} \pm j\frac{\sqrt{3}}{2} \quad 
$$

The resulting third-order Butterworth polynomial is observed in Eq (9). 

$$
H_3(s) = {s^3 + 2s^2 + 2s + 1} \quad \text{(9)}
$$

This polynomial form is used to analyze the frequency response, scale to a real cutoff frequency, and realize the filter with RC or LC ladder circuits [6]. The attenuation function of an $n$-th order Butterworth filter is given by Eq (9). 

$$
\alpha(\omega) = 10 \cdot \log_{10}\left(1 + \left(\frac{\omega}{\omega_0}\right)^{2n}\right) \quad \text{(10)} 
$$

Here, $\omega$ denotes the angular frequency of the input signal at which we are evaluating the attenuation and $\omega_0$ is the cutoff angular frequency of the Butterworth filter. Eq (10) describes how much a signal is suppressed in magnitude (in dB) as a function of angular frequency in an n-th order Butterworth filter [6]. This focuses on how much the signal’s energy is reduced at different frequencies. 

The passband attenuation $$\alpha(\omega_p)$$ represents the maximum allowed loss (in dB) inside the passband. It describes how much the signal is allowed to drop before the cutoff frequency. Its linear form can be seen in Eq (11). 

$$
K_p = \sqrt{10^{\alpha_p/10} - 1} \quad \text{(11)} 
$$

The stop band attenuation $$\alpha(\omega_s)$$ is the minimum required loss (in dB) in the stop band. It is specified at the stop band edge frequency $$\omega_s$$. Its linear form can be seen in Eq (12). 

$$
K_s = \sqrt{10^{\alpha_s/10} - 1} \quad \text{(12)} 
$$ 

Eqs (11) and (12) denote the passband and stop band parameters, respectively. Expressing the design constraints as such allows the minimum filter order to be determined as shown in Eq (13). 

$$
n \ge
\frac{\log_{10}(K_s/K_p)}
{\log_{10}(\omega_s/\omega_p)} \quad \text{(13)} 
$$

## **Design Trade-offs**
$\quad$ The Butterworth filter is widely known for its maximally flat passband, meaning minimal attenuation and equal sensitivity for all signals within the designed frequency range. As discussed in the Applications section, this characteristic is essential for systems prioritizing signal purity. However, trade-offs to consider are roll-off sharpness, time-domain distortion, and circuit complexity. These trade-offs will be used to compare against other standard filters: Chebyshev, Elliptic, and Bessel.

### **vs. Chebyshev and Elliptic**
<p align="center">
  <img width="588" height="413" alt="image" src="https://github.com/user-attachments/assets/54241939-98fb-41ba-be7b-af2409971f07" />
  <br>
  <em> Figure 2. Butterworth vs. Chebyshev frequency response roll-off.
</p>

$\quad$ The primary trade-off between the Butterworth and Chebyshev, Elliptic filters is the steepness of the roll-off. Chebyshev filters achieve a much steeper roll-off than a Butterworth filter of the same order. However, because the poles of a Chebyshev filter are closer to the imaginary axis, it exhibits a higher Q-factor, introducing ripples in the passband that the Butterworth filter excels in attenuating as can be seen in Figure 2 above. For similar reasons, Elliptic filters introduce ripples in the passband and stopband that the Butterworth filter is better at damping. As such, the Butterworth filter is at a disadvantage in applications requiring a sharp cutoff.


### **vs. Bessel**
<p align="center">
  <img width="626" height="243" alt="image" src="https://github.com/user-attachments/assets/ab4fe1c4-4132-4911-b7bb-a4e5234c1f6b" />
  <br>
  <em> Figure 3. Butterworth vs. Bessel output waveform for a square wave input.
</p>

$\quad$ The primary trade-off between the Butterworth and Bessel filters is the time-domain fidelity. Bessel filters are designed to have a maximally flat group delay. This means that all frequency components of a signal are delayed by the same amount, preserving the shape of non-sinusoidal waveforms (eg. square waves, pulses) as can be seen in Figure 3 above. However, keeping the step response linear results in a slower, more gradual roll-off, whereas the Butterworth filter has a faster roll-off. As such, the Butterworth filter is at a disadvantage in applications requiring a smooth step response.

$\quad$ Lastly, a major limitation of the Butterworth topology is its inefficiency in terms of component count. To attenuate a certain frequency, a Chebyshev filter might require a 4th-order circuit, whereas to attenuate the same frequency, a Butterworth filter might require a 6th or 8th-order circuit. This higher order translates to increased circuit complexity, higher power consumption, and a larger physical footprint. As such, the Butterworth filter is at a disadvantage in applications requiring a higher space and power efficiency.

$\quad$ By deriving a transfer function that eliminates passband ripple, Stephen Butterworth provided a solution that bridges the gap between signal fidelity and noise rejection. While it does not offer the aggressive stopband of Chebyshev or Elliptic filters, nor the ideal phase linearity of Bessel filters, the Butterworth design represents an optimal compromise for a wide variety of general-purpose applications.

## **Applications**
$\quad$ The Butterworth filter is widely used in signal processing and electrical engineering applications where a smooth and maximally flat frequency response is desired. Unlike filters that prioritize sharp cutoff characteristics, the Butterworth filter is designed to have no ripples in the passband and a monotonic response from zero frequency up to the cutoff frequency. This makes it especially suitable for applications where signal integrity and amplitude preservation are more important than aggressive attenuation beyond the cutoff.

$\quad$ One of the most common applications of the Butterworth filter is in audio signal processing. Because of its flat passband response, the Butterworth filter introduces minimal amplitude distortion to audio signals, preserving sound quality. It is frequently used in audio equalizers, crossover networks, and noise reduction systems where smooth frequency roll-off is preferred over abrupt transitions that could introduce audible artifacts. Similarly, in communications systems, Butterworth filters are employed for bandwidth limiting and noise suppression. They are often used as low-pass or band-pass filters to remove high-frequency noise while maintaining the integrity of the transmitted or received signal. The absence of passband ripple helps prevent amplitude distortion, which is critical in analog communication channels and certain modulation schemes.

$\quad$ Beyond communications applications, Butterworth filters are also commonly used in instrumentation and data acquisition systems. Measurement devices such as oscilloscopes, biomedical sensors, and environmental monitoring equipment rely on Butterworth filters to remove unwanted high-frequency noise without distorting the measured signal. For example, in biomedical applications like ECG or EEG signal processing, preserving the true waveform shape is essential for accurate diagnosis, making the Butterworth filter a strong choice.They are also widely used in control systems to smooth sensor signals before they are fed into controllers. Noisy measurements can degrade system stability and performance, and a Butterworth filter provides effective noise reduction while maintaining a predictable phase response. Although it does introduce phase-shift, the smooth roll-off helps avoid sudden phase changes that could destabilize feedback loops. Overall, the Butterworth filter is favored in applications where a balance between simplicity, smooth frequency response, and minimal signal distortion is required. Its versatility and predictable behavior make it a foundational filter type in analog and digital signal processing across many engineering disciplines.

 
## **Conclusion**

$\quad$ The Butterworth filter is still a useful tool in signal processing because of its maximally flat frequency response and predictable behavior in both analog and digital implementations. Its smooth passband characteristics make it useful in applications that require low amplitude distortion. Other filter types provide advantages in specific areas, but they come with trade-offs. Chebyshev and Elliptic filters provide much steeper roll-off but at the expense of ripple in the passband or stopband, and Bessel filters preserve waveform shape through a maximally flat group delay but sacrifice roll-off sharpness. Even though the Butterworth filter lacks the sharp transitions of Chebyshev or Elliptic designs, as well as the time-domain fidelity of a Bessel filter, its balanced performance results in greater stability and minimal ripple. The Butterworth design's continued use in modern electronics and communication technologies proves its long term relevance. As such, the Butterworth filter remains a dependable and widely recognized foundation for filter design.

## **References** 
[1] S. Butterworth, "On the Theory of Filter Amplifiers," *Exp. Wireless & Wireless Eng.*, vol. 7, pp. 536–541, Oct. 1930. [Online]. Available: [https://www.changpuak.ch/electronics/downloads/On_the_Theory_of_Filter_Amplifiers.pdf](https://www.changpuak.ch/electronics/downloads/On_the_Theory_of_Filter_Amplifiers.pdf)

[2] “Butterworth, Chebyshev & Bessel Filters: Characteristics, design, and applications,” Oct. 16, 2024. https://analogcircuitdesign.com/butterworth-and-chebyshev-filters/

[3] “Butterworth vs. Chebyshev vs. Bessel vs. Elliptic Filters,” RF Wireless World. https://www.rfwireless-world.com/terminology/butterworth-chebyshev-bessel-elliptic-filters

[4] S. W. Smith, *The Scientist and Engineer's Guide to Digital Signal Processing*, 2nd ed. San Diego, CA: California Technical Publishing, 1999. [Online]. Available: https://www.dspguide.com/ch20.htm

[5] Texas Instruments, "Analysis of the Sallen-Key Architecture," Application Report SLOA024B, Sep. 2002. [Online]. Available: https://www.ti.com/lit/an/sloa024b/sloa024b.pdf

[6] M. E. Van Valkenburg, Analog Dilter Design, New York, NY, USA: Holt, Rinehart and Winston, 1982.

[7] W. H. Hayt, J. E. Kemmerly, and S. M. Durbin, Engineering Circuit Analysis, 9th ed. New York, NY, USA: McGraw-Hill, 2019.

# Digital Implementations of Butterworth Filters 
### A Group 3 Extension of Group 1's Article 'Butterworth Filters'

While analog Butterworth Filters are traditionally implemented using RLC circuits, modern applications require digital filter implementations to handle both speed and computational complexity. First, the analog filter specifications such as cutoff frequencies and ripple requirements are converted into the digital discrete time domain. Then, the poles and zeros are quantized and implemented using a series of registers, multipliers, and adders. The number of bits used for each digital hardware stage can then be carefully optimized to tradeoff between filter area, power and accuracy.

Butterworth Filters are a type of Infinite Impulse Response (IIR) filter. Because their impulse response continues indefinitely, a direct feedforward implementation cannot fully represent the filter response. Thus, feedback is required. By combining both present and past samples, IIR filters are able to achieve a steeper roll-off.

## Conversion from Analog to Digital

The first step in digitally implementing Butterworth Filters is to convert the analog poles and zeros of $H(s)$ into a digital $H(z)$ using one of two methods: Impulse Invariance or Bilinear Transformation. This converts the continuous time impulse response $h_c(t)$ into a discrete time $h[n]$ [1].

The Impulse Invariance Method is straightforward. $h(t)$ is sampled with period $T$ to produce $$h[n] = T h_c(nT).$$

This sampling process  produces many copies of the original impulse response. Although Butterworth Filters are not strictly bandlimited, if T is chosen small enough, aliased copies are far enough way to not introduce significant distortion.
<p align="center">
<img width="439" height="257" alt="image" src="https://github.com/user-attachments/assets/2d0d0bdd-52e2-409c-90bd-0328deef2651" /><br>
<em>Figure 1. Impulse Invariance Sampling Process</em>
</p>

In the Bilinear Transformation (BLT), the substitution $s = \frac{2}{T}\frac{z-1}{z+1}$ directly converts the analog filter response into digital [1]. The complex plane is mapped to itself, where poles and zeros in the LHP of the s-plane now fall within the unit circle $|z| = 1$ in the z-plane.  By evaluating with $s = j\Omega$ and $z = e^{j\omega}$,
$$j\Omega = \frac{2}{T}\frac{1 - e^{-jw}}{1+e^{-jw}}$$
which gives the mapping
$$\omega = 2\tan^{-1}\left(\frac{\Omega T}{2}\right).$$

<p align="center">
<img width="716" height="481" alt="image" src="https://github.com/user-attachments/assets/a3676e8f-6f1b-45cb-9a1b-8a8b99124555" /><br>
<em>Figure 2. Frequency Axis Warping of the Bilinear Transformation</em>
</p>

This method warps the frequency axis so an initial pre-warp of $\Omega = \frac{2}{T} \tan\left(\frac{\omega}{2}\right)$ must be applied to the Butterworth filter specs $\Omega_p$ and $\Omega_s$.

## Digital Architecture

After either of the two methods are applied to acquire $H(z)$, the most direct implementation is as a cascaded series of biquad sections $H(z) = H_1(z)H_2(z)H_3(z) ... H_k(z)$ where each section contains two poles and zeros $$H_i(z) = \frac{b_0 + b_1 z^{-1} + b_2 z^{-2}}{1+ a_1 z^{-1} + a_2 z^{-2}}$$

<p align="center">
<img width="447" height="238" alt="image" src="https://github.com/user-attachments/assets/affbd758-6a26-4a6f-abd1-975df9b6e714" /><br>
<em>Figure 3. Canonical Biquad Filter Structure</em>
</p>

Each delay element $z^{-1}$ is implemented as a register, the multiplication weights and summing junctions are combinational logic. The biquad implementation works especially well for Butterworth Filters because the poles form complex conjugate pairs which are easily represented by the real coefficients of a biquad section.

## Quantization and Noise

There are two quantization choices required before the digital implementation can be finalized. Because each coefficient of $H(z)$ must be represented in fixed point format, coefficient quantization error can occur that slightly shift around the poles and zeros, thus changing the filter response. For each biquad section with poles in the complex plane $p_1, p_2 = re^{\pm j\theta}$ corresponding to $1+a_1z^{-1} + a_2z^{-2},$ the relationship can be described as $a_1 = 2r\cos\theta$ and  $a_2 = -r^2$ [2]. 

<p align="center">
<img width="472" height="505" alt="image" src="https://github.com/user-attachments/assets/17af8ccc-aa73-4e1a-9cc6-d035e387fa56" /><br>
<em>Figure 4. Quantized Coefficients can only represent a finite number of possible poles. The exact Butterworth poles cannot be perfectly captured. </em>
</p>

By differentiating with respect to $a_1$ and $a_2$, the pole location sensitivities can be modeled as $\Delta r = -\frac{\Delta a_2}{2r}$ and $\Delta \theta = -\frac{\Delta a_2}{2r\tan\theta} -\frac{\Delta a_1}{2r\sin\theta}$. This can potentially be problematic for poles near the real axis with $\theta$ close to zero, since the deviation $\Delta \theta$ grows very large [2]. Thus, simulation using MATLAB or related software is often required to verify filter performance after coefficient quantization. In particular with IIR filters that have recursive paths like in Butterworth Biquad sections, extra care must be taken to prevent instability.

Finally, a decision is required after each multiplier and adder to choose the number of bits of fixed point representation that determines hardware width. This quantization step introduces Round-off noise which can degrade the signal to noise ratio of the filter output. Assuming a representation using $1+B$ bits with $B$ fractional bits, the rounding error at each adder can be modeled as a uniform distribution $q[n]$ over the range $\left[ -\frac{\Delta}{2}, \frac{\Delta}{2} \right]$ where $\Delta = \frac{1}{2^B}$ [3]. Thus, summing multiple quantized values together adds the noise variance together. A sum of $k$ quantized values has zero mean, but variance $\sigma_q^2 = k \frac{\Delta^2}{12}$. 

<p align="center">
<img width="622" height="469" alt="image" src="https://github.com/user-attachments/assets/027df98d-ee92-4920-a331-d49bc00ac514" /><br>
<em>Figure 5. Round off noise introduced at each summing junction of Biquad structure.</em>
</p>

Noise variance also cascades through the biquad chain together with the input signal. So, multiplying by a large coefficient also scales up noise. Techniques such as "p-norm" based analysis and $L_2$ scaling can be used to optimize the order and placement of each biquad section [3]. These methods dynamically scale the internal signals inside the filter to make full use of all the available bit width, while minimizing noise amplification. Varying the number of fractional bits $B$ at each stage can also be considered. 

## Conclusion
The design and digital implementation of Butterworth Filters is a complex and involved process with many tradeoffs between accuracy and hardware complexity. While rounding errors due to quantization can be mathematically modeled, careful fixed point simulation through MATLAB is still required to verify filter performance. 

## References
[1]Mitra, S.K.(2011) "Digital Signal Processing - A Computer Aided Approach 4th Edition" McGraw Hill.

[2]Weinstein, C.J. (Nov 21 1969) "Quantization Effects in Digital Filters". Massachusetts Institution of Technology Lincoln Laboratory. Technical Report 468. https://www.ll.mit.edu/sites/default/files/publication/doc/quantization-effects-digital-filters-weinstein-tr-468.pdf

[3] Widrow B. and Kollar I. (2008) "Quantization Noise: Roundoff Error in Digital Computation, Signal Processing, Control, and Communications" Cambridge University Press. https://home.mit.bme.hu/~kollarzs/quantization/iir.pdf