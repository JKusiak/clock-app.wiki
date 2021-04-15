# LCD Display


![IMG_20210110_160139](https://user-images.githubusercontent.com/44550873/114896756-e2ff9c80-9e10-11eb-8eed-64c97a1fdb74.jpg)

Our project uses LCD display JHD162A SERIES presents text in 2x16 characters layout and each character is 5 x 8 dots. It uses Yellow Green colors and 400HZ frequency. In its documentation it is said that it works properly between -30C and 85C. The LCD is connected to the board via an I2C converter. The bus can work with different devices. The I2C communication is set up with our LCD address (0x27):
![image](https://user-images.githubusercontent.com/44550873/114896890-0296c500-9e11-11eb-884f-ff23ff3ef447.png)


# Real Time Clock


![IMG_20210110_160236](https://user-images.githubusercontent.com/44550873/114897098-383bae00-9e11-11eb-89c4-cd8dc87afe16.jpg)

Our device uses RTC because it completely manages all timekeeping functions such as real-time clock counts seconds, minutes, hours, date of the month, month, day of the week, and year with leap-year compensation valid up to 2100 and has 31 x 8 Battery-Backed General-Purpose RAM to handle all of this functions. It communicates with a microprocessor via Serial Peripheral Interface. Interfacing the DS1302 with a microprocessor is simplified by using synchronous serial communication. Only three wires are required to communicate with the clock/RAM: CE, I/O (data line), and SCLK (serial clock). On hardware the naming convention is as follow:  
CLK - SCLK, Input. SCLK is used to synchronize data movement on the serial interface. It is the clockline of the SPI bus.
DAT - I/O, Input/Push-Pull Output. The I/O pin is the bidirectional data pin for the 3-wire interface. It is the dataline of the SPI bus.
RST - CE, Input. CE signal must be asserted high during a read or a write.
An RTC maintains its clock by counting the cycles of an oscillator – an external 32.768kHz crystal oscillator circuit.


# Passive Buzzer


![IMG_20210110_160259](https://user-images.githubusercontent.com/44550873/114897282-5e614e00-9e11-11eb-8b2b-0eca33699b61.jpg)

It is an electromagnetic speaker, where a changing input signal produces the sound, rather than producing a tone automatically. In order to generate the tone, the AC signal must be sent to the buzzer. The piezoelectric element of the buzzer is made from either a crystal or ceramic material placed in a cylindrical vibration plate. When current is applied to the buzzer it causes the piezoelectric material to contract and expand, setting the plate to vibration, thus emitting sounds.
Changing buzzer’s frequency influences vibration frequency, resulting in the change of the pitch, producing different audible tones. Passive buzzer takes processor-time to generate the sound.
The melody is a set of pitches, which specify the frequency of the note.

![image](https://user-images.githubusercontent.com/44550873/114897357-70db8780-9e11-11eb-9704-72b1c0f205a0.png)

![image](https://user-images.githubusercontent.com/44550873/114897370-746f0e80-9e11-11eb-98da-b5e3f6279912.png)

To play a note we will use the tone() function. tone() can generate on a pin a square wave of a specified frequency (31 - 65535 Hz) and a duration in milliseconds.

![image](https://user-images.githubusercontent.com/44550873/114897402-7cc74980-9e11-11eb-8532-cf554d6b0d02.png)


# Temperature and humidity sensor


![IMG_20210110_160419](https://user-images.githubusercontent.com/44550873/114897500-95cffa80-9e11-11eb-962b-bd7758b08929.jpg)

As for the Temperature and humidity sensor we use the DHT11 module. It joins two functionalities and devices in one module. It has operating voltage between 3.5V and 5.5V and operating current of  0.3mA while measuring and 60uA on standby mode. 
The measurement ranges for the thermometer are from 0C to 50C and for the hygrometer from 20% to 90% and the accuracy is up to ±1C or ±1%. These devices return serial data both 16-bit long. 
The DHT11 calculates relative humidity by measuring the electrical resistance between two electrodes.

For the humidity there is voltage between plates checked; as the voltage in the capacitor changes, the properties of the dielectric change too, and for the temperature the resistance of the NTC thermistors is checked, as the resistivity changes with temperature.
The NTC thermistors are resistors with a negative temperature coefficient, which means that the resistance decreases with increasing temperature.
The DHT11 sensor has four pins, of which two are used to supply voltage from 3.3V to 5.5V (typical power supply is 5V) and one is a signal pin (out).
The humidity and temperature are read using the DHT library, firstly a signal pin is provided, afterwards values can be reached:

![image](https://user-images.githubusercontent.com/44550873/114897664-be57f480-9e11-11eb-89e5-76ffe506f683.png)

![image](https://user-images.githubusercontent.com/44550873/114897695-c4e66c00-9e11-11eb-9f54-86b0515d32ab.png)

![image](https://user-images.githubusercontent.com/44550873/114897709-c879f300-9e11-11eb-8476-a9ba1ffcd3d1.png)