The KrakenSDR Android app can be downloaded from the Google Play store. Just search for ‘KrakenSDR’.
The app is free and can be installed on any modern Android device with Android 11.0 or newer, an internet connection, GPS, and compass sensor. We recommend that you have a phone or tablet mount for your vehicle positioned so that you can see the map without compromising on driving safety and legality.

The Android app receives bearing data relative to the antenna from the KrakenSDR software using Wi-Fi. We use the built in GPS and compass sensors in the Android device to determine our true direction of movement, and then the app calculates the true bearing to the transmitter. The true bearing is then plotted on a map from the current GPS position.

## Main Map Page Buttons

## Top Right Edge Buttons

These buttons are used to control the active log file.

**Save:** Create a log file for recording bearing and GPS track data. If you logged data without first creating a log file, pressing save will create a log file with the temporary data saved in it.

**Load:** Load up a previously saved log file.

**Close:** Close any open log file or reset temporary data.

## Bottom Right Edge Buttons

These buttons are used to control the main features.

<img src="https://user-images.githubusercontent.com/78108016/170030726-35ee2dba-1530-4797-a2b3-38b2b4735b15.png" width="300" />

**Frequency/CH Selector:** If you have more than one channel set in the KrakenSDR web interface, you can select a specific channel by frequency here. The default setting of "Single VFO" is designed to be used with one channel output, and if used with multiple channels will use all channels as part of the plot which could create strange results.

**Navigation:** Start the turn-by-turn navigation feature. Press again to stop.

**Start/Stop Direction Finding:** Connect to the KrakenSDR and begin logging data. Sometimes an initial connection may take a few seconds.

**Centre Location:** Centre the map to the current GPS location.

## Top Bar Buttons

**Magnifier:** Search for a location

**Download:** Download maps for the currently zoomed region

## Settings Page

**Server Address:** The IP address or hostname of the KrakenSDR server (the Pi 4, or computer running the KrakenSDR software)
Pause Data Collection When Stationary: If the GPS mode of bearing is used, you may wish to pause data collection when stationary to avoid bad vehicle bearing results.

**Logging Period:** How often the app polls the KrakenSDR server for data. Faster polling provides more data but you can end up with very large log files if the total logging time is long. There is no use polling faster than the update rate of the KrakenSDR server software. Usually, a logging period of a few seconds provides more than enough data to get good results.

**Skip Every X Point:** Skip every X log point. Useful if your Android device is a bit slow and struggles to plot many points.
Minimum Required Confidence: The confidence value is an estimation on how ‘good’ a single bearing result was. Trial and error with this value may help reduce the data size by discarding the poorest results. But it is generally not required.

**Minimum Required Power:** Discard any values below a certain received power level.

**Total Grid Size:** How far the direction-finding grid should extend in kilometers.

**Number of Grids per Axis:** Defines the size of each grid cell. More grids per axis results in smaller grids, and greater resolution. At the expense of possible computation time.

**Grid Estimation Mode:** Either choose to use the Full 360 degrees of data provided by the KrakenSDR with the grid system, use only a single bearing for the maximum bearing with the grid system, or use a single bearing with an intersection calculation algorithm. Generally, the full 360 method yields the best results as it provides the most data.

**Trace Length:** How long the displayed bearing traces should extend on the map.

**Use Kalman Filter for Displayed Bearing:** Direction finding is a noisy process, and the bearing can jump around a lot which can be difficult for a human to track. Here you can enable Kalman Filtering which will filter the jumpiness out of the bearing line. It has no effect on the grid or intersection calculations.

**Map Settings:** Choose between a street or satellite map.

**Camera Mode:** Choose between free and auto camera modes. Free mode allows the user to position the map camera manually. Auto camera will automatically follow the vehicle location.

**Zoom Mode:** Choose between free and auto zoom modes. Free mode allows the zoom to be manually sent. Auto camera automatically zooms to the active area between the vehicle location and estimated location.

**Bearing Mode:** The mapping system can use the GPS or Compass sensor for determining the direction of movement. Generally, the GPS sensor is the most accurate, as long as the device is moving. If compass mode is used you will need to be careful with the direction that the physical Android device points toward. For fixed sites, the antenna array forward bearing, and coordinates can be manually set.

**Speedometer Units:** Choose between metric and imperial speed units, or disable the speedometer graphic.