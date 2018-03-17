**NOTE:** The following will only work if you have registered your Gateway with your Azure IoT Hub service through Microsoft Azure. Also, the latest Cassia Azure libraries need to be installed on your Gateway. This service is currently in Beta and limited to selected users. See next section for details.

## Connect to Azure IoT Hub
In this example, I will be using the Azure IoT Node Library.

```javascript
let Client = require('azure-iothub').Client,
    Message = require('azure-iot-common').Message
 
let connectionString = '[IoT Connection String]',
    DeviceId = '[Device ID]'
 
let client = Client.fromConnectionString(connectionString)
```

## Send message to the Gateway
Send a restart message to the Gateway. See a full list of messages below.
```javascript
client.open(() => {
   let data =  JSON.stringify({ restart: true })
   let message = new Message(data)
   client.send(DeviceId , message)
})
```

## Messages
You must first make a connection to the IoT Hub in order to send any messages (see above). 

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

### Read a Characteristic by handle
Type | JSON Key | Description
--- | --- | ---
Read a Characteristic | `readCharacteristic` | Return the value of a Characteristic 
#### Example JSON:
```JSON
{
   "readCharacteristic":
      {
         "device":
            {
               "mac": "12:34:56:78:90:AA",
               "handle": 42
            }
      }
}
```

***

### Write a Characteristic by handle
Type | JSON Key | Description
--- | --- | ---
Write a Characteristic | `writeCharacteristic` | Write the value of a Characteristic 
#### Example JSON:
```JSON
{
   "writeCharacteristic":
      {
         "device":
            {
               "mac": "12:34:56:78:90:AA",
               "handle": 42,
               "value": 0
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
