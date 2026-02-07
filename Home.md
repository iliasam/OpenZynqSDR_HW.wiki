Welcome to the OpenZynqSDR_HW wiki!

Changing main clock frequency (ADC clock) in the Vivado project.
My current frequency value is 40 MHz.

# CIC modules
You need to change decimation ratio of two CIC modules:
* CIC1 (rx_cic_1), decimation ratio is 238 for 40MHz
* CIC2 (rx_cic2), decimation ratio is 14 for 40MHz
<img  height="400" alt="image" src="https://github.com/user-attachments/assets/3513c305-1216-4223-8572-2f0fbd942d55" />

  
40MHz / 238 / 14 = 12004.802 Hz, this is sound sampling frequency.

So, if you want to change your frequency, you will need to calculate similar values.
For example, 62500000 / 248 / 21 = 12000.768 Hz

## CIC1:
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/61573ba7-902a-4683-9d8c-fc195b70dbcf"/>   
You will need to change "Fixed Or Initial Rate" to your value (like 248).  
After that you need to confirm that "Output Data Width" is set to 32bit - it can be recalculated after changing "Fixed Or Initial Rate".
  
You can change "Input Sample Frequency" and "Clock frequency" here for better optimization, but it is not strictly necessary.

## CIC2:

