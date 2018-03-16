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
Send a restart message to the Gateway. See a full list [of messages here](https://github.com/AcaciaNetworks/iot-platform/wiki/Message-types).
```javascript
client.open(() => {
   let data =  JSON.stringify({ restart: true })
   let message = new Message(data)
   client.send(DeviceId , message)
})
```


