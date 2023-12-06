The integration of EPEver2MQTT in HomeAssistant has changed fundamentally. SoftWareCrash and Jarnsen did a Discover together. This means that no entries are required in the configuration.yaml to create the sensors.

# Requirements:


**1. MQTT broker installed in HomeAssistant**

<a href="http://www.youtube.com/watch?feature=player_embedded&v=44vWgvT_wQc" target="_blank">
 <img src="http://img.youtube.com/vi/44vWgvT_wQc/0.jpg" alt="Watch the video" />
</a>


**2. EPEver2MQTT must be installed and MQTT configured.**

![image](https://github.com/softwarecrash/EPEver2MQTT/assets/44615614/783529d4-e7c5-44df-af9e-9f93f9b7f679)


**3. There must be data in the WebUI.**


![image](https://github.com/softwarecrash/EPEver2MQTT/assets/44615614/dc142ef4-a6e0-4bf3-8220-4af75fd04d5f)



# Integration in HomeAssistant:



**1. Check whether data is available in the WebUI!!**


![image](https://github.com/softwarecrash/EPEver2MQTT/assets/44615614/8af5d088-0af5-447b-963c-9890e4f85f91)



**2. Go to Settings**


![image](https://github.com/softwarecrash/EPEver2MQTT/assets/44615614/c956cab6-bb89-48a4-9e74-559b7345c259)

**3. Go to Configure and click HA Discovery on**

![image](https://github.com/softwarecrash/EPEver2MQTT/assets/44615614/ba203b6e-cf19-4b62-a9b4-43f0e2e7382d)

**4. Click Save settings, the ESP will do a reboot**

![image](https://github.com/softwarecrash/EPEver2MQTT/assets/44615614/c7f6cd83-a691-434d-9292-deb0429f2c75)
![image](https://github.com/softwarecrash/EPEver2MQTT/assets/44615614/1a13437d-15d6-45c4-88d3-fe5ef69c071d)





# Display in HomeAssistant


**1. As a device in MQTT list**

![image](https://github.com/softwarecrash/EPEver2MQTT/assets/44615614/2b7e243f-6ec2-4e46-9d8b-5dd908b78217)
There are so many devices created as EPEvers are connected in series to the ESP. The prerequisite is that the ID was assigned correctly in EPEver and was configured correctly in EPEver2MQTT. According to SoftwareCrash, 6 EPEvers are possible in stable operation.


**2. The device itself**

![image](https://github.com/softwarecrash/EPEver2MQTT/assets/44615614/163395c7-989b-451e-b8a1-d73c6321c53a)
![image](https://github.com/softwarecrash/EPEver2MQTT/assets/44615614/b0f5474d-0b30-4b9b-bc04-fc26e7a4fff3)
![image](https://github.com/softwarecrash/EPEver2MQTT/assets/44615614/11bd432c-bff6-46ae-8b6f-b4a520705ab7)
![image](https://github.com/softwarecrash/EPEver2MQTT/assets/44615614/288750b2-75ae-479c-8877-a861bf6f9d89)




**3. In the dashboard**

![image](https://github.com/softwarecrash/EPEver2MQTT/assets/44615614/f98a0caa-cdb6-4987-bbb4-daa41198226a)
![image](https://github.com/softwarecrash/EPEver2MQTT/assets/44615614/879e3ea5-2937-4ac8-be5a-d59118554d20)
![image](https://github.com/softwarecrash/EPEver2MQTT/assets/44615614/223197aa-3e0d-45a9-ae7b-122ae8a98115)

# If there no data in the dashboard, reboot Home Assistant!!!

thanks to @Jarnsen for the work!!!