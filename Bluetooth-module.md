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