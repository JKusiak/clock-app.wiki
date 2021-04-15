# LCD Display


![IMG_20210110_160139](https://user-images.githubusercontent.com/44550873/114896756-e2ff9c80-9e10-11eb-8eed-64c97a1fdb74.jpg)

Our project uses LCD display JHD162A SERIES presents text in 2x16 characters layout and each character is 5 x 8 dots. It uses Yellow Green colors and 400HZ frequency. In its documentation it is said that it works properly between -30C and 85C. The LCD is connected to the board via an I2C converter. The bus can work with different devices. The I2C communication is set up with our LCD address (0x27):