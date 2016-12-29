#Visualization of sensor data through a virtual object
This is basically a modified version of [MPU Teapot for Arduino](https://github.com/jrowberg/i2cdevlib/tree/master/Arduino/MPU6050/examples/MPU6050_DMP6/Processing/MPUTeapot).Now it accepts data from cloud through a CloudMQTT broker instead of serial data.This enables us to map motion from anywhere in the world onto a virtual object.  

Processing is mainly used for visualizing data and rendering it in 2D/3D models.It is similar to Arduino with a setup() and draw() (similar to loop() in Arduino)  

Download the libraries available at [Processing libraries](https://github.com/ArunmozhiRajavel/ESP_MotionCapture/tree/master/Processing) and paste in  
> ..\processing-3.2.3\modes\java\libraries  

##Initial Setup
MqttClient object is created and connected to your CloudMQTT account using your credentials.And a callback function is setup which receives sensor data in string format.It is parsed to get the quaternion values and sets the quaternion object

##Draw
The virtual object is in the form of a toy plane made of various shapes forming the front,body,wing and tail.The orientation will be set based on the angles calculated from the quaternion object.  

If you run the program you should see the string data received from CloudMQTT in the console.Once application is started it takes few seconds to come to a stable state.  

The motion will not be as smooth as when done through serial transmission due to limitation of CloudMQTT free account.Once that is overcome the motion capturing and mapping to a virtual object will be in realtime. 