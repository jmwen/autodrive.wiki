# IR remote control

![image](https://user-images.githubusercontent.com/12679507/173209633-725560ef-b7fa-468f-ac20-be3ca61e3389.png)

![image](https://user-images.githubusercontent.com/12679507/173209660-f9105461-010e-45e8-867e-7b91d4284840.png)

## PCA9685

The PCA9685 is an I²C-bus controlled 16-channel LED controller optimized for Red/Green/Blue/Amber (RGBA) color backlighting applications [1].

Below is a good example to control PCA9685 by Python.

https://github.com/adafruit/Adafruit_CircuitPython_PCA9685

I2C (Inter-Integrated Circuit, [eye-squared-C](https://en.wikipedia.org/wiki/Help:Pronunciation_respelling_key)), alternatively known as I2C or IIC, is a [synchronous](https://en.wikipedia.org/wiki/Synchronous_circuit), multi-controller/multi-target (controller/target), [packet switched](https://en.wikipedia.org/wiki/Packet_switching), [single-ended](https://en.wikipedia.org/wiki/Single-ended_signaling), [serial communication](https://en.wikipedia.org/wiki/Serial_communication) [bus](https://en.wikipedia.org/wiki/Bus_(computing)) invented in 1982 by [Philips Semiconductors](https://en.wikipedia.org/wiki/Philips_Semiconductors). It is widely used for attaching lower-speed peripheral [ICs](https://en.wikipedia.org/wiki/Integrated_circuit) to processors and [microcontrollers](https://en.wikipedia.org/wiki/Microcontroller) in short-distance, intra-board communication [2]. 

## Pulse-width modulation (PWM) [3]
Pulse-width modulation (PWM), or pulse-duration modulation (PDM), is a method of reducing the average power delivered by an electrical signal, by effectively chopping it up into discrete parts. 

![image](https://user-images.githubusercontent.com/12679507/173208600-e3820615-5c6d-492c-9df9-b759e0417cfc.png)

An example of PWM in an idealized inductor driven by a ■ (blue) voltage source modulated as a series of pulses, resulting in a ■ (red) sine-like current in the inductor. The rectangular voltage pulses nonetheless result in a more and more smooth current waveform, as the switching frequency increases. Note that the current waveform is the integral of the voltage waveform.

Duty cycle

The term [duty cycle](https://en.wikipedia.org/wiki/Duty_cycle) describes the proportion of 'on' time to the regular interval or 'period' of time.

![image](https://user-images.githubusercontent.com/12679507/173208785-22963253-201e-4043-957f-332190c53a75.png)

## Dot product [4]
![image](https://user-images.githubusercontent.com/12679507/173208844-0317350f-977b-4134-94ef-3fdbfbccb8ab.png)

![image](https://user-images.githubusercontent.com/12679507/173208856-416fb1b3-595b-4203-81c5-19b621dbd3d1.png)

Scalar projection

## Cross product [5]
![image](https://user-images.githubusercontent.com/12679507/173208551-bbbc80bb-8c64-405d-bf3c-51e00a8bdeee.png)

![image](https://user-images.githubusercontent.com/12679507/173208516-e9e359d4-335a-4b09-b6c9-061c682271e2.png)

Figure 1. The area of a parallelogram as the magnitude of a cross product


[1] https://www.nxp.com/products/power-management/lighting-driver-and-controller-ics/ic-led-controllers/16-channel-12-bit-pwm-fm-plus-ic-bus-led-controller:PCA9685

[2] https://en.wikipedia.org/wiki/I%C2%B2C

[3] https://en.wikipedia.org/wiki/Pulse-width_modulation

[4] https://en.wikipedia.org/wiki/Dot_product

[5] https://en.wikipedia.org/wiki/Cross_product