#Initial Setup
All required variables and constants are initialised for various functionalities such as connecting to CloudMQTT,setting up serial transmission,setting up DMP,and ESP based mqtt client with callback function
First DMP is initialized through I2C communication and ESP is connected to WiFi router with internet access so as to connect to CloudMQTT broker

#Loop  

There are two main functions that will be executed in the loop  

1) Check for firmware update  
2) Send sensor data to CloudMQTT   

##Firmware Update  
When the loop executes for the first time mqtt client will connect to the cloudmqtt broker and subscribe to "firmwareupdate" topic.The data available at this topic sets/clears the "updateFirmware" flag.  
During subsequent executions only if the updateFirmware flag is true the ESPhttpUpdate.update command will be executed.The bin file will be downloaded from the given url in the update command and ESP will be updated with the new firmware.Now a small modification has to made in the ESP8266httpUpdate.cpp file so as to suit our application.Comment out the ESP.restart() code inside the file and we are going to restart only in case of a successful update after publishing to ClouMQTT to change the status  

The update functions returns status code of the update.On successful update we publish data to "firmwareupdate" topic to indicate update is successfully completed and updateFirmware flag is cleared.Now ESP is restarted and the new firmware will come into effect  

So every time a new firmware update is available it'll be decided by the data published in "firmwareupdate" topic else no update happens and it moves to the main user program part  

This code should not be modified other than modifying the firmware hosted url.All user code and modifications should be done inside program() function

##Sensor data to CloudMQTT   
Sensor data is received in form of Quaternion output. CloudMQTT library accepts only string values to be published.So each of the 4 values in the quaternion object is converted and appended to a string and published everytime to "sensorData" topic.
  
Look into [Using i2cdevlib for MPU6050](https://www.i2cdevlib.com/devices/mpu6050#source) for internal workings of the DMP and i2cdevlib library

 

