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


# Diode LED


![IMG_20210110_174714](https://user-images.githubusercontent.com/44550873/114897867-f101ed00-9e11-11eb-87c1-f9e1799f0672.jpg)

A light-emitting diode (LED) is a semiconductor light source that emits light when current flows through it. The green diode is used to visually signalize the alarm.
The typical green diodes require the voltage about 1,7 V and the current from 5 to 20 mA. The accurate resistor is used to limit the current and avoid burning our LED diode when using higher voltage.
To change light intensity over time, the analog signal is passed to the diode. An analog signal is one that can take on any number of values, unlike a digital signal which has only two values: HIGH and LOW. The Arduino does not have a built-in digital-to-analog converter (DAC), but it can pulse-width modulate (PWM) a digital signal to achieve some of the functions of an analog output. The function used to output a PWM signal is analogWrite(pin, value). When value = 0, the signal is always off. When value = 255, the signal is always on.

![image](https://user-images.githubusercontent.com/44550873/114897938-ffe89f80-9e11-11eb-993e-4ba5e67960c8.png)


# Button


![image](https://user-images.githubusercontent.com/44550873/114898089-1bec4100-9e12-11eb-9418-530215eec692.png)

The button connects parts of the circuit while being pressed but does not connect them in a default mode. It is used in our project to turn off the alarm.


# Potentiometer

It is used to manually adjust the contrast of LCD Display to suit the needs of the user. To use it the user should rotate the grip. Potentiometers work by having a resistive element inside. By rotation of the wiper, the resistance changes causing the contrast adjustment. In our project it is located on the converter using an I2C bus.


# I2C bus


![IMG_20210110_160308](https://user-images.githubusercontent.com/44550873/114898224-345c5b80-9e12-11eb-94f7-a541e2e0717f.jpg)

Full name of this bus is the Inter-Integrated Circuit. It is contained in the converter for the LCD Display and allows for easier connection of both the potentiometer and the screen itself. I2C uses only two wires: SCL (serial clock) and SDA (serial data). 
The bus has two roles for nodes: master and slave. Master node generates the clock and initiates communication with slaves and slave nodes respond when addressed by the master. Each device on the I2C bus has a specific device address to differentiate between other devices that are on the same I2C bus.


# SPI bus


It is contained in the real time clock module.
SPI (ang. Serial Peripheral Interface) is a full-duplex interface, i.e. it is possible to send and receive data simultaneously.
The SPI bus usually consists of four lines. Those are:
* MOSI (master out, slave in) - a line connecting data output from the master and slave inputs
* MISO (master in, slave out) - line connecting slave data output and master input
* SCK (serial clock) - a clock signal that synchronizes circuits on the bus
* CS (chip select) - signal informing the slave about the start of transmission


# Bluetooth module


![IMG_20210110_160205](https://user-images.githubusercontent.com/44550873/114898441-61107300-9e12-11eb-952f-8ac2c26872da.jpg)

Bluetooth connection module is named HC-05. It enables connection between our Arduino clock and Android phone. HC-05 module uses SoftwareSerial class from Software Serial library, it enables the module to assign pins for input, output and set the data rate in bits per second (baud) for serial data transmission. 

![image](https://user-images.githubusercontent.com/44550873/114898501-6ff72580-9e12-11eb-868b-7a39e55dd384.png)

In the setup function which is triggered at the very beginning of the Arduino program, it starts operations of Bluetooth module. 

![image](https://user-images.githubusercontent.com/44550873/114898535-79808d80-9e12-11eb-8afd-0b5dfb1bb5c6.png)

Our program receives the data send by android application using available and read functions. Available function checks how many bytes of information are possible to read, therefore the data is only being read if there is anything send from the phone. Read function loads the data from Bluetooth into our program variables. Additionally reading requires a certain pause of program in order to work properly. This process is performed in the loop part of the program in order to be ready to receive the data throughout the entire time clock is turned on.

![image](https://user-images.githubusercontent.com/44550873/114898582-8604e600-9e12-11eb-81f9-28e378953efc.png)

In order to send data it is mandatory to convert it to char type or at least and array of char as the write function only allows chars as its arguments. When program has data for transfer it sends it character by character using mentioned write function provided by SoftwareSerial library. 

![image](https://user-images.githubusercontent.com/44550873/114898636-974df280-9e12-11eb-9f1d-00c787f36d17.png)