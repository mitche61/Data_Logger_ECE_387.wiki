## Data Logging

Spring 2020

College of Engineering and Computing


Department of Electrical and Computer Engineering

ECE 387 Embedded Systems Designs

Date: March 13th, 2020

### Abstract
In this project we created a simple data logging system using an analog to digital converter IC, a DE2-115 FPGA, an EEPROM IC, and an Arduino Uno microcontroller. This system reads an analog signal produced by a function generator through the ADC using the FPGA, writes it to the EEPROM using the FPGA, and reads it from the EEPROM using the Arduino. The data is then displayed on the Arduino serial plotter.

### Introduction
Data logging is the process of collecting and storing data over a period of time. This has many applications, including allowing the user to analyze specific trends, record data-based events of a system, and track interactions through which data is stored, accessed or modified. Data logging systems are commonly used in embedded systems and experiments, and they are most useful when the collected data is not to be analyzed in real time. In this project we created a data logging system that can read in an analog signal and store it as a digital signal in an EEPROM chip and then read it through the Arduino. This data transmission was accomplished using serial communication, which is the process of sending data sequentially one bit at a time. 

### Discussion of Circuit
To connect the circuit components, we created two schematics, one for writing to the EEPROM and one for reading from the EEPROM. We referenced the data sheets for the ADC and EEPROM to determine the pinouts for each, we referenced the FPGA user manual to determine the pin assignments on the GPIO pins, and we referenced the online source “How to Connect a 24LC256 EEPROM to an Arduino” to determine the pinouts for the Arduino, as the Arduino has SCL and SDA pinouts built into the board. The ADC was relatively simple to wire, VSS was set to the FPGA ground, Vref was set to 5 volts on the FPGA, the chip select pin, SCL pin, serial data input pin, and serial data output pin were all set to FPGA GPIO pins, the channel 0 analog pin was connected to the function generator (the function generator was also connected to common ground), and the channel 1 analog pin was left unconnected. The EEPROM was slightly more complicated, as the circuit changes depending on if we’re writing to the chip or reading from it. For both scenarios, the chip address pins (A0, A1, A2), VSS, and the write protect pins were all connected to common ground. VCC was connected to 5 Volts, the SCL pin was connected to either the Arduino SCL pin or an FPGA GPIO, and the SDA was connected to VCC through a 10 kilohm resistor and to either the SDA pin on the Arduino or an FPGA GPIO. By grounding the chip address and the write protect the chip address was hardwired to [0,0,0] and the write protect was disabled, thereby allowing us the write to the chip. The SDA line requires the 10 kilohm pull-up resistor as the SDA bus is an open terminal drain.

### Discussion of Program for ADC
To control the ADC using the FPGA, we used a github code called “MCP3002 ADC Module” from user “jjcarrier,” please see references for a complete citation. We worked through writing the code ourselves, but eventually decided to simply modify the code we found online so we could focus our efforts on the remaining parts of the project. The final code we used was modified only in the clock generation. As the clock on the FPGA is 50MHz, we simply toggle our generated clock at every eighth positive edge of the 50MHz clock. This creates a 3.215MHz clock as (50MHz/8)/2=3.125MHz. We chose to create this clock as the maximum clock allowed for this IC when the reference voltage is 5V is 3.2MHz. 
This generated serial clock is used to initiate the conversion and to clock out each bit into and out of the ADC. To convert the data, the ADC uses a conventional SAR architecture where the digital output = 1024*Vin/Vref. The ADC communicates using a standard serial protocol.
This timing synchronization was accomplished using a case statement and a counter that counted on the generated SCL. Each change on the data in line and the chip select occurs on the negative edge of the SCL per the data sheet. 
To sample the analog data and latch onto it we use a similar method, however it samples data on the positive edge of the clock and only on the 6th through 15th cycles. At the end of each sampling process we store the sampled data in the data out variable. 
Using this code and these principals we successfully converted the analog signals to digital. The complete code for this section can be found in Appendix A.
 
