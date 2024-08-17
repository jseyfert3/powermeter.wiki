The powermeter code used BLEgap. This did not work. Changelog for the Adafruit nRF52 library shows this was removed in 0.10.1, with the following comments:
```
- Remove BLEGap, API functions are taken by Bluefruit, BLEPeriph, BLECentral, BLEConnection
  - Gap.setAddr()/getAddr() are replaced by Bluefruit.setAddr()/getAddr()
  - Gap.requestPairing() is replaced by Bluefruit.requestPairing(), conn_handle parameter is also added
  - Most of other functions of BLEGap are replaced by BLEConnection's one
```
Additionally, BLEPeriph, BLEConnection were added.

I removed the `Bluefruit.Gap.getPeerName(connHandle, centralName, sizeof(centralName))', 'Bluefruit.getName(centralName, saizeof(centralName))' and that seemed to work.

Also I had to change:
```
  // Set the connect/disconnect callback handlers
  Bluefruit.setConnectCallback(connectCallback);
  Bluefruit.setDisconnectCallback(disconnectCallback);
```
to
```
  // Set the connect/disconnect callback handlers
  Bluefruit.Periph.setConnectCallback(connectCallback);
  Bluefruit.Periph.setDisconnectCallback(disconnectCallback);
```
And finally removed the function cccdCallback() and associated call.

We will see if these changes allow the power meter to work as it should or not once we get the gyro and strain gauges hooked up.
