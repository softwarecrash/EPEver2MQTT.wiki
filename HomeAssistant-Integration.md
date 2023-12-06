The integration of EPEver2MQTT in HomeAssistant has changed fundamentally. SoftWareCrash and Jarnsen did a Discover together. This means that no entries are required in the configuration.yaml to create the sensors.

# Requirements:


**1. MQTT broker installed in HomeAssistant**

https://youtu.be/44vWgvT_wQc


**2. EPEver2MQTT must be installed and MQTT configured.**

![image](https://github.com/Jarnsen/EPEver-HA-Discovery-Wiki/assets/15807572/524ef0fd-a454-4441-92b4-8452b32e2188)


**3. There must be data in the WebUI.**


![image](https://github.com/Jarnsen/EPEver-HA-Discovery-Wiki/assets/15807572/f0bdc972-77ab-447f-8716-2f34efd6b528)



# Integration in HomeAssistant:



**1. Check whether data is available in the WebUI!!**


![image](https://github.com/Jarnsen/EPEver-HA-Discovery-Wiki/assets/15807572/ff74152c-a282-4806-b60e-8373a4605cc8)



**2. Go to Settings**


![image](https://github.com/Jarnsen/EPEver-HA-Discovery-Wiki/assets/15807572/59967a8e-e5cd-4595-bb56-68a07adca7a7)

**3. Go to Configure and click HA Discovery on**

![image](https://github.com/Jarnsen/EPEver-HA-Discovery-Wiki/assets/15807572/118102b3-8d03-4c29-987f-87908871915a)

**4. Click Save settings, the ESP will do a reboot**

![image](https://github.com/Jarnsen/Solar2MQTT-Home-Assistant/assets/15807572/d18b0abd-721b-4a93-ab7b-55bbaf254e4b)
![image](https://github.com/Jarnsen/Solar2MQTT-Home-Assistant/assets/15807572/72fa6812-21ff-4800-8757-57f095b33fb3)





# Display in HomeAssistant


**1. As a device in MQTT list**

![image](https://github.com/Jarnsen/EPEver-HA-Discovery-Wiki/assets/15807572/e2529323-ea09-4f5b-bb1c-57806ee80639)
There are so many devices created as EPEvers are connected in series to the ESP. The prerequisite is that the ID was assigned correctly in EPEver and was configured correctly in EPEver2MQTT. According to SoftwareCrash, 6 EPEvers are possible in stable operation.


**2. The device itself**

![image](https://github.com/Jarnsen/EPEver-HA-Discovery-Wiki/assets/15807572/244c1da2-a166-41a6-8f88-e8ef5613d46a)
![image](https://github.com/Jarnsen/EPEver-HA-Discovery-Wiki/assets/15807572/a1aa35bd-d1ec-4a0a-91ac-baa096c38d6b)
![image](https://github.com/Jarnsen/EPEver-HA-Discovery-Wiki/assets/15807572/f53335cf-aeb4-4381-a28f-920a1f247dc8)
![image](https://github.com/Jarnsen/EPEver-HA-Discovery-Wiki/assets/15807572/5364cf4e-5860-4f29-9369-24d9556878b2)




**3. In the dashboard**

![image](https://github.com/Jarnsen/EPEver-HA-Discovery-Wiki/assets/15807572/387ddbf6-c29f-4dd1-8665-f90ce8632ad5)
![image](https://github.com/Jarnsen/EPEver-HA-Discovery-Wiki/assets/15807572/ddce7d6e-0a44-43b9-bd8d-e7a292d830c4)
![image](https://github.com/Jarnsen/EPEver-HA-Discovery-Wiki/assets/15807572/0284f976-feca-43df-88a4-989d21ed025c)

# If there no data in the dashboard, reboot Home Assistant!!!

thanks to @Jarnsen for the work!!!