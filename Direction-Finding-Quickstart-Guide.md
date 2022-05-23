This QuickStart guide aims to have you connected to the Android Direction Finding App as quickly as possible with the KrakenSDR running on a Raspberry Pi 4. However, please make sure you read the rest of the manual to understand how radio direction finding works.

## Create SD Card

The first step is to burn the KrakenSDR Direction Finding (DF) image to an SD Card. You will need an 8GB or larger card, and we recommend using class 10 or faster.

1. Using a PC, download the “Etcher” software from balena.io/etcher. 
2. Download the latest KrakenSDR DF Image zip file from krakenrf.com.
3. Use Etcher to burn the SD Card.
4. Insert the card into your Raspberry Pi 4.

Now you need to set up your antenna array for the frequency(s) of interest according to the Excel sheet calculator on krakenrf.com. [TODO: ADD LINK TO WIKI PAGE HERE]

## Connect to Mobile Hotspot

The next steps show how to run the software and get connected to the app.

1.	Creating a WiFi hotspot with your Android device with username and password credentials krakensdr/krakensdr.
2.	Plug in your KrakenSDR Power port to a 5V 2.4A capable supply and plug the Data port into the Raspberry Pi 4.
3.	Boot up the Raspberry Pi 4 with the KrakenSDR Direction Finding SD card image. Once booted, if the KrakenSDR hotspot is detected, the Pi 4 will automatically connect to the hotspot.
4.	Using your phone settings, determine the IP address of the connected Raspberry Pi 4.
5.	Open a browser and connect to IP_ADDR:8080, replacing IP_ADDR with the IP Address of the Pi 4 server.
6.	Start the KrakenSDR by pressing the ‘Start’ button.
7.	Set the desired frequency, antenna configuration, and other settings for the specific signal of interest. Make sure to apply the update by clicking on “Update Receiver Parameters”
8.	Open the Android app and enter the IP Address of the Pi 4 server in the settings.
9.	Create a log file by pressing on the save button.
10.	Press the Start DOA button to begin logging data and generating the heatmap.
11.	When doing a drive search with your KrakenSDR, you can use the built-in navigation feature in the Android App, or by having your navigator direct you so that you move in the direction of the plotted bearing.

## Alternative: Connect to Offline Pi 4 Hotspot

Alternatively, if you do not want to create a WiFi hotspot with your phone:

1.	Plug in your KrakenSDR Power port to a 5V 2.4A capable supply and plug the Data port into the Raspberry Pi 4.
2.	Boot up the Raspberry Pi 4 with the KrakenSDR Direction Finding SD card image. The Pi 4 will create its own WiFi hotspot if it does not find any external hotspot it can connect to.
3.	Open the KrakenSDR Android app, and use the download offline maps feature to download the maps for the region that you will be working in.
4.	Connect to the KrakenSDR Wi-Fi hotspot on your Android device, with credentials krakensdr/krakensdr.
5.	In your Android WiFi settings find out the IP address of the Pi 4.
6.	Enter the IP Address in the KrakenSDR Android App settings.
7.	You can now continue from steps 5 onwards in the previous list of steps.