### Discussion of Program for Writing to EEPROM from FPGA
Writing to the EEPROM was arguably the most difficult part of creating this data logging system. We consulted the EEPROM’s data sheet and ascertained that the EEPROM supports a bidirectional two-wire bus (serial address/data/I/O, SDA) and data transmission protocol. This bus is controlled by a parent device (in our system, when writing, this is the FPGA). The parent device also generates the serial clock (SCL), controls bus access, and generates start and stop conditions while the EEPROM IC is a child. The SDA bus, as described in the data sheet, has the following requirements: data transfer may only be initiated when the bus is not busy, a high-to-low transition of the SDA while the SCL is high determines a Start condition, a low-to-high transition of the SDA while the SCL is high determines a Stop condition, the data on the SDA line must change during the low period of the SCl signal, and each receiving device is obliged to generate an acknowledge signal after receiving each byte. When writing to the EEPROM, the SDA must adhere to the following sequence: start bit, four bit control code, chip select bits (A0, A1, A2), read/write bit, acknowledge, don’t care, address high byte, acknowledge, address low byte, acknowledge, data byte, acknowledge, stop bit, repeat. 
For our system, we assigned the chip address to [0,0,0] (because the physical output pins are grounded). The read/write bit is assigned to zero for the write case and we left the SDA line low during the “don’t care” bit. During the acknowledge bits we also left the SDA line low and ignored the acknowledge pulse being sent back from the chip, as the reception of the acknowledge signal is not relevant for successful data transmission/reception. To implement this desired behavior of the SDA in-sync with the SCL, we generated another clock four times as fast as the generated SCL (SCLx4 clock), and drove the SDA line either high or low based on this SCLx4 clock. This allowed us to change the SDA line while the SCL was high for the stop and start conditions and to change the SDA line while the SCL was low for all other cases. 
To write multiple bytes we simply loop through the SDA combinational block (shown partially in Image 10) until the all addresses are full. Two additional small components of writing to the EEPROM are waiting in the stop bit for five milliseconds, as the maximum write cycle time is five milliseconds, and the increasing address we’re writing to after writing each byte. We implement the wait time by simply increasing the count after the stop bit, and we increment the address after each stop bit. Using this code and these principals we successfully wrote to our EEPROM using the FPGA as the parent and the EEPROM as the child. 

### Discussion of Program for Interfacing ADC and EEPROM
After writing our programs to successfully read data through the ADC and to write to the EEPROM separately, we combined them using a top module. Our “DataLogger” module instantiates the ADC and EEPROM modules, writes data to the EEPROM if the EEPROM is not full and if the EEPROM is ready for the data to change (denoted by flags from the EEPROM module). Using this code and these principals we were successfully able to write the data sampled from the ADC directly to the EEPROM. 

### Discussion of Program for Reading from EEPROM to Arduino
To read from the EEPROM to the Arduino, we modified the module “EL-LAB_EEPROM” from the Github repository “El Lab de Electro.” The original program also featured writing and erasing abilities, which we deleted, and we adjusted the display format and the number of byte to write to better align with our ADC and EEPROM FPGA code. The Arduino code uses an eeprom.h library, which in turn uses the wire.h library.

### Conclusion
We successfully logged the analog signal to the EEPROM as digital data and read it from the Arduino. Videos documenting this are included in the links included in the email submission.

### References
ADC Datasheet: https://drive.google.com/drive/u/0/folders/14wHycvmXSRqwVJykvtlPjLfX9GnokpCU
EEPROM Datasheet: https://drive.google.com/drive/u/0/folders/14wHycvmXSRqwVJykvtlPjLfX9GnokpCU
FPGA User Manual: https://drive.google.com/drive/u/0/folders/14wHycvmXSRqwVJykvtlPjLfX9GnokpCU
ADC Github: https://gist.github.com/jjcarrier/2590386
Arduino Read/Write/Erase Github: https://github.com/EL-LAB/EL-LAB_EEPROM_24LC256_Arduino_Library
Wiring EEPROM to Arduino: http://www.learningaboutelectronics.com/Articles/24LC256-EEPROM-circuit-with-an-arduino.php

