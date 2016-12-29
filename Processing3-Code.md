#Visualization of sensor data through a virtual object
This is basically a modified version of [MPU Teapot for Arduino](https://github.com/jrowberg/i2cdevlib/tree/master/Arduino/MPU6050/examples/MPU6050_DMP6/Processing/MPUTeapot).Now it accepts data from cloud through a CloudMQTT broker instead of serial data.This enables us to map motion from anywhere in the world onto a virtual object.  

Processing is mainly used for visualizing data and rendering it in 2D/3D models.It is similar to Arduino with a setup() and draw() (similar to loop() in Arduino)  

Download the libraries from [Processing libraries](https://github.com/ArunmozhiRajavel/ESP_MotionCapture/tree/master/Processing) and paste in  
> ..\processing-3.2.3\modes\java\libraries  

##Initial Setup
