# Basics of the 555 Timer
## Introduction and History
### Development and Origin
The 555 timer was developed by Swiss engineer Hans Camenzind for a Signetics project in 1971. The design originated from Camenzind's previous work in 1968, on a Phase-Locked Loop (PLL) circuit. He developed a temperature and voltage independent oscillator that became the core of the 555 timer.

During the 1970 recession, Signetics had cut off more than half their staff and halted development of the PLL. However, to avoid a salary cut Camenzind had negotiated to work independently to reshape his oscillator design into a broadly applicable timing device, which we now know as the 555 Timer. When Camenzind had originally pitched his idea, the engineering department had dismissed his concept; claiming that similar timing systems were already possible using existing components. However, the marking manager, Art Fury had recognized the potential that others overlooked, and his support kept the project alive.

### Designing Refinements
Originally, the 555 Timer required 9 pins, however in the summer of 1971, Camenzind had a breakthrough, switching out the constant current source required for a basic resistor. Doing so had trimmed the number of pins required from 9 to 8; thus fitting in the standard 8-pin DIP package. By October of 1971, the final prototypes were completed, and the chip was released under two versions: NE555 for the plastic package, and SE555 for the metal package. After being released to the public, it was an immediate hit, and by 1972, production had spread across 12 different firms.

### The "555" Naming Myth
Despite popular thought, the name "555" doesn't come from the three 5 kΩ resistors used in the internal voltage divider. Camenzind later stated that the name came from the marketing manager, Art Fury. The digits 555 stuck by chance, since Fury thought that 555 was a memorable number that would be memorable and sell well. 
## Internal Architecture
<img width="629" height="387" alt="image" src="https://github.com/user-attachments/assets/c6b64627-fcdb-480c-9479-d95ae30615f5" />  

source: https://www.ti.com/lit/ds/symlink/ne555.pdf
talk about the circuit itself; what its made of
## Pin Configuration
<img width="575" height="339" alt="image" src="https://github.com/user-attachments/assets/6b54ced8-a640-4cf1-b4fc-01313e2dac67" />  

Here, we will talk about the 8-pin DIP package, since it is the more common version of the IC. 

**Pin 1 (GND):** Ground reference voltage (0 V) for the chip. All voltage measurements are referenced relative to this pin.  

**Pin 2 (Trigger):** This pin starts the timing signal, and is connected to the inverting input of the lower comparator within the chip. When the voltage goes under 1/3 VCC, the inner flip-flop activates, pushing pin 3 into a high state.  

**Pin 3 (Output):** This is the result of the timer's logic state. Output is in a "totem-pole" configuration, meaning it can both push current out and pull current in. The common bipolar 555 stands apart from most logic ICs, since it can supply or absorb as much as 200 mA, allowing it to drive many components without an extra transistor. Typically, this stays near 0V at its low state, or VCC-1.7V (due to internal transistors).  

**Pin 4 (Reset):** This pin bypasses all other pin conditions, immediately pulling the output to low. This pin is active when the pin is below 0.7V (an active low). If this pin isn't being actively used, it should be connected to VCC. Left floating, it could capture stray signals, triggering unintended resets, causing instability.  

**Pin 5 (Control Voltage)** This pin allows direct access to the internal 2/3 VCC voltage divider point. Applying an external voltage shifts the trigger voltage, shifting the timing behavior. This allows for Pulse Width Modulation (PWM) or Frequency Modulation (FM), turning the 555 into a voltage-controlled oscillator (VCO). However, in most applications, this pin is connected to ground through a 10 nF capacitor, filtering out power supply noise.   

**Pin 6 (Threshold)** The threshold pin detects when the timing cycle should end. Once the voltage exceeds 2/3 VCC, the flip-flop resets, and as a result the Output (Pin 3) goes to Low and the Discharge (Pin 7) activates.  

**Pin 7 (Discharge)**  This pin provides a path to discharge the timing capacitor, and is internally connected to the open-collector of a transistor. When the transistor is off (open circuit), the capacitor charges, and when the transistor is on (shorted to ground), the capacitor discharges rapidly to ground. Essentially, this pin acts as a switch to ground and is synchronized with Pin 3 (Output). The main difference between the two pins is that Pin 3 pushes voltage out, whereas Pin 7 pulls current in.  

