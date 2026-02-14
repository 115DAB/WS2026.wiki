# Butterworth Filter 

## **Introduction and History** 
$\quad$ Filters are an essential part of electronic circuits, serving as the fundamental mechanism for controlling the frequency spectrum of a signal. Whenever a signal is measured, converted, or processed, a filter is used to eliminate the undesired part of the signal and keep the wanted part. In theory, an ideal filter would be a rect function in the frequency domain, passing signals perfectly up to a cutoff point and rejecting everything beyond it. However, in real life, such harsh transitions do not exist. Instead, people have to design filters with soft “roll-offs”, where compromises - such as steepness of the roll-off versus the consistency of the passband gain - have to be made.  

$\quad$ As an example, the Butterworth filter is a type of filter optimized for performance in the passband. The concept originates from Stephen Butterworth’s article in October 1930, “On the Theory of Filter Amplifiers”.  

$\quad$ At the time, most filters were designed based on the “image-parameter” theory, which often struggled with variations in sensitivity across passband frequencies. Butterworth’s new filter design aimed to address this issue by offering a “uniform sensitivity” for the passband frequencies. He achieved this by deriving a magnitude response that is “maximally flat”. Consequently, the filter exhibits no ripples and maintains a smooth, monotonic roll-off into the stopband. For its implementation, Butterworth proposed cascading simple resonant circuits separated by vacuum tube amplifiers.

## **Mathematical Foundation**

Consider a linear two-port network with double termination in the context of network synthesis. This framework allows to define the transducer function, which describes how efficiently power is transferred from a source to a load through the network (filter). 

Maximum power transfer from a source to a load occurs when the source and load resistors are equal ($$R_L$$ = $$R_S$$). Additionally, we recall Ohm's Law, $$V=IR$$, and the corresponding power relationship, $$P=IV=I^2R$$. Therefore, we may write 

$$
I = \frac{V_s}{R_S + R_L}
$$

$$
P_{\max} = I \cdot V_L = \left(\frac{V_s}{R_S + R_L}\right)^2 R_L
= \frac{V_s^2}{4R_S}
$$

From the diagram above, we observe that 
$$P_L = \frac{|V_L|^2}{R_L}$$. The port voltages $$V_S$$ and $%V_L$$, together with their corresponding currents, characterize the efficiency of power transfer through the network. The efficiency is captured by the transducer function, defined in terms of the ratio between the maximum available source power and the power deliver to the load. This allows us to say 


$$
\frac{P_{\max}}{P_L}
= \left( \frac{1}{2} \sqrt{\frac{R_L}{R_S}} \, \frac{V_S}{V_L} \right)^2
$$

$$
H(s) = \frac{1}{2} \sqrt{\frac{R_L}{R_S}} \, \frac{V_S}{V_L}.
$$


Having defined the transducer function, we know see a class of filters whose frequency response satisfies the attenuation requirements while remaining physically realizable as passive reactance networks. In lossless reciprocal networks, we can express the magnitude of $$H(s)$$ as 

$$
|H(j\omega)|^2 = {1 + K(j\omega)K(-j\omega)}
$$

where $$K(s)$$ is a real rational function that completely determines the filter's attenuation behavior. To obtain a response that is maximally flat in the passband and monotonically decreasing with frequency, we choose 

$$
K(s)^2 = C_n s^{2n},
$$

## **Applications**

## **Design Trade-offs**
$\quad$ The Butterworth filter is widely known for its maximally flat passband, meaning minimal attenuation and equal sensitivity for all signals within the designed frequency range. As discussed in the Applications section, this characteristic is essential for systems prioritizing signal purity. However, trade-offs to consider are roll-off sharpness, time-domain distortion, and circuit complexity. These trade-offs will be used to compare against other standard filters: Chebyshev, Elliptic, and Bessel.

### **vs. Chebyshev and Elliptic**
<p align="center">
  <img width="600" height="422" alt="image" src="https://github.com/user-attachments/assets/b3897081-7199-44fc-a216-9c6e2038e82a" />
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
 
## **Conclusion**

## **References** 
[1] S. Butterworth, "On the Theory of Filter Amplifiers," *Exp. Wireless & Wireless Eng.*, vol. 7, pp. 536–541, Oct. 1930. [Online]. Available: [https://www.changpuak.ch/electronics/downloads/On_the_Theory_of_Filter_Amplifiers.pdf](https://www.changpuak.ch/electronics/downloads/On_the_Theory_of_Filter_Amplifiers.pdf)

[2] “Butterworth, Chebyshev & Bessel Filters: Characteristics, design, and applications,” Oct. 16, 2024. https://analogcircuitdesign.com/butterworth-and-chebyshev-filters/

[3] “Butterworth vs. Chebyshev vs. Bessel vs. Elliptic Filters,” RF Wireless World. https://www.rfwireless-world.com/terminology/butterworth-chebyshev-bessel-elliptic-filters