# Introduction

Bias generation is a fundamental requirement in analog circuits in order to have proper gain, bandwidth and linearity. One of the most widely used techniques for bias generation is current mirroring which allows a reference current established in one device to be accurately duplicated or scaled by another.

Although the basic two transistor current mirror is simple and compact, its accuracy is limited by practical non-idealities including device mismatch, temperature variation, finite output resistance (early effect) and voltage headroom.

This article examines several BJT based current mirror architectures and evaluates their sensitivity to mismatch, temperature, and output voltage variation. The bandgap reference and the LM741 operational amplifier are used as case studies to illustrate how bias generation impacts overall circuit stability and gain performance. Understanding these limitations is essential for robust analog design.

# Functions of Current Mirrors

For a basic current mirror, we ideally use two identical transistors. One of the transistors is diode-connected (its collector is tied to its base), and both transistors are connected base-to-base and emitter-to-emitter. The diode-connected transistor sets the base-emitter voltage VBE​, and because both transistors share this same VBE, the second transistor mirrors the current established by the first. 

Fig 1: basic BJT current mirror

In the ideal case, the reference current must supply the output current and the base currents of both transistors, giving:
IREF = IO+ 2IO
Which gives us:
IO = IREF1+ 2

Demonstrating that IO < IREF since use the base current, and only when the  is infinitely the current equals. 

Including the early effect, the current becomes: 
IO = IREF1+ 2(1+VCBVA)

This gives the mirror a finite output resistance, meaning the current is not perfectly constant.

Current mirrors are widely used to provide stable bias currents, act as active loads, and control gain in analog circuits such as differential amplifiers and operational amplifiers.
