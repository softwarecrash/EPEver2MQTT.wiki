For Classic MQTT Mode, Modify the ```EP_x/DeviceControl/LOAD_STATE``` DataPoint with ```true``` or ```false```

For Json mode, just send 

```{"EP_1":{"LiveData":{"LOAD_STATE":true},},}``` 

or 

```{"EP_1":{"LiveData":{"LOAD_STATE":false},},}```

when you have more than one device connectet add the device name in the json string