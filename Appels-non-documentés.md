```
$ sysbus sah.Device.Information:getVersion
{
    "status": 0,
    "data": {
        "deviceID": "host_AA:BB:CC:DD:EE:FF",
        "softwareVersion": "SG40_sip-fr-3.63.8.1_7.21.3.1",
        "hardwareVersion": "SG_LB4_1.1.0"
    }
}
```

```
$ sysbus sah.Device.Information -model
=========================================== level 0
OBJECT NAME: 'sah.Device.Information'  (name: Information)
function: getSummary (out deviceID, out deviceType, out friendlyName, out manufacturer, out manufacturerURL, out modelDescription, out modelName, out modelNumber, out modelURL, out serialNumber, out UDN, out UPC)
function: getVersion (out deviceID, out softwareDate, out softwareVersion, out hardwareVersion)
--> instances 0
```