# Analog Filters in Audio Signal Processing: Comparing Passive and Active Approaches

## Overview

Analog filters are used across a wide range of electronics applications to shape the frequency spectrum of signals. Filters allow us to pass, cut, or even boost the magnitude of the signal at specific frequencies, enabling processes such as noise removal and bandwidth limitation. Audio systems are a key domain in which filters are critical to multiple stages of the signal chain. An example of an audio signal chain is shown in Figure 1, in which filters would be included in the “EQ” module and other signal processing blocks. Devices such as audio interfaces, mixing consoles, synthesizers, and guitar pedals all rely on analog filters to remove noise, shape the timbre of audio signals, and modify bandwidth. This article compares two common analog filter approaches, passive LC filters and active RC filters, from a broad lens. We will focus on each topology's behavior, advantages, and disadvantages before analyzing specific audio applications and why each application may favor one approach over the other. 

![alt](https://pae-web.presonusmusic.com/uploads/news/media/images/Simple_Signal_Flow_Diagram.png)

Figure 1 : An example of an audio signal chain [9]

## Fundamentals of Analog Filters

Analog filters are electronic circuits that process continuous time signals by passing desired frequencies and attenuating others. These filters can be modeled as linear time invariant (LTI) systems, which relate an input signal to an output signal. In analog filter applications, these inputs and outputs are current or voltage continuous time signals. The behavior of these LTI systems is characterized by a transfer function, which defines the ratio of its output to input in the frequency domain. It allows us to see how the system responds as we vary frequency. Equation 1 represents the voltage gain transfer function which could be used to find the optimal operating frequency.

<img width="660" height="174" alt="image" src="https://github.com/user-attachments/assets/ae755142-5e0b-4f79-bda8-85f7f6cccc24" />

The frequency response of the transfer function has a characteristic shape that can be visualized by creating a Bode plot. A Bode plot graphs the magnitude (in decibel scale dB) and phase (in degrees) of the transfer function versus frequency.

Filters are classified based on the shape of their magnitude response on a Bode plot. Three common types are the low-pass filter, high-pass filter and band-pass filter. The low-pass filter passes low frequencies and attenuates high frequencies. The high-pass filter passes high frequencies and attenuates low frequencies. The band-pass filter passes a selected range of frequencies while attenuating all others. Figure 2a, 2b, and 2c represent the ideal simplified bode plot for the LPF, HFP, and BPF. These frequencies that experience minimal (or ideally zero) attenuation make up the passband region [5].

<img width="958" height="244" alt="image" src="https://github.com/user-attachments/assets/5bd14e80-77e7-4c0e-aada-c58956eb5438" />

Figure 2: ( a ) Low Pass Filter, ( b ) High Pass filter, ( c ) Band Pass Filter [5]

The point between the passband frequency range and attenuated frequency range is defined by the filter's cutoff frequency. This is the frequency where the magnitude of the transfer function drops by 3 dB from the passband magnitude, which corresponds to 70.7% of the passband amplitude [5].

The rate at which attenuation increases past cutoff frequency is determined by the order of the filter. The order of a filter can be determined by the number of energy storing components (capacitors or inductors) or by analyzing the denominator of the transfer function.  Frequency roll off increases by 20 dB/decade per order.  Consequently, first order filters, such as an RL circuit, have a gradual frequency roll off, while higher order filters, such as an RLC circuit, have a steeper roll off [5].

## Passive LC Filters
Early filters were first developed with a focus towards telecommunication applications. Before op-amps were widely used, passive filters using resistors, capacitors, and inductors were the only way to shape the frequency response. A first order filter would have one energy storing element (Capacitor or Inductor) and as result have 20 dB/decade roll off. LC filters have two energy storing elements so they have a 40 dB/decade roll off which lends itself better for cutting off desired frequencies. The ideal second order LC filters discussed in this section act as the building blocks for more complex higher order filters.

Low Pass Filter (LPF):
Figure 3(a) shows an LC implementation of a LPF. Figure 3(b) shows the frequency response. The cutoff frequency(fc) is the frequency at which the gain is -3dB. This corresponds to the “knee” of the bend in the frequency response. It is the same as the resonant frequency of the LC circuit. Before the cutoff frequency is the pass band and after it is the stopband. The cutoff frequency for an LC lowpass is given by Equation 2.

<img width="236" height="92" alt="image" src="https://github.com/user-attachments/assets/2541e048-8c74-44bf-8235-0cae9bd545e0" />



<img width="368" height="213" alt="Screenshot 2026-02-15 231720" src="https://github.com/user-attachments/assets/a29035d6-cb34-4e7b-86d3-1102755ebb27" />
<img width="213" height="213" alt="tech16-01b_ea" src="https://github.com/user-attachments/assets/cfbac791-aca2-4820-8eb6-a7c1876fc69d" />

Figure 3: LC Low Pass Filter (a) Schematic diagram [6] (b) Frequency response curve [7]


High Pass Filter (HPF):
Figure 4(a) shows the LC implementation of a HPF. Figure 4(b) shows the frequency response. The cutoff frequency equation is the same but unlike the LPF, before the cutoff frequency is the stopband and after it is the pass band. The cutoff frequency for an LC high pass is also given by Equation 2.

<img width="368" height="213" alt="Screenshot 2026-02-15 231859" src="https://github.com/user-attachments/assets/8ae4dd7d-7a52-44c5-8d05-b454bf921859" />
<img width="213" height="213" alt="tech16-02b_ea" src="https://github.com/user-attachments/assets/b1e6c85f-8165-4c76-a542-7ccf6fc4682b" />

Figure 4: LC High Pass Filter (a) Schematic diagram [6] (b) Frequency response curve [7]

Bandpass Filter (BPF):
A bandpass filter can be constructed from cascading LPF and HPF. Figure 5 shows the bandpass filter frequency response.

<img width="326" height="266" alt="tech16-03b_ea" src="https://github.com/user-attachments/assets/53410012-da2d-4fb7-bfda-6618ed64113f" />

Figure 5: Bandpass filter frequency response curve [7]

LC Ladder Topology:
To get a steeper attenuation than that of a second-order filter we can implement an LC ladder filter. LC Ladder filters are composed of LC filter sections cascaded. Figure 6 shows the LC ladder schematic.

<img width="385" height="131" alt="download" src="https://github.com/user-attachments/assets/6ab2f8d5-5a2b-4e79-acff-b342f8240df0" />

Figure 6: LC ladder Schematic [6]

Advantages and Disadvantages:
The benefits of passive filters are that they don’t consume any power. They are passive so you don’t need to design a power supply for them. Another benefit is that they can handle higher power relative to active circuits which op-amps have max rating. The disadvantages are that high quality capacitors and inductors in higher order topologies take up more space and cost more than active alternatives. On top of that they are highly sensitive to impedance variation in the load, source, and components. 

## Active RC Filters

A progression from the initial passive LC filter was the active RC filter, in which active elements such as op-amps are used to further increase the gain, as well as using feedback to drive a low error on the output. Since passive LC filters do not include any power-supplying elements, they have the downside of capping the gain to a maximum value of 1. Though the addition of two energy-storing elements provide a higher, 40 dB/dec slope on the filter, contributing to a sharper rolloff, LC filters sometimes prove to be inefficient due to the usage of the inductor. Inductors are large, expensive, and often have more loss within them due to having a large series resistance. 

In contrast, although RC filters by themselves are first order, capacitors used as energy storage/filter elements are much cheaper than inductors and have lower ESR. The benefit of adding active elements to an RC filter means that the gain is able to be well over 1, since the active element (usually an op-amp) is either able to supply additional energy or act like a buffer in between filter stages [8]. Figure 7 shows an example of a high pass active RC filter. Figure 8 shows an example of a low pass active RC filter

<img width="764" height="418" alt="image" src="https://github.com/user-attachments/assets/ccc171e4-1f07-43a5-ad17-f2df55d8838d" />

Figure 7: An active high pass RC filter

<img width="810" height="518" alt="image" src="https://github.com/user-attachments/assets/ac47d0f4-c349-4af6-96fe-d65ccd61a5b9" />

Figure 8: An active high pass RC filter

Active filters consume power, so they are more flexible in terms of the gain of the desired output signal. This comes with the drawback of the output of the active element (op-amp) being capped to its two reference voltages, (VS- and VS+). The cutoff frequency of the active RC is also easy to be tuned with changes to the passive resistors and capacitors [8]. Applications of the active RC include usages in low to medium frequency applications, usually to remove lower frequency noise and ensure proper sampling of a signal.

## Example Application: 

One famous filter circuit used in audio is the Moog Ladder Filter. The schematic of this circuit is shown in Figure 9. This is a voltage-controlled low pass filter historically used in synthesizers. It utilizes 8 transistors organized into 4 pairs which combined with the resistors essentially act as four stages of RC circuits where the resistance is controllable (implemented by transistors). The output of this is connected to a feedback network which includes a knob for tuning the resonance peak or “emphasis” in audio terms [11].

<img width="834" height="656" alt="image" src="https://github.com/user-attachments/assets/8ca7fcaa-fa29-41d0-8837-39f2f497515c" />

Figure 9: Moog Ladder Filter schematic [11]

## Audio Applications and Design Tradeoffs

Analog filters are critical within multiple stages in professional audio systems and instrument audio systems. Pro audio devices like mixing consoles and audio interfaces use analog circuitry to process recorded signals before they are digitized. Here, analog filters are used for microphone preamplification, equalization (EQ), and anti-aliasing. Filters are also used for reconstruction stages before digital to analog conversion [1]. 

In instrument audio systems like synthesizers and guitar pedals, filters are used for EQ, which is essential for shaping the timbre, or character, of a sound by boosting or cutting specific frequency ranges. For example, cutting high harmonics can make a sound darker. Increasing the resonance of a filter, or the amplification of filters near the cutoff frequency, can emphasize the filter’s presence (think a more alien effect). By modulating the filters' shape overtime, these instruments can also produce interesting effects that are common in music production [4]. Modern audio systems also employ digital filters which are highly precise and flexible, but analog filters provide continuous and nonlinear behavior that is hard to replicate accurately in digital filter emulations. 

An example of an analog EQ module is the EQ250 Stereo Parametric Equalizer, shown in Figure 10. Similar analog EQ modules include tunable filter shapes that apply to various frequency ranges. This module can apply up to 5 filters, while others may apply more or less. Similar analog modules are used in mixing consoles as well as synthesizers.

Active RC filters are more commonly used in modern audio hardware due to their decreased area and cost as compared to passive LC filters. Compactness is key in several audio devices. For example, the average guitar pedal is 66 mm by 121 mm, and must fit several circuits on top of the often multiple analog filters that are included [2]. Additionally, mixing consoles often include 48 to 96 channels, each of which has on average 1 to 5 tunable filters. Active RC filters enable the precise control of cutoff frequency and quality factor (Q) that is desired in these applications without needing bulky components, allowing multiple filters to fit within small enclosures [1]. 

However, passive LC filters are still used in applications such as power supply filtering and speaker crossovers (circuits that divide signals into frequency bands before routing them to appropriate drivers) [3]. Passive LC filters are advantageous in these cases due to their high linearity and ability to handle large signal swings. Historically, passive LC filters are also seen in a limited number of earlier EQ modules and analog synthesizers. These older passive filters remain valued for their nonlinear behavior and characteristic frequency responses. Modern audio engineers sometimes seek to emulate these historical filter characteristics. 

![alt](https://www.soundskulptor.com/76-large_default/eq250-stereo-parametric-equalizer-for-500-series.jpg)

Figure 10: An EQ250 Stereo Parametric Equalizer, an analog EQ filter module [11]

## Conclusion and Future Extensions
Analog filters play a crucial role in audio engineering, where engineers utilize different types of filters of varying orders, implemented as active or passive circuits, to help shape signals as desired. As discussed, passive LC filters and active RC filters each have their own advantages and disadvantages. Passive LC filters can handle larger signals and do not require external power, however, they can be large, expensive, and sensitive to impedance variations. Active RC filters can provide gain greater than one, are smaller and less expensive, help with removing unwanted noise, and can act as buffers between stages. However, they require external power and have a limited output voltage range. Audio engineers consider these advantages and disadvantages and select the proper filter for the required application.

## References
[1] https://www.soundonsound.com/sound-advice/eq-what-do-all-those-knobs-do 

[2] https://electro-music.com/wiki/pmwiki.php?n=Schematics.FourPoleLowpassFilter 
https://www.guitarpedalx.com/news/gpx-blog/the-key-pedal-enclosure-sizes-you-are-most-likely-to-encounter 

[3] https://www.svsound.com/blogs/speaker-setup-and-tuning/what-is-a-speaker-crossover-and-why-does-it-matter-to-sound-quality?srsltid=AfmBOopbmq6V_kYaLXvse_SGWMtdq30I9DYv3x8i_s61CINNEatWiKl_ 

[4] https://www.edmprod.com/audio-filters/ 

[5] https://kolegite.com/EE_library/books_and_lectures/%D0%95%D0%BB%D0%B5%D0%BA%D1%82%D1%80%D0%BE%D0%BD%D0%B8%D0%BA%D0%B0/_Charles%20Alexander%2C%20Matthew%20Sadiku-Fundamentals%20of%20Electric%20Circuits-McGraw-Hill%20Science_Engineering_Math%20%282012%29.pdf

[6] https://www.analog.com/media/en/training-seminars/design-handbooks/basic-linear-design/chapter8.pdf


[7] https://industrial.panasonic.com/ww/ds/ss/technical/b4

[8] https://hades.mech.northwestern.edu/index.php/Second_Order_Active_Filters 

[9] https://intl.presonus.com/fr/blogs/technical/getting-started-with-gain-staging

[10] https://www.soundskulptor.com/en/eq-s/52-eq250-stereo-parametric-equalizer-for-500-series.html 

[11] https://www.allaboutcircuits.com/technical-articles/characterizing-the-moog-filter/