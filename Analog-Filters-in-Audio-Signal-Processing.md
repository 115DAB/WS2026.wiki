# Analog Filters in Audio Signal Processing: Comparing Passive and Active Approaches

## Overview

Analog filters are used across a wide range of electronics applications in order to shape the frequency spectrum of signals. Filters allow us to pass, cut, or even boost the magnitude of the signal at specific frequencies, enabling processes such as noise removal and bandwidth limitation.

Audio systems are one example of a domain in which filters are critical to multiple stages of the system. Audio devices such as audio interfaces, mixing consoles, synthesizers, and guitar pedals all rely on analog filters to remove noise, shape the timbre of an audio signal, and modify bandwidth.

This article compares two analog filter approaches, passive LC filters and active RC filters, from a broad lens. We will focus on each topology's behavior, advantages, and disadvantages before analyzing specific audio applications and why each application may prefer one approach over the other. 

![alt](https://pae-web.presonusmusic.com/uploads/news/media/images/Simple_Signal_Flow_Diagram.png)
An example of an audio signal chain, at which filters would be included in the “EQ” module. (https://intl.presonus.com/fr/blogs/technical/getting-started-with-gain-staging)

## Fundamentals of Analog Filters

Analog filters are electronic circuits that process continuous time signals by passing desired frequencies and attenuating others. These filters can be modeled as linear time invariant (LTI) systems, which relate an input signal to an output signal. In analog filter applications, these inputs and outputs are current or voltage continuous time signals. The behavior of these LTI systems is characterized by a transfer function, which defines the ratio of its output to input in the frequency domain. It allows us to see how the system responds as we vary frequency. For example the following represents the voltage gain transfer function which could be used to find the optimal operating frequency.

<img width="586" height="93" alt="image" src="https://github.com/user-attachments/assets/7f7f2ce1-5fdd-42f7-8c9b-c5039d5ac42c" />

The frequency response of the transfer function has a characteristic shape that can be visualized by creating a Bode plot. A Bode plot graphs the magnitude (in decibel scale dB) and phase (in degrees) of the transfer function versus frequency.

Filters are classified based on the shape of their magnitude response on a Bode plot. Three common types are the low-pass filter, high-pass filter and band-pass filter. The low-pass filter passes low frequencies and attenuates high frequencies. The high-pass filter passes high frequencies and attenuates low frequencies. The band-pass filter passes a selected range of frequencies while attenuating all others. Figure 2a, 2b, and 2c represent the ideal simplified bode plot for the LPF, HFP, and BPF. These frequencies that experience minimal (or ideally zero) attenuation make up the passband region.

<img width="1074" height="274" alt="image" src="https://github.com/user-attachments/assets/529d1ae4-baaf-47c8-8e30-02fc3c4d2a91" />

Figure 2: ( a ) Low Pass Filter, ( b ) High Pass filter, ( c ) Band Pass Filter 
Fundamentals of Electric Circuits Fifth Edition Charles K. Alexander | Matthew n. o. Sadiku 

The point between the passband frequency range and attenuated frequency range is defined by the filter's cutoff frequency. This is the frequency where the magnitude of the transfer function drops by 3 dB from the passband magnitude, which corresponds to 70.7% of the passband amplitude.

The rate at which attenuation increases past cutoff frequency is determined by the order of the filter. The order of a filter can be determined by the number of energy storing components (capacitors or inductors) or by analyzing the denominator of the transfer function.  Frequency roll off increases by 20 dB/decade per order.  Consequently, first order filters, such as an RL circuit, have a gradual frequency roll off, while higher order filters, such as an RLC circuit, have a steeper roll off.

## Passive LC Filters
Early filters were first developed with a focus towards telecommunication applications. Before op-amps were widely used, passive filters using resistors, capacitors, and inductors were the only way to shape the frequency response. A first order filter would have one energy storing element (Capacitor or Inductor) and as result have 20 dB/decade roll off. LC filters have two energy storing elements so they have a 40 dB/decade roll off which lends itself better for cutting off desired frequencies. The ideal second order LC filters discussed in this section act as the building blocks for more complex higher order filters.

Low Pass Filter (LPF):
Below is an LC implementation of a LPF. The cutoff frequency fc represents the frequency at which the gain is -3dB which corresponds to the “knee” of the bend in the frequency response. It is the same as the resonant frequency of the LC circuit. Before the cutoff frequency is the pass band and after it is the stopband.

$f_c = \frac{1}{2\pi\sqrt{LC}}$

<img width="368" height="213" alt="Screenshot 2026-02-15 231720" src="https://github.com/user-attachments/assets/a29035d6-cb34-4e7b-86d3-1102755ebb27" />
<img width="213" height="213" alt="tech16-01b_ea" src="https://github.com/user-attachments/assets/cfbac791-aca2-4820-8eb6-a7c1876fc69d" />


High Pass Filter (HPF):
Below is the LC implementation of a HPF. The cutoff frequency equation is the same but unlike the LPF, before the cutoff frequency is the stopband and after it is the pass band.

$f_c = \frac{1}{2\pi\sqrt{LC}}$

<img width="368" height="213" alt="Screenshot 2026-02-15 231859" src="https://github.com/user-attachments/assets/8ae4dd7d-7a52-44c5-8d05-b454bf921859" />
<img width="213" height="213" alt="tech16-02b_ea" src="https://github.com/user-attachments/assets/b1e6c85f-8165-4c76-a542-7ccf6fc4682b" />


Bandpass Filter (BPF):
A bandpass filter can be constructed from cascading LPF and HPF or with other more complex configurations.

<img width="326" height="266" alt="tech16-03b_ea" src="https://github.com/user-attachments/assets/53410012-da2d-4fb7-bfda-6618ed64113f" />


LC Ladder Topology:
To get a steeper attenuation than that of a second-order filter we can implement an LC ladder filter. LC Ladder filters are composed of LC filter sections cascaded. 

<img width="385" height="131" alt="download" src="https://github.com/user-attachments/assets/6ab2f8d5-5a2b-4e79-acff-b342f8240df0" />



Advantages and Disadvantages:
The benefits of passive filters are that they don’t consume any power. They are passive so you don’t need to design a power supply for them. Another benefit is that they can handle higher power relative to active circuits which op-amps have max rating. The disadvantages are that high quality capacitors and inductors in higher order topologies take up more space and cost more than active alternatives. On top of that they are highly sensitive to impedance variation in the load, source, and components. 

Circuit images from https://www.analog.com/media/en/training-seminars/design-handbooks/basic-linear-design/chapter8.pdf

Frequency Response Images from https://industrial.panasonic.com/ww/ds/ss/technical/b4

## Active RC Filters

## Example Application: 

One famous filter circuit used in audio is the Moog Ladder Filter. This is a voltage-controlled low pass filter historically used in synthesizers. It utilizes 8 transistors organized into 4 pairs which combined with the resistors essentially act as four stages of RC circuits where the resistance is controllable (implemented by transistors). The output of this is connected to a feedback network which includes a knob for tuning the resonance peak or “emphasis” in audio terms.

![characterizing_the_moog_filter_SG_AAC_image5](https://github.com/user-attachments/assets/663069bf-e74a-4e19-830a-423015bcce19)

Picture Source: https://www.allaboutcircuits.com/technical-articles/characterizing-the-moog-filter/

## Audio Applications and Design Tradeoffs

Analog filters are critical within multiple stages in professional audio systems and instrument audio systems. Pro audio devices like mixing consoles and audio interfaces use analog circuitry to process recorded signals before they are digitized. Here, analog filters are used for microphone preamplification, equalization (EQ), and anti-aliasing. Filters are also used for reconstruction stages before digital to analog conversion. 

In instrument audio systems like synthesizers and guitar pedals, filters are used for EQ, which is essential for shaping the timbre, or character, of a sound by boosting or cutting specific frequency ranges. For example, cutting high harmonics can make a sound darker. Increasing the resonance of a filter, or the amplification of filters near the cutoff frequency, can emphasize the filter’s presence (think a more alien effect). By modulating the filters' shape overtime, these instruments can also produce interesting effects that are common in music production. Modern audio systems also employ digital filters which are highly precise and flexible, but analog filters provide continuous and nonlinear behavior that is hard to replicate accurately in digital filter emulations.

Active RC filters are more commonly used in modern audio hardware due to their decreased area and cost as compared to passive LC filters. Compactness is key in several audio devices. For example, the average guitar pedal is 66 mm by 121 mm, and must fit several circuits on top of the often multiple analog filters that are included. Additionally, mixing consoles often include 48 to 96 channels, each of which has on average 1 to 5 tunable filters. Active RC filters enable the precise control of cutoff frequency and quality factor (Q) that is desired in these applications without needing bulky components, allowing multiple filters to fit within small enclosures. 

However, passive LC filters are still used in applications such as power supply filtering and speaker crossovers (circuits that divide signals into frequency bands before routing them to appropriate drivers). Passive LC filters are advantageous in these cases due to their high linearity and ability to handle large signal swings. Historically, passive LC filters are also seen in a limited number of earlier EQ modules and analog synthesizers. These older passive filters remain valued for their nonlinear behavior and characteristic frequency responses. Modern audio engineers sometimes seek to emulate these historical filter characteristics. 

![alt](https://www.soundskulptor.com/76-large_default/eq250-stereo-parametric-equalizer-for-500-series.jpg)
This is an EQ250 Stereo Parametric Equalizer. Similar analog EQ modules include tunable filter shapes that apply to various frequency ranges. This module can apply up to 5 filters, while others may apply more or less. Similar analog modules are used in mixing consoles as well as synthesizers. (https://www.soundskulptor.com/en/eq-s/52-eq250-stereo-parametric-equalizer-for-500-series.html) 

## Conclusion and Future Extensions
Analog filters play a crucial role in audio engineering, where engineers utilize different types of filters (LPF, HPF, BPF, etc.) of varying orders, implemented as active or passive circuits, to help shape signals as desired. Whether used in audio processing or power applications, analog filters enable manipulation of amplification or frequency rejection and its behavior can be visualized with the use of the filter's Bode plot. 

## References
[1] https://www.soundonsound.com/sound-advice/eq-what-do-all-those-knobs-do 

[2] https://electro-music.com/wiki/pmwiki.php?n=Schematics.FourPoleLowpassFilter 
https://www.guitarpedalx.com/news/gpx-blog/the-key-pedal-enclosure-sizes-you-are-most-likely-to-encounter 

[3] https://www.svsound.com/blogs/speaker-setup-and-tuning/what-is-a-speaker-crossover-and-why-does-it-matter-to-sound-quality?srsltid=AfmBOopbmq6V_kYaLXvse_SGWMtdq30I9DYv3x8i_s61CINNEatWiKl_ 

[4] https://www.edmprod.com/audio-filters/ 

[5] https://kolegite.com/EE_library/books_and_lectures/%D0%95%D0%BB%D0%B5%D0%BA%D1%82%D1%80%D0%BE%D0%BD%D0%B8%D0%BA%D0%B0/_Charles%20Alexander%2C%20Matthew%20Sadiku-Fundamentals%20of%20Electric%20Circuits-McGraw-Hill%20Science_Engineering_Math%20%282012%29.pdf

[6] https://en.wikipedia.org/wiki/Analogue_filter

[7] https://www.analog.com/media/en/training-seminars/design-handbooks/basic-linear-design/chapter8.pdf

[8] https://industrial.panasonic.com/ww/ds/ss/technical/b4

[9] https://www.allaboutcircuits.com/technical-articles/analyzing-the-moog-filter/

[10] https://www.allaboutcircuits.com/technical-articles/characterizing-the-moog-filter/