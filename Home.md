#***Welcome to the ESP Motion Capture wiki!***

##Components used:

1) ESP8266 NodeMCU Devkit v1.0  
2) MPU6050 sensor (GY521 board)  
3) Arduino IDE with ESP board manager ([ESP8266 for Arduino IDE](https://github.com/esp8266/Arduino))  
4) i2cdevlib library for arduino ([Installing i2cdevlib library](https://www.i2cdevlib.com/usage))  
5) Jumper wires  
6) Breadboard  
7) Portable power bank  
  

##Block Diagram:
![](https://github.com/ArunmozhiRajavel/ESP_MotionCapture/blob/master/Block%20Diagram.JPG)  
  
  
###ESP8266 NodeMCU Devkit  
A development kit based on ESP8266-12E WiFi chip.Can be easily programmed through Arduino IDE.This project can use any other ESP8266 based board where I2C pins and 2 gpio pins are accesible to the user

###MPU6050 Sensor  
 The MPU 6050 is a 6 DOF (Degrees of Freedom) or a six axis IMU sensor, which means that it gives six values as output. Three values from the accelerometer and three from the gyroscope. The MPU 6050 is a sensor based on MEMS (Micro Electro Mechanical Systems) technology. Both the accelerometer and the gyroscope is embedded inside a single chip. This chip uses I2C (Inter Integrated Circuit) protocol for communication.Internally has a Digital Motion Processor (DMP) which combines accelerometer and gyroscope data and finally determines the yaw/pitch/roll
  
  
  



