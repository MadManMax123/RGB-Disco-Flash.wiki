# Requirements

## USB-B male to USB-C male data cable
USB-B is the data transfer medium for Arduino UNO R3. It has to be connected to a UNO's silver USB-B data transfer cable. The USB-A is to be connected to the PC. This cable is used for the data transfer of the code.

## 12V AC Adapter
The 12V AC adapter is used to power the Arduino board using an AC mains power supply. The input voltage is usually around 220 ACV at 50Hz. It is connected to the black port beside the data transfer port.

## Arduino UNO R3
It is the third Revamp of the Arduino Uno family of boards. A legitimate version of the Arduino UNO R3 has a long ATmega328P processor. I have for you below the specifications of a legal and original version of an Arduino UNO R3.
> *The Operating Voltage of the Arduino is 5V
> *The recommended input voltage ranges from 7V to 12V
> *The Arduino has one reset button which re-runs the inputted program.
> *The input voltage (limit) is 6V to 20V
> *DC Current for each I/O Pin is 20 mA
> *DC Current used for 3.3V Pin is 50 mA
> *32 KB Flash Memory where the boot loader uses 0.5 KB memory
> *32 KB SRAM
> *1 KB EEPROM
> *16 MHz CPU clock speed
> *4 Inbuilt LEDs
> *Dimensions of the Arduino are 68.6 mm X 53.4 mm
> *The weight of the Arduino board is 25 g

The following are the pins on an original and legal Arduino UNO R3.
> * 14 Digital input and output pins 
> * 6 Digital PWM input & output pins (D3, D5, D6, D9, D10, D11)
> * 6 Analog input pins (A0-A2)
> * 3 ground pins (GND)
> * 1 pin to provide an external reference voltage for the analog-to-digital conversion of inputs to the analog pins (AREF)
> * SDA pin for synchronisation of I2C Serial Data
> * SCL pin for synchronization of I2C Serial clock 
> * IOREF pins for voltage reference for on which the microcontroller operates.
> * 3.3V pin for receiving 3.3v of voltage
> * 5V pin to receive 5v of voltage
> * RES pin to digitally restart the program execution from the beginning.
> * The ISCP connections in the Arduino are used for synchronization in an I2C network between master and slave devices. They are used with SDA and SCL pins. They are:
>> * MISO (Master Inn Slave Out) 
>> * 5V (5V output)
>> * SCK (Clock from master to slave)
>> * MOSI (Master Out Slave In)
>> * RESET (Restart program execution with active LOW)
>> * GND (Ground)

## Jumper wires
If we use a breadboard, we would have to connect the RGB to the breadboard and we would only need male-to-male jumper wires.

## Breadboard
This is not necessary but be sure to use female-to-male if you don't.

