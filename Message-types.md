## Messages
You must first make a connection to the IoT Hub in order to send any messages. 

## Types:

### Make a Connection
Type | JSON Key | Description
--- | --- | ---
Make a Connection | `makeconnection` | Open a BT connection to a remote device (from Gateway to device)
#### Example JSON:
```JSON
{
   "makeconnection":
      {
         "device":
            {
               "mac": "12:34:56:78:90:AA"
            }
      }
}
```  


***

### Disconnect 
Type | JSON Key | Description
--- | --- | ---
Disconnect | `removeconnection` | Close a BT connection to a remote device (from Gateway to device)
#### Example JSON:
```JSON
{
   "removeconnection":
      {
         "device":
            {
               "mac": "12:34:56:78:90:AA"
            }
      }
}
```

***

### List Connections
Type | JSON Key | Description
--- | --- | ---
List Connections | `listconnected` | Get a list of connected devices with active connections.
#### Example JSON:
```JSON
{
   "listconnected": true
}
```

***

### Enable Scan Mode
Type | JSON Key | Description
--- | --- | ---
Enable Scan Mode | `scan` | Start scanning for near by BT and BLE devices.
#### Example JSON:
```JSON
{
   "scan": true
}
```

***

### Disable Scan Mode
Type | JSON Key | Description
--- | --- | ---
Disable Scan Mode | `scan` | Stop scanning for near by BT and BLE devices.
#### Example JSON:
```JSON
{
   "scan": false
}
```

***

### Discover GATT Services
Type | JSON Key | Description
--- | --- | ---
Discover GATT Services | `discoverallgattservices` | Discover all the GATT services for a specific device.
#### Example JSON:
```JSON
{
   "discoverallgattservices":
      {
         "device":
            {
               "mac": "12:34:56:78:90:AA"
            }
      }
}
```

***

### Discover GATT characteristics in service
Type | JSON Key | Description
--- | --- | ---
Discover GATT characteristics in service | `discoverallgattcharacteristics` | Discover all the GATT characteristics of a specific device.
#### Example JSON:
```JSON
{
   "discoverallgattcharacteristics":
      {
         "device":
            {
               "mac": "12:34:56:78:90:AA"
            }
      }
}
```

***

### Discover GATT characteristics in service UUID
Type | JSON Key | Description
--- | --- | ---
Discover GATT characteristics in service | `discoverallgattcharacteristics` | Discover all the GATT characteristics in a specific device and service.
#### Example JSON:
```JSON
{
   "discoverallgattcharacteristics":
      {
         "device":
            {
               "mac": "12:34:56:78:90:AA",
               "serviceuuid": "0000001-00000-00000"
            }
      }
}
```

***

### Restart 
Type | JSON Key | Description
--- | --- | ---
Restart | `restart` | Reboots the Gateway.
#### Example JSON:
```JSON
{
   "restart": true
}
```