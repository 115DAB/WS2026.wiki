# Butterworth Filter 

## **Introduction and History** 
$\quad$ Filters are an essential part of electronic circuits, serving as the fundamental mechanism for controlling the frequency spectrum of a signal. Whenever a signal is measured, converted, or processed, a filter is used to eliminate the undesired part of the signal and keep the wanted part. In theory, an ideal filter would be a rect function in the frequency domain, passing signals perfectly up to a cutoff point and rejecting everything beyond it. However, in real life, such harsh transitions do not exist. Instead, people have to design filters with soft “roll-offs”, where compromises - such as steepness of the roll-off versus the consistency of the passband gain - have to be made.  

$\quad$ As an example, the Butterworth filter is a type of filter optimized for performance in the passband. The concept originates from Stephen Butterworth’s article in October 1930, “On the Theory of Filter Amplifiers”.  

$\quad$ At the time, most filters were designed based on the “image-parameter” theory, which often struggled with variations in sensitivity across passband frequencies. Butterworth’s new filter design aimed to address this issue by offering a “uniform sensitivity” for the passband frequencies. He achieved this by deriving a magnitude response that is “maximally flat”. Consequently, the filter exhibits no ripples and maintains a smooth, monotonic roll-off into the stopband. For its implementation, Butterworth proposed cascading simple resonant circuits separated by vacuum tube amplifiers.

## **Mathematical Foundation**

## **Applications**

## **Conclusion**

## **References** 
[1] S. Butterworth, "On the Theory of Filter Amplifiers," *Exp. Wireless & Wireless Eng.*, vol. 7, pp. 536–541, Oct. 1930. [Online]. Available: [https://www.changpuak.ch/electronics/downloads/On_the_Theory_of_Filter_Amplifiers.pdf](https://www.changpuak.ch/electronics/downloads/On_the_Theory_of_Filter_Amplifiers.pdf)