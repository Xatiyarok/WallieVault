Slew rate (SR) is the maximum rate of change of the output voltage

Rising time usually refers to the time it takes for a voltage to rise from 10% to 90% of its peak value.  
Falling time usually refers to the time it takes for a voltage to drop from 90% to 10% of its peak value.

Full Power Bandwidth (FPBW) = SR/2piVp <- maximum frequency at which the amp will not disturb the signal due to its limited slew rate. Vp is the output swing of the amp.

rule of thumb =select an op-amp of an order of magnitude higher than the frequency of the input signal. (e.g for a Vin of 10kHz, select an amp of 100kHz)
![[Pasted image 20260822192405.png]]
![[Pasted image 20260822192417.png]]

For a Vin of 10Khz, it will be slew limited.