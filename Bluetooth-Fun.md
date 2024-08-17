The powermeter code used BLEgap. This did not work. Changelog for the Adafruit nRF52 library shows this was removed in 0.10.1, with the following comments:
```
- Remove BLEGap, API functions are taken by Bluefruit, BLEPeriph, BLECentral, BLEConnection
  - Gap.setAddr()/getAddr() are replaced by Bluefruit.setAddr()/getAddr()
  - Gap.requestPairing() is replaced by Bluefruit.requestPairing(), conn_handle parameter is also added
  - Most of other functions of BLEGap are replaced by BLEConnection's one
```
Additionally, BLEPeriph, BLEConnection were added