# Bluetooth communication

Arduino communicates with a mobile application created with the use of Android Studio, written in Java language. Bluetooth communication is established using android.bluetooth API. In the application, user is able to choose the device they want to connect with and then exchange with it desired information.

![image](https://user-images.githubusercontent.com/44550873/114898930-d54b1680-9e12-11eb-83b4-4c7dbf1929cf.png)

The first activity allows the user to see all available BT devices from which they can obtain their MAC address, necessary for connecting to the device.

![image](https://user-images.githubusercontent.com/44550873/114898958-dc722480-9e12-11eb-902a-247007abf4cd.png)

If the Bluetooth is switched off on the mobile device on which the application is run, user will be presented with a pop-up, asking them to switch Bluetooth on.

![image](https://user-images.githubusercontent.com/44550873/114898980-e3993280-9e12-11eb-8892-5f87a22f9d3f.png)

On button click, user can see all devices that are paired with their mobile device. Those devices are then added to the list, from which user can choose a particular device, with which they want to connect via Bluetooth. After choosing the device, it’s MAC address is passed on to the next activity.

![image](https://user-images.githubusercontent.com/44550873/114899012-eac04080-9e12-11eb-8e44-49f44b9e17c5.png)

![image](https://user-images.githubusercontent.com/44550873/114899044-ef84f480-9e12-11eb-83de-34aad8c7472e.png)

In the new activity, user sees a spinner clock, from which they can choose an hour. After clicking the ‘+’ button, the chosen time is saved as an alarm and proper string with corresponding data is sent to the Arduino device, encoded and stored, to start alarm on matching its time with the one stored as the alarm.
This activity also presents the other way of communicating, fetching the weather data from the Arduino humidity and temperature sensor (module DHT11) in a parallel thread to allow continuous data streaming.

![image](https://user-images.githubusercontent.com/44550873/114899100-f7449900-9e12-11eb-9f71-6e7c7cade508.png)

Right after creating the new activity, it tries to establish a Bluetooth connection, working in the background. If the user tries to send data before the abovementioned connection is set, a proper message is being shown and they can try to send data again. 

![image](https://user-images.githubusercontent.com/44550873/114899131-fd3a7a00-9e12-11eb-9005-847bb06d826b.png)

This function is listened to by the ‘+’ button. It’s sending the data (String containing time in HH:MM format) through the Bluetooth client RFCOMM socket. Each byte of the string is send one at a time, and is received the same way on the server socket of the HC-05 module.

![image](https://user-images.githubusercontent.com/44550873/114899163-03305b00-9e13-11eb-89be-8067a6ee0a17.png)

A new thread is begun right after the clock activity is created. This thread continuously fetches data sent from the Arduino device, one byte at the time. To provide the user with a readable form of data, each weather communicate is sent with a special flag at the beginning.
To ensure that the whole communicate has been delivered as a whole, the activity fetches double the amount of bytes needed to encode the entire message before attempting to encode it. After that, its matched with a regex that searches for the flag and reads the desired data. 
This data is displayed on the screen, allowing the user to see current time (coming from a RTC clock) and weather data (coming from an DHT11 module).