**Pin 8 (Supply Voltage)** Pin 8 functions as the positive power supply terminal. Standard 555 timers operate somewhere between 4.5V and 15V, with some CMOS types operating as low as 1V. However, when the output switches, it can draw a massive spike of current, and thus a bypass capacitor is important to Pin 8 and Pin 1 to stabilize the power supply voltage during these spikes.  
## Modes of Operation
### Monostable  
There is one stable state, which is usually low.  
It requires an external trigger signal to leave the stable state.  
In response to a trigger input, the circuit outputs a single output pulse, whose duration is set by the product of a single resistor and capacitor network.  
The output of the circuit stays in the low state until there is a trigger input, hence the name "monostable" meaning "one stable state". This type of circuit is ideal for use in a "push to operate" system for a model displayed at exhibitions. A visitor can push a button to start a model's mechanism moving, and the mechanism will automatically switch off after a set time.

1. Assume the starting point is $Q=0$, and $\overline{Q}=1$. Since $\overline{Q}$ is connected to the base of the NPN, the BJT is on, shorting out the capacitor. The voltage divider branch ($V_{cc}$-R’-R’-R’-GND) sets the initial status of both comparators inputs.  
For the top comparator: its inverting input is connected to the node between upper R’ and middle R’. This gives $V^-=\frac{2}{3}V_{cc}$. The non-inverting input is connected to the node between R and C. As the capacitor is shorted, $V^+=0$. Since $V^+<V^-$, the output of this comparator is 0, which is connected to the Reset (R) of the SR latch. Therefore, $R=0$.  
For the bottom comparator: its inverting input is connected to the trigger signal, which is an active low signal. In this case, the triggering is not active yet, thus $V^-=V_{cc}$. The non-inverting input is connected to the node between the middle R’ and the bottom R’. By voltage divider, $V^+=\frac{1}{3}V_{cc}$. Since $V^+<V^-$, the output of this comparator is 0, which is connected to the Set (S) of the SR latch. Therefore, $S=0$.

As analyzed above, the stable status is $S=0$, $R=0$, $Q=0$.

2. Now, set trigger input to 'low' for a short time. The voltage level at inverting input of the bottom comparator goes down quickly from $V_{cc}$ to the 'low' voltage. This 'low' voltage is constrained to be less than $\frac{1}{3}V_{cc}$ (the voltage level of $V^+$ of bottom comparator), so that it effectively triggers the flip of the bottom comparator’s output. At this instant, for the bottom comparator: $V^-<\frac{1}{3}V_{cc}=V^+$, it outputs 1, so $S=1$. For the top comparator, $V^-=\frac{2}{3}V_{cc}$ (voltage divider), $V^+=0$, so $R=0$.  
$S=1$, $R=0 \rightarrow Q=1$, $\overline{Q}=0$. $\overline{Q}=0$ turns off the transistor. Now, the capacitor plays a role in $V_{cc}$-R-C-GND loop. Therefore, the capacitor starts to be charged. Remember that the voltage across it, $V_c$, is fed into the non-inverting input of the top comparator, whose inverting input is constantly $V^-=\frac{2}{3}V_{cc}$. If there were not this comparator, capacitor would charge up to $V_{cc}$. Now it can only charge up to $\frac{2}{3}V_{cc}$.

3. As soon as $V_c$ grows to $\frac{2}{3}V_{cc}$, for the top comparator, $V^+=V_c$, $V^+\ge V^-$. So the output of the top comparator is 1. That is, $R=1$. Since the trigger signal has been back to high level ($V_{cc}$), for the bottom comparator, $V^-=V_{cc} > V^+=\frac{1}{3}V_{cc}$. Its output is 0, so $S=0$.  
$S=0$, $R=1 \rightarrow Q=0$, $\overline{Q}=1$. Transistor turns on again, and capacitor is shorted; trigger signal is high. Now everything turns back to the stable state $S=0$, $R=0$, $Q=0$, waiting for the next active low trigger signal to come.

The output is connected to $Q$. That is, the output pulse is the pulse of $Q$, whose duration is the time $V_c$ increases from 0 to $\frac{2}{3}V_{cc}$. In other words, the pulse width is determined by the charging time of C, which depends on the RC circuit.

