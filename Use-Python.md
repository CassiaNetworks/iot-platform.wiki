### Discovering Devices

In this sample will be to get the Router to scan and discover the sensor nearby. The sample is based on dbus and bluetoothd as bridge to communicate between your application and BLE chip. So, You need to ensure services `dbus-daemon` and `bluetoothd` are running before you start your application.

```
dbus-daemon --system
```
```
bluetoothd -d -E
```
You can find python test script on `~/test-python`, and then run `python test-discovery.py` in your console for get BLE scan data.