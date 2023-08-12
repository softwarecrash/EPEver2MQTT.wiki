The epever project support multiple devices

you can set up the multi device without a extra cable or pc

you must set the device id successively, like 1..2..3..4..

connect the first device alone to the esp
set the device id with the following URL `http://<EPEver2MQTT.local>/set?devid=<1>`

youn will get a message if the state of set de id

then connect the next device alone to the esp and call the url again with the next id number

repeat this until all your devices have uniquey successively device id´s

now you can connect all devices to the esp, connect every RS485 A+ and B+ with the others, and with the esp

at last, set in the settings of the esp the quantity of your devices