$$V_c = V_{cc}\left(1-e^{{-} \frac{t}{RC}}\right)=\frac{2}{3}V_{cc}$$

$$T=RC\ln(3)$$

It should be noticed that the trigger width should be narrow (shorter than $T$).  
In conclusion, a trigger signal is utilized to create a pulse, whose duration is determined by R and C values, which the user can control.



### Astable
There is no stable state in astable mode.  
It does not require any external trigger signal to operate.  
The circuit continuously switches between high and low output states automatically.  

In this mode, the capacitor repeatedly charges and discharges between two threshold levels, $\frac{V_{cc}}{3}$ and $\frac{2V_{cc}}{3}$. The output is a continuous square wave, whose period is determined by two resistors and one capacitor network. Because the circuit never stays in one fixed state, it is called “astable”, meaning “without a stable state”.  

1. Assume the starting point is $Q=0$, and $\overline{Q}=1$.  
Since $\overline{Q}$ is connected to the base of the NPN, the BJT is on, shorting out the capacitor. Therefore, $V_c=0$. The voltage divider branch ($V_{cc}$-R’-R’-R’-GND) sets the reference levels for both comparators.  

For the top comparator: its inverting input is connected to the node between upper R’ and middle R’. This gives $V^-=\frac{2V_{cc}}{3}$. The non-inverting input is connected to the capacitor node. Since $V_c=0$, $V^+=0$. Because $V^+<V^-$, the output of this comparator is 0, which is connected to the Reset (R) of the SR latch. Therefore, $R=0$.  

For the bottom comparator: its non-inverting input is connected to the node between the middle R’ and bottom R’. This gives $V^+=\frac{V_{cc}}{3}$. Its inverting input is connected to the capacitor node. Since $V_c=0$, $V^-=0$. Because $V^+>V^-$, the output of this comparator is 1, which is connected to the Set (S) of the SR latch. Therefore, $S=1$.  

$S=1$, $R=0 \rightarrow Q=1$, $\overline{Q}=0$.  

Therefore, this condition cannot remain. The circuit immediately flips state, showing that there is no stable status.  

2. Now $Q=1$, $\overline{Q}=0$.  

$\overline{Q}=0$ turns off the transistor. The capacitor is no longer shorted. Now it plays a role in the $V_{cc}$-R1-R2-C-GND loop. Therefore, the capacitor starts to be charged through R1 and R2.  

Remember that the voltage across it, $V_c$, is fed into both comparators. The bottom comparator compares $V_c$ with $\frac{V_{cc}}{3}$, and the top comparator compares $V_c$ with $\frac{2V_{cc}}{3}$.  

As long as $\frac{V_{cc}}{3} < V_c < \frac{2V_{cc}}{3}$:  
For the bottom comparator: $V^-=V_c > V^+=\frac{V_{cc}}{3}$, so its output is 0. Therefore, $S=0$.  
For the top comparator: $V^+=V_c < V^-=\frac{2V_{cc}}{3}$, so its output is 0. Therefore, $R=0$.  

$S=0$, $R=0 \rightarrow Q$ remains 1.  

If there were not the top comparator, the capacitor would charge up to $V_{cc}$. Now it can only charge up to $\frac{2V_{cc}}{3}$.  

3. As soon as $V_c$ grows to $\frac{2V_{cc}}{3}$  
For the top comparator: $V^+=V_c \ge V^-=\frac{2V_{cc}}{3}$. Therefore, its output becomes 1. That is, $R=1$.  
For the bottom comparator: since $V_c > \frac{V_{cc}}{3}$, $V^->V^+=\frac{V_{cc}}{3}$, so its output remains 0. Therefore, $S=0$.  
$S=0$, $R=1 \rightarrow Q=0$, $\overline{Q}=1$.  
The transistor turns on again. Now the capacitor is discharged through R2 to ground.  

4. During discharging  
The capacitor voltage decreases from $\frac{2V_{cc}}{3}$ toward 0.  
As long as $V_c > \frac{V_{cc}}{3}$:  
For the bottom comparator: $V^->V^+=\frac{V_{cc}}{3}$, so $S=0$.  
For the top comparator: $V^+<V^-$, so $R=0$.  
Thus $Q$ remains 0 while the capacitor is discharging.  

