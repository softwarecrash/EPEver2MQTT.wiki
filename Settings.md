# Device Settings
| Setting | Description |
|--------------------------|---|
| Device Name              | Displayed on the Main page. Also used for the hostname in your network  |
| Device Quantity          | The amount of connected Devices  |

# MQTT Settings
| Setting | Description |
|--------------------------|---|
| MQTT Server              | IP-Address of the MQTT Broker  |
| MQTT Port                | Port of the MQTT Broker. Default should be 1883  |
| MQTT User                | MQTT Username, leave empty if not needed  |
| MQTT Password            | MQTT Password, leave empty if not needed  |
| MQTT Topic               | The topic where we should publish the data to  |
| MQTT Refresh             | Send-Interval for the MQTT data in seconds  |
| MQTT Data Trigger        | Path to other MQTT path, when this path is published, the device send instant new Data  |
| MQTT Json Style          | Send the data json formatted instead of the classic style  |