Please note that we can only provide troubleshooting advice for our ready to use Pi 4 images. Due to the huge variation in PC and computing hardware, we are unable to provide direct support for custom installs other than through our forums.

## Enable Logging
TODO: Info about enabling logging in KrakenSDR software

## Tuner Test
Here we will confirm that all the tuners in the KrakenSDR system are seen by the computing device.

If you are using a headless Raspberry Pi 4, or similar system connect a monitor or SSH/VNC into the system. The default login credentials are “krakenrf/krakensdr”

Open a terminal and run “rtl_test -d0”. You should see a message like the following.

```
Found 5 device(s):
  0:  Realtek, RTL2838UHIDIR, SN: 1004
  1:  Realtek, RTL2838UHIDIR, SN: 1000
  2:  Realtek, RTL2838UHIDIR, SN: 1001
  3:  Realtek, RTL2838UHIDIR, SN: 1002
  4:  Realtek, RTL2838UHIDIR, SN: 1003

Using device 0: Generic RTL2832U OEM
Found Rafael Micro R820T/2 tuner
Supported gain values (29): 0.0 0.9 1.4 2.7 3.7 7.7 8.7 12.5 14.4 15.7 16.6 19.7 20.7 22.9 25.4 28.0 29.7 32.8 33.8 36.4 37.2 38.6 40.2 42.1 43.4 43.9 44.5 48.0 49.6
Sampling at 2048000 S/s.

Info: This tool will continuously read from the device, and report if samples get lost. If you observe no further output, everything is fine.

Reading samples in async mode...
Allocating 15 (non-zero-copy) user-space buffers

Type “CTRL” + “C” to exit the test.
```

Try again with another tuner, by running “rtl_test -d1”, and so on until “rtl_test -d4”.

If all the tuners showed similar messages, then we have confirmed that all the tuners are functional.

## Power Supply Test
Open four terminals, and in each terminal run rtl_test for an individual tuner “rtl_test -d0”, “rt_test -d1”, “rtl_test -d2”, “rtl_test -d3”, “rtl_test -d4”. 

Confirm that all tuners can be running at the same time. If there is a tuner that runs normally by itself, but fails to start when others are running then, it is likely that your power supply is providing insufficient current.

## Other things to check

* Ensure that you are using a high quality and short USB-C data cable.
* Double check with another USB device that the USB port on your computing device is not faulty.
