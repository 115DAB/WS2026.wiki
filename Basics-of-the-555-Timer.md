# Basics of the 555 Timer
## Introduction and History
### Development and Origin
The 555 timer is a highly versatile integrated circuit (IC), used to create precise time delays or oscillations, making it one of the most successful components in electronic history. It was developed by Swiss engineer Hans Camenzind for a Signetics project in 1971 [1]. The design originated from Camenzind's previous work in 1968, on a Phase-Locked Loop (PLL) circuit. He developed a temperature and voltage independent oscillator that became the core of the 555 timer [1]. During the 1970 recession, Signetics had cut off more than half their staff and halted development of the PLL. However, to avoid a salary cut Camenzind had negotiated to work independently to reshape his oscillator design into a broadly applicable timing device, which we now know as the 555 Timer. When Camenzind had originally pitched his idea, the engineering department had dismissed his concept; claiming that similar timing systems were already possible using existing components [1]. However, the marketing manager, Art Fury had recognized the potential that others overlooked, and his support kept the project alive. This article will explore the internal architecture of the 555 timer and how its design revolutionized the circuit design field.

### Designing Refinements
Originally, the 555 Timer required 9 pins; however in the summer of 1971, Camenzind had a breakthrough, switching out the constant current source required for a basic resistor. This trimmed the number of pins required from 9 to 8; thus fitting in the standard 8-pin DIP package. By October of 1971, the final prototypes were completed, and the chip was released under two versions: NE555 for the plastic package, and SE555 for the metal package [1]. After being released to the public, it was an immediate hit, and by 1972, production had spread across 12 different firms.

### The "555" Naming Myth
Despite popular thought, the name "555" doesn't come from the three 5 kΩ resistors used in the internal voltage divider. Camenzind later stated that the name came from the marketing manager, Art Fury [1]. The digits 555 stuck by chance, since Fury thought that 555 was a memorable number that would be memorable and sell well. 
## Internal Architecture
<img width="629" height="387" alt="image" src="https://github.com/user-attachments/assets/c6b64627-fcdb-480c-9479-d95ae30615f5" />  

source: https://www.ti.com/lit/ds/symlink/ne555.pdf
talk about the circuit itself; what its made of
## Pin Configuration  
<p align="center">
<img width="279" height="250" alt="image" src="https://github.com/user-attachments/assets/a4d92685-07a5-4b31-8510-f8805fee13f8" />
</p>
<p align="center">
    Figure 2. Pin configuration of NE555 IC timer (top view).
</p>

Here, we delve deeper 8-pin DIP package, since it is the more common version of the IC. 

**Pin 1 (GND):** Ground reference voltage (0 V) for the chip. All voltage measurements are referenced relative to this pin.  

**Pin 2 (Trigger):** This pin starts the timing signal, and is connected to the inverting input of the lower comparator within the chip. When the voltage goes under 1/3 VCC, the inner flip-flop activates, pushing pin 3 into a high state.  

**Pin 3 (Output):** This is the result of the timer's logic state. Output is in a "totem-pole" configuration, meaning it can both push current out and pull current in. The common bipolar 555 stands apart from most logic ICs, since it can supply or absorb as much as 200 mA, allowing it to drive many components without an extra transistor. Typically, this stays near 0V at its low state, or Voltage Common Collector (VCC)-1.7V (due to internal transistors). The voltage common collector is the positive power supply pin using bipolar junction transistors (BJTs), which is typically 5V or 3.3V. 

**Pin 4 (Reset):** This pin bypasses all other pin conditions, immediately pulling the output to low. This pin is active when the pin is below 0.7V (an active low). If this pin isn't being actively used, it should be connected to VCC. Left floating, it could capture stray signals, triggering unintended resets, causing instability.  

**Pin 5 (Control Voltage)** This pin allows direct access to the internal 2/3 VCC voltage divider point. Applying an external voltage shifts the trigger voltage, shifting the timing behavior. This allows for Pulse Width Modulation (PWM) or Frequency Modulation (FM), turning the 555 into a voltage-controlled oscillator (VCO). However, in most applications, this pin is connected to ground through a 10 nF capacitor, filtering out power supply noise.   

**Pin 6 (Threshold)** The threshold pin detects when the timing cycle should end. Once the voltage exceeds 2/3 VCC, the flip-flop resets, and as a result the Output (Pin 3) goes to Low and the Discharge (Pin 7) activates.  

**Pin 7 (Discharge)**  This pin provides a path to discharge the timing capacitor, and is internally connected to the open-collector of a transistor. When the transistor is off (open circuit), the capacitor charges, and when the transistor is on (shorted to ground), the capacitor discharges rapidly to ground. Essentially, this pin acts as a switch to ground and is synchronized with Pin 3 (Output). The main difference between the two pins is that Pin 3 pushes voltage out, whereas Pin 7 pulls current in.  

**Pin 8 (Supply Voltage)** Pin 8 functions as the positive power supply terminal. Standard 555 timers operate somewhere between 4.5V and 15V, with some CMOS types operating as low as 1V. However, when the output switches, it can draw a massive spike of current, and thus a bypass capacitor is important to Pin 8 and Pin 1 to stabilize the power supply voltage during these spikes.  


## Modes of Operation

### A. Monostable Mode
Monostable mode has one stable state, usually with $Q = 0$.  
An external trigger causes the circuit to produce a single output pulse whose width is determined by an RC timing network.

Assume the starting point is $Q = 0$ and $\overline{Q} = 1$. Since $\overline{Q}$ drives the NPN transistor, the transistor is ON and the capacitor is shorted, so $V_c = 0$.

The internal voltage divider sets two reference levels

$$
V_{ref1} = \frac{1}{3}V_{cc}, \quad V_{ref2} = \frac{2}{3}V_{cc} \qquad (1)
$$

Thus both comparators output 0 and the latch holds $S = 0\; R = 0\; Q = 0$.

Now set the trigger input low for a short time. The trigger voltage falls below $\frac{1}{3}V_{cc}$, forcing $S = 1,\quad R = 0$

so the output becomes $Q = 1$ and $\overline{Q} = 0$. The transistor turns OFF and the capacitor begins charging through $R$.

The capacitor voltage follows

$$
V_c = V_{cc}\left(1 - e^{-t/RC}\right) \qquad (2)
$$

When $V_c$ reaches $\frac{2}{3}V_{cc}$ the latch resets. Setting this in (2) gives the pulse width

$$
T = RC \ln(3) \qquad (3)
$$

where $R$ is the timing resistor and $C$ is the timing capacitor.  
Thus a trigger signal produces a pulse whose duration is controlled by the RC charging time.


### B. Astable Mode
Astable mode has no stable state and requires no external trigger. The capacitor continuously charges and discharges between the two threshold levels $\frac{V_{cc}}{3}$ and $\frac{2V_{cc}}{3}$, producing a periodic square wave.

When $V_c < \frac{V_{cc}}{3}$ the latch sets and the capacitor begins charging through $R_1$ and $R_2$.

$$
V_c = V_{cc} - \left(V_{cc} - \frac{V_{cc}}{3}\right)e^{-t/(R_1+R_2)C} \qquad (4)
$$

Setting $V_c = \frac{2}{3}V_{cc}$ gives the high interval

$$
T_{high} = (R_1 + R_2)C \ln(2) \qquad (5)
$$

When $V_c$ reaches $\frac{2}{3}V_{cc}$ the latch resets and the capacitor discharges through $R_2$.

$$
V_c = \frac{2V_{cc}}{3} e^{-t/R_2C} \qquad (6)
$$

Setting $V_c = \frac{V_{cc}}{3}$ gives

$$
T_{low} = R_2 C \ln(2) \qquad (7)
$$

Thus the oscillation period and frequency are

$$
T = (R_1 + 2R_2)C \ln(2) \qquad (8)
$$

$$
f = \frac{1}{(R_1 + 2R_2)C \ln(2)} \qquad (9)
$$

where $R_1$, $R_2$ are timing resistors and $C$ is the timing capacitor.



### C. Bistable Mode

Bistable mode has **two stable states** and does not require a capacitor. In this configuration the 555 timer behaves like an SR latch.

Assume the starting state is $Q = 0$. With no inputs applied, $S = 0,\; R = 0$

so the latch holds this state.

Applying a low trigger signal causes the trigger voltage to fall below $\frac{V_{cc}}{3}$, then $S = 1,\quad R = 0$,
which sets the latch and produces $Q = 1$.

Applying a reset signal raises the threshold input above $\frac{2}{3}V_{cc}$. Now $S = 0,\quad R = 1$
which resets the output to $Q = 0$.

Thus bistable mode allows the 555 timer to operate as a simple flip-flop controlled by trigger and reset signals.


## Non-Ideal Characteristics
Some non-idealities of the 555 timer include generation of noise and limited frequency ranges for some models. For high precision use-cases, there is noise and distortion. It can additionally be inaccurate for longer periods of time.
These issues can be mitigated by using matched resistors and capacitors for more accurate timing, using capacitors at the power and ground pin if it is unused to reduce noise, and using general techniques like using short leads.  

## Variants of the Timer
The most popular device is the standard NE555, which operates from 4.5 to 15V, suitable for all modes of operation. There are CMOS versions, ICL7555, TLC555, which use less power, operating at lower voltages, down to 2V, making them useful for portable applications. Two 555 timers are combined in the 556, which uses a 14-pin package, and four can be found in the 558 timer, with a 16-pin package. More robust versions are built to withstand vibration, different temperatures, and expected interference.  

## Practical Applications and Example Circuits
The 555 timer can be used as a continually operating oscillator in the astable mode, a single pulse output in monostable mode, or as a latch in bistable mode.
Oscillators are used for timing, general-use pulse generation, pulse-width modulation (PWM), and tone generators. This mode of operation also allows for analog-to-digital conversion. A specific resistance or voltage can be converted into a digital value by generation of a pulse with a certain width based on the value of the component, which can be extended into sensing temperature changes through resistor voltage.
Single pulses can be used as an offset for general use. For example a single pulse can be generated after a set period of time as a timing marker when a certain input is detected, giving an accurate reference point.
Bistable 555 timer operation can be used as a latch to store, read, and reset values for logic operations.
A fourth use is when it is used as a Schmitt trigger, which converts an analog input to a digital output. It has a high and a low threshold, which when crossed from the center region represent a high and low digital value. The value is retained if in between the two thresholds.  
### Example Circuit  
<img width="415" height="225" alt="image" src="https://github.com/user-attachments/assets/da6cb45d-89b6-4ad9-baca-4fecb6a8b2b0" />  
<img width="415" height="163" alt="image" src="https://github.com/user-attachments/assets/054980f7-3fa2-4e2e-821a-6b152d45a5c4" />  
  
This example circuit creates an oscillating output at pin 3 connected to an LED. We can adjust R2 and the 470k resistor to alter the timing of the oscillation.  

--

# References
[1] P. Clarke, "Hans Camenzind, 555 timer inventor, dies," EE Times, Aug. 15, 2012. [Online]. Available: https://www.eetimes.com/hans-camenzind-555-timer-inventor-dies/  
  
[2] B. Sweetman et al., "25 Microchips That Shook the World," IEEE Spectrum, May 1, 2009. [Online]. Available: https://spectrum.ieee.org/25-microchips-that-shook-the-world  
  
[3] H. Camenzind, "Redesigning the 555 timer," IEEE Spectrum, vol. 34, no. 9, pp. 80-85, Sept. 1997, doi: 10.1109/6.619384.  
  
[4] Texas Instruments, "NE555 Precision Timers," NE555 datasheet, Sept. 1973 [Revised June 2024]. [Online]. Available: https://www.ti.com/lit/ds/symlink/ne555.pdf  
  
[5] IC Components, "Timing Integrated Circuit: Design, Operating Modes and Parameters," IC Components Blog, Jan. 12, 2024. [Online]. Available: https://www.ic-components.com/blog/timing-integrated-circuit-design,operating-modes-and-parameters.jsp  
  
[6] "LED Flasher Circuit using 555 Timer," Circuits DIY, Aug. 31, 2023. [Online]. Available: https://www.circuits-diy.com/led-flasher-circuit-using-555-timer/  