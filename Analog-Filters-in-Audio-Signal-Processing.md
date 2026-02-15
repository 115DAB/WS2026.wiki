# Analog Filters in Audio Signal Processing: Comparing Passive and Active Approaches

## Overview

Analog filters are used across a wide range of electronics applications in order to shape the frequency spectrum of signals. Filters allow us to pass, cut, or even boost the magnitude of the signal at specific frequencies, enabling processes such as noise removal and bandwidth limitation.

Audio systems are one example of a domain in which filters are critical to multiple stages of the system. Audio devices such as audio interfaces, mixing consoles, synthesizers, and guitar pedals all rely on analog filters to remove noise, shape the timbre of an audio signal, and modify bandwidth.

This article compares two analog filter approaches, passive LC filters and active RC filters, from a broad lens. We will focus on each topology's behavior, advantages, and disadvantages before analyzing specific audio applications and why each application may prefer one approach over the other. 

![alt](https://pae-web.presonusmusic.com/uploads/news/media/images/Simple_Signal_Flow_Diagram.png)
An example of an audio signal chain, at which filters would be included in the “EQ” module. (https://intl.presonus.com/fr/blogs/technical/getting-started-with-gain-staging)

## Fundamentals of Analog Filters

## Passive LC Filters

## Active RC Filters

## Example Application: 

## Audio Applications and Design Tradeoffs

Analog filters are critical within multiple stages in professional audio systems and instrument audio systems. Pro audio devices like mixing consoles and audio interfaces use analog circuitry to process recorded signals before they are digitized. Here, analog filters are used for microphone preamplification, equalization (EQ), and anti-aliasing. Filters are also used for reconstruction stages before digital to analog conversion. 

In instrument audio systems like synthesizers and guitar pedals, filters are used for EQ, which is essential for shaping the timbre, or character, of a sound by boosting or cutting specific frequency ranges. For example, cutting high harmonics can make a sound darker. Increasing the resonance of a filter, or the amplification of filters near the cutoff frequency, can emphasize the filter’s presence (think a more alien effect). By modulating the filters' shape overtime, these instruments can also produce interesting effects that are common in music production. Modern audio systems also employ digital filters which are highly precise and flexible, but analog filters provide continuous and nonlinear behavior that is hard to replicate accurately in digital filter emulations.

Active RC filters are more commonly used in modern audio hardware due to their decreased area and cost as compared to passive LC filters. Compactness is key in several audio devices. For example, the average guitar pedal is 66 mm by 121 mm, and must fit several circuits on top of the often multiple analog filters that are included. Additionally, mixing consoles often include 48 to 96 channels, each of which has on average 1 to 5 tunable filters. Active RC filters enable the precise control of cutoff frequency and quality factor (Q) that is desired in these applications without needing bulky components, allowing multiple filters to fit within small enclosures. 

However, passive LC filters are still used in applications such as power supply filtering and speaker crossovers (circuits that divide signals into frequency bands before routing them to appropriate drivers). Passive LC filters are advantageous in these cases due to their high linearity and ability to handle large signal swings. Historically, passive LC filters are also seen in a limited number of earlier EQ modules and analog synthesizers. These older passive filters remain valued for their nonlinear behavior and characteristic frequency responses. Modern audio engineers sometimes seek to emulate these historical filter characteristics. 

![alt](https://www.soundskulptor.com/76-large_default/eq250-stereo-parametric-equalizer-for-500-series.jpg)
This is an EQ250 Stereo Parametric Equalizer. Similar analog EQ modules include tunable filter shapes that apply to various frequency ranges. This module can apply up to 5 filters, while others may apply more or less. Similar analog modules are used in mixing consoles as well as synthesizers. (https://www.soundskulptor.com/en/eq-s/52-eq250-stereo-parametric-equalizer-for-500-series.html) 

## Conclusion and Future Extensions

## References