# ADC
The ADC, which stands for Analog Digital Converter, is used to convert analog signals into digital signals. Analog signals are signals like voltages, sound, light, etc. Digital signals are 1's and 0's. 
ADC Value = (Analog Value/3.3)*4095
You can lower the 3.3 to get a more accurate value according to your needs.
# Serial Communication
Serial communication uses one data cable to transfer data one bit by another in turn. Parallel communication means that the data is transmitted simultaneously on multiple cables. Serial communication takes only a few cables to exchange information between systems, but it takes longer than Parallel communication.

Serial communication generally refers to the Universal Asynchronous Receiver/Transmitter (UART), which has two communication lines. The TX line is responsible for sending data, and the RX line is for receiving data.

![image](https://user-images.githubusercontent.com/12679507/173891886-98973521-90d1-4c20-806d-7c1e4ec4d724.png)

For serial communication, the baud rate on both sides must be the same. Most of the time, the rate is between 9600 and 115200.