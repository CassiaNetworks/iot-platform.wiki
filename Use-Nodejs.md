The following examples will show you how to connect to the local API and allow you to scan for nearby BLE devices. We are using external node libraries and have listed them below, please make sure they are installed and sup on your router before attempting any examples.

## External NPM libraries

In the examples below you will use a reference to `eventsource` and `pm2`, please install the libraries before proceeding.

**Note:** While you can install the following NPM's on the device itself it will be much faster and easier to simply install on your local development environment first then transfer the npm_modules folder to the project directory on the gateway.

```bash
$ npm install eventsource
$ npm install pm2
```

## Getting Started with Scan

The first example is simply how to connect and request scan data using the local API and `eventsource`.

```javascript
let EventSource = require('eventsource')

let es = new EventSource('http://10.10.10.254/gap/nodes?event=1&active=0&filter_duplicates=1')

es.addEventListener('message', function (e) {
    // Your code here
    console.log(e.data)
})
```
## More advanced Scan
The above script you will notice, will hold the terminal window up and once closed it will terminate the process. Many uses scan include allow the device to scan without holding a terminal window open so we can use `pm2` to do this for us.

```javascript
// The Method to call the scan script
let pm2 = require('pm2')
let scan = (callback) => {
    pm2.connect(err => {
        if (err) {
            console.error(err)
            process.exit(2)
            callback(err, false)
        }

        pm2.start({
            script: '/home/cassia/path/to/your/script/scan.js'
        }, (err, app) => {
            pm2.disconnect()
        })
    })

    callback(null, true)
}
```

Now we can use the same code as in example one above
```javascript
// scan.js
let EventSource = require('eventsource')

let es = new EventSource('http://10.10.10.254/gap/nodes?event=1&active=0&filter_duplicates=1')

es.addEventListener('message', function (e) {
    // Your code here
    console.log(e.data)
})
```

By using `pm2` the `scan.js` file will run until you stop or kill the pm2 process.


