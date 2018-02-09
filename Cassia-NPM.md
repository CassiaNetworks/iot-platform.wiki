# Cassia NPM Library
Cassia has developed an easy to use NPM allowing the use of most of the REST API available from the local device.

**NOTE:** This library is for use on the device itself only.

## Install
To install the Cassia NPM you can simply run the following command on the router itself in the project directory.

```bash
$ npm install cassia-azure
```

## Examples

### Connection to the `CassiaClient`

Please note below the key `host`, this IP is the local IP address of the API on the gateway. Please confirm this IP address and make adjustments if needed.
```javascript
let cassiaAzure = require('cassia-azure')

let CassiaClient = new cassiaAzure.Config({ "api": { "host": "http://10.10.10.254" } })
```

***

### GAP Services

```javascript
let cassiaAzure = require('cassia-azure')

let CassiaClient = new cassiaAzure.Config({ "api": { "host": "http://10.10.10.254" } })

let GapClient = new cassiaAzure.Gap(CassiaClient, { "mac": "12:34:56:78:90:A0" })

GapClient.connect({}, (err, res) => {
    if (err) console.log(err)
    console.log(res)
})
```

### GapClient Options
The GapClient must be initiated will the method `Config`.

#### GapClient.Config
The Config method requires 2 parameters; the first being the `CassiaClient`, and the second being configuration options. Note that configuration options are taken as an Object and will persist until overwritten by any method.

**Configuration Options**
You can set the default `mac` that all methods will use.
```json
{ "mac": "12:34:56:78:90:A0" }
```

**Example:** This will set the defult mac address to (12:34:56:78:90:A0) for all methods called after Config.
```javascript
let CassiaClient = new cassiaAzure.Config({ "api": { "host": "http://10.10.10.254" } })

let GapClient = new cassiaAzure.Gap(CassiaClient, { "mac": "12:34:56:78:90:A0" })
GapClient.connect({}, myCallback()) // This will connect to the device mac "12:34:56:78:90:A0"
```
**Example:** This will not set a default mac address; and each time a method is called you will need to specify what `mac` you would like to use.
```javascript
let CassiaClient = new cassiaAzure.Config({ "api": { "host": "http://10.10.10.254" } })

let GapClient = new cassiaAzure.Gap(CassiaClient, {})
GapClient.connect({}, myCallback()) // This will error, because no mac is given to connect to.

GapClient.connect({ "mac": "12:34:56:78:90:A0" }, myCallback()) // This will connect to the device mac "12:34:56:78:90:A0"
```

**Example:** The default `mac` can be overwritten in any method that takes a `mac` param.
```javascript
let CassiaClient = new cassiaAzure.Config({ "api": { "host": "http://10.10.10.254" } })

let GapClient = new cassiaAzure.Gap(CassiaClient, { "mac": "12:34:56:78:90:A0" })

// First request uses default 
GapClient.connect({}, myCallback()) // This will connect to the device mac "12:34:56:78:90:A0"

// Second request overwrites default 
GapClient.connect({ "mac": "22:33:55:77:99:BB" }, myCallback()) // This will connect to the device mac "22:33:55:77:99:BB"

// Third request uses default again.
GapClient.connect({}, myCallback()) // This will connect to the device mac "12:34:56:78:90:A0"
```

***

#### GapClient.connect({Object})
* Requiers and empty object to be sent OR an overwrite as seen in Config() above.

***


#### GapClient.disconnect({Object})
* Requiers and empty object to be sent OR an overwrite as seen in Config() above.


***

#### GapClient.connected({Object})
* Requiers and empty object to be sent OR an overwrite as seen in Config() above.
* Returns an Array of objects.

***

### GATTClient Options
#### GattClient.Config
The Config method requires 2 parameters; the first being the `CassiaClient`, and the second being configuration options. Note that configuration options are taken as an Object and will persist until overwritten by any method.

**Configuration Options**
 - `mac` String
 - `handle` Int
 - `uuid` String
 - `value` Int/String
```json
{ "mac": "12:34:56:78:90:A0", "handle": 10, "value": 1 }
```

**Example:** This will set the defult mac address to (12:34:56:78:90:A0) for all methods called after Config.
```javascript
let CassiaClient = new cassiaAzure.Config({ "api": { "host": "http://10.10.10.254" } })

let GattClient= new cassiaAzure.Gatt(CassiaClient, { "mac": "12:34:56:78:90:A0" })

// This will connect to the device mac "12:34:56:78:90:A0" and read the value of handle 42
GattClient.readCharacteristic({ "handle": 42 }, myCallback()) 
```
**Example:** This will not set a default mac address; and each time a method is called you will need to specify what `mac` you would like to use.
```javascript
let CassiaClient = new cassiaAzure.Config({ "api": { "host": "http://10.10.10.254" } })

let GattClient= new cassiaAzure.Gatt(CassiaClient, {})
GattClient.readCharacteristic({}, myCallback()) // This will error, because no mac is given to connect to.

GattClient.readCharacteristic({ "mac": "12:34:56:78:90:A0", "handle": 42 }, myCallback())// This will connect to the device mac "12:34:56:78:90:A0" and read the value of handle 42
```

**Example:** The default `mac` can be overwritten in any method that takes a `mac` param.
```javascript
let CassiaClient = new cassiaAzure.Config({ "api": { "host": "http://10.10.10.254" } })

let GattClient= new cassiaAzure.Gatt(CassiaClient, { "mac": "12:34:56:78:90:A0" })

// First request uses default 
GattClient.discoverAllServices({}, myCallback()) // This will discover all Service on device mac "12:34:56:78:90:A0"

// Second request overwrites default 
GattClient.discoverAllServices({ "mac": "22:33:55:77:99:BB" }, myCallback()) // This will discover all Service on device mac "22:33:55:77:99:BB"

// Third request uses default again.
GattClient.discoverAllServices({}, myCallback()) // This will discover all Service on device mac "12:34:56:78:90:A0"
```
