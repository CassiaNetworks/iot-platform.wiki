## Special Note
This is temporary until the package is an approved NPM on npm.org.

### Pre Setup
* Login to Azure IoT and create a new IoT Device.

### Step 1
* SSH Into the new Gateway
* Install `unzip` via `apt-get`
```bash
$ sudo apt-get install unzip
```
* Now install nano (unless you want to use VI).
```bash
$ sudo apt-get install nano
```

### Step 2
* Install PM2 as root (This install will take some time)
```bash
$ su root
$ npm install pm2
```

### Step 3
* Close your SSH connection with the Gateway
* Go to Github (https://github.com/AcaciaNetworks/iot-platform) and download the zip file included in the package.
* Once downloaded SCP the zip file to the gateway.
```bash
$ scp -P 20022 cassiaAzureConnect.zip cassia@192.168.1.XXX:~/
```
* SSH back to the gateway.
* Unzip the package
```bash
unzip cassiaAzureConnect.zip
```


### Step 4
* CD to the cassiaAzureConnect/config Dir.
* Edit the following file: `azure-config.json`
* You will need to update `deviceId` & `clientString` items to match Azure IoT hub.
* `deviceId` should be something like `cassia-[model]-000000`
```
[Model options]
c1000
e1000
e2000
s1000
s1100
```

### Step 5
* Switch to the root user `su root`
* CD to the root home dir `cd ~`
* Locate and edit the file `start.sh` and add the following:
```bash
#start
/usr/bin/pm2 start /home/cassia/cassiaAzureConnect/main.js
#end
```
* Now save and exit the editor.
* Still as root edit the crontab `crontab -e` and add the following:
```bash
@reboot pm2 start /home/cassia/cassiaAzureConnect/main.js > ~/pm2_startup_errors.log 2>&1
```

### Step 6
* Unplug the gateway and plug it back in.
* Check Azure IoT device twin for your device to show a `connected` state.