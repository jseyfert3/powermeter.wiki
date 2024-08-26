[Reference documentation](https://docs.nordicsemi.com/bundle/ncs-latest/page/nrf/test_and_optimize/optimizing/power_general.html) on Nordic's site.

The first thing on Nordic's site is a nRF9160 DK with their Blinky sample, showing it draws an average of 473 uA, or 6 weeks on a 500 mAh lithium battery. By disabling serial debug, this average draw dropped to 5.89 uA (9.5 years battery life), which is so crazy low the voltage regulators Adafruit uses on the Feather boards will become the primary power draw, not counting anything else (like power draw of the gryo and ADC).

From my prior projects, one thing I learned to do was to power external breakout boards from a GPIO pin on the micro. When you can enter low power sleep, shut off the external breakout board power by turning off the GPIO before putting the micro to sleep. Then when the micro wakes up, it can power up the external board. How this would work for this project would look like this:
* No movement detected by gyro for some time, like 30-60 seconds (probably long enough to avoid it sleeping during a traffic light)
* nRF52 shuts down the GPIO pins for the gryo and load cell.
* nRF52 goes to sleep
* nRF52 wakes up every so often, like every 15 seconds, and powers up the gryo
* If movement is detected, the nRF52 powers up the strain gauge ADC and bluetooth
* If movement is not detected, the nRF52 powers down the gryo and re-enters sleep for another 15 seconds.

Depending on how long the gryo takes to initialize, the power-on time every 15 seconds can be incredibly quick, so the average power draw is reduced by a very large margin.

It's also quite likely that a GPIO pin can be used as a wake-up interrupt capable pin, allowing the device to sleep, but be woken up with a button press, rather than a check for gyro motion.

### Power Measurements
Aug 26th:
Connected the power meter, still without strain gauges, to my Current Ranger. Power draw from built-in screen appeared to be around 8 mA, dropping as low as 7.7 with occasional brief spikes to ~13 mA. But generally seemed to be around 8.1-8.8 mA.

Ugh. CurrentRanger docs recommended not using OLED with serial USB data, because it would change sample rate. However, I found a different issue. The Current Viewer app shows ~8 mA when the OLED is connected, and about ~4.2 when it's not! It's unclear right now why this is. I have to find my multimeter and verify the actual voltage output from the CurrentRanger.

Got my Fluke 115 connected, it showed a draw of 9.1-9.2 mA, regardless of what the Current Viewer app said, so there's some bug causing the USB Serial data to change scale depending on if the OLED screen is connected or not.