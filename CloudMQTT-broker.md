#CloudMQTT
 CloudMQTT is a cloud based MQTT broker which enables remote access of data thorugh internet.Please look into the documentation for detailed explanation of setting up an account [CloudMQTT](https://www.cloudmqtt.com/docs.html).  

##Data Management  
We will be using CloudMQTT to manage two catgories of data  
1. Firmware update flag  
2. MPU6050 Quaternion data  

###Firmware update flag  

This data manually published to the topic "firmwareupdate" channel by the developer once a new firmware is hosted in the server.As soon as this flag data is published the callback function in all subscribed functions will be triggered.In this example if '1' is the published data it means that a new firmware update is available for download from the server(Amazon S3). 

Once firmware update is done successfully '2' is published in the same topic which means update was successful.  
  
###MPU6050 Quaternion data 

The sensor data is in string format published from ESP8266 everytime it detects a change is position or orientation.But since I'm using a free account there is a limitation on the rate at which data can be published to the broker.This results in a noticeable lag in the motion translation.This can be improved a lot if we can host our own MQTT broker online thereby removing the data publish rate limitation 