5. As soon as $V_c$ decreases to $\frac{V_{cc}}{3}$  
For the bottom comparator: $V^-=V_c \le V^+=\frac{V_{cc}}{3}$. Therefore, its output becomes 1. That is, $S=1$.  
For the top comparator: since $V_c < \frac{2V_{cc}}{3}$, $R=0$.  
$S=1$, $R=0 \rightarrow Q=1$, $\overline{Q}=0$.  
The transistor turns off again, and the capacitor starts charging.  

Now everything repeats automatically. There is no stable state. The output keeps oscillating.  

6. Output waveform and period  
The output is connected to $Q$. That is, the output waveform is the waveform of $Q$.  

The high duration is the time $V_c$ increases from $\frac{V_{cc}}{3}$ to $\frac{2V_{cc}}{3}$ during charging through R1 and R2:  

$$V_c = V_{cc} - \left(V_{cc} - \frac{V_{cc}}{3}\right) e^{-t/((R_1+R_2)C)}$$  

Solving for $V_c = \frac{2V_{cc}}{3}$ gives:  

$$T_{high} = (R_1+R_2)C \ln(2)$$  

The low duration is the time $V_c$ decreases from $\frac{2V_{cc}}{3}$ to $\frac{V_{cc}}{3}$ during discharging through R2:  

$$V_c = \frac{2V_{cc}}{3} e^{-t/(R_2C)}$$  

Solving for $V_c = \frac{V_{cc}}{3}$ gives:  

$$T_{low} = R_2 C \ln(2)$$  

Therefore,  

$$T = T_{high} + T_{low} = (R_1 + 2R_2) C \ln(2)$$  

$$f = \frac{1}{(R_1 + 2R_2) C \ln(2)}$$  

In conclusion, astable mode continuously generates a square wave. The oscillation is determined by the charging and discharging of the capacitor between $\frac{V_{cc}}{3}$ and $\frac{2V_{cc}}{3}$, and the period is controlled by R1, R2, and C.  



### Bistable
There are two stable states in bistable mode.  
It does not require any capacitor.  
The output remains in one state until an external signal forces it to change.  
In this configuration, the 555 timer behaves like an SR latch with two threshold levels, $\frac{V_{cc}}{3}$ and $\frac{2V_{cc}}{3}$. Because it has two stable states, it is called “bistable”.  

1. Assume the starting point is $Q=0$, and $\overline{Q}=1$.  
The voltage divider branch ($V_{cc}$-R’-R’-R’-GND) sets the reference levels:  
Top comparator reference: $\frac{2V_{cc}}{3}$  
Bottom comparator reference: $\frac{V_{cc}}{3}$  

If both inputs are inactive:  
For the top comparator: $V^+ < \frac{2V_{cc}}{3}$, so $R=0$.  
For the bottom comparator: $V^- > \frac{V_{cc}}{3}$, so $S=0$.  

$S=0$, $R=0 \rightarrow Q$ remains 0.  
This is a stable state.  

2. Apply a trigger signal (Set operation)  
Now apply a low signal to the trigger input (bottom comparator). The voltage at its inverting input goes below $\frac{V_{cc}}{3}$.  
For the bottom comparator: $V^- < V^+=\frac{V_{cc}}{3}$, so its output becomes 1. That is, $S=1$.  
For the top comparator: unchanged, $R=0$.  

$S=1$, $R=0 \rightarrow Q=1$, $\overline{Q}=0$.  

After the trigger returns to high level, $S$ goes back to 0. But $Q$ remains 1.  
Therefore, this is another stable state.  

3. Apply reset signal  
Now apply a high signal to the threshold input (top comparator), making its non-inverting input higher than $\frac{2V_{cc}}{3}$.  
For the top comparator: $V^+ \ge V^-=\frac{2V_{cc}}{3}$, so its output becomes 1. That is, $R=1$.  
For the bottom comparator: unchanged, $S=0$.  

$S=0$, $R=1 \rightarrow Q=0$, $\overline{Q}=1$.  

After the reset signal is removed, $R$ returns to 0.  
$S=0$, $R=0 \rightarrow$ Hold. $Q$ remains 0. Back to the first stable state.  

In conclusion, bistable mode turns the 555 timer into a simple flip-flop. It has two stable states, and the output changes only when an external trigger or reset signal forces it to switch.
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