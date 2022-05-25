This QuickStart guide aims to have you connected to the Android Direction Finding App as quickly as possible with the KrakenSDR running on a Raspberry Pi 4. However, please make sure you read the rest of the manual to understand how radio direction finding works.

## Create SD Card

The first step is to burn the KrakenSDR Direction Finding (DF) image to an SD Card. You will need an 8GB or larger card, and we recommend using class 10 or faster to ensure no file system slowdowns.

1. Using a PC, download the “Etcher” software from balena.io/etcher. 
2. Download the latest KrakenSDR image zip file from the [Releases page](https://github.com/krakenrf/krakensdr_doa/releases) in this repository, or via the links in the repository README.
3. Use [Balena Etcher](https://www.balena.io/etcher/) to burn the image onto the SD Card.
4. Insert the card into your Raspberry Pi 4.

Now you need to set up your antenna array for the frequency(s) of interest according to our [Excel sheet calculator](https://docs.google.com/spreadsheets/d/1w_LoJka7n38-F0a3vgaTVcSXxjXvH2Td/edit?usp=sharing&ouid=113401145893186461043&rtpof=true&sd=true). (Please download this sheet to disk and open locally in Excel, or in your own Google Docs account)

## Connect to Mobile Hotspot

The next steps show how to run the software and get connected to the app.

1. Create a WiFi hotspot on your Android device with username and password credentials krakensdr/krakensdr.
<img src="https://user-images.githubusercontent.com/78108016/170163359-40238542-13db-4ac5-99bc-17de75235591.jpg" width="300">

2. Plug in your KrakenSDR Power port to a 5V 2.4A capable supply and plug the Data port into the Raspberry Pi 4.
3. Boot up the Raspberry Pi 4 with the KrakenSDR Direction Finding SD card image installed. Keep your phone within WiFi range of the Pi 4. Once booted, if the KrakenSDR hotspot is detected by the Pi 4, then it will automatically connect to the hotspot.
4. Using your phone settings, determine the IP address of the connected Raspberry Pi 4.
<img src="https://user-images.githubusercontent.com/78108016/170163391-598f00cd-4536-4a42-a694-5eb5ed0a160f.jpg" width="300">

### Start and Control the KrakenSDR

1. Open a browser and connect to IP_ADDR:8080, replacing IP_ADDR with the IP Address of the Pi 4 server. You should see the Web GUI load. If it doesn't load, wait another 1-2 minutes in case the Pi 4 system is still booting.
2. Start the KrakenSDR by pressing the green ‘Start’ button.
3. Set the desired frequency, antenna configuration, and other settings for the specific signal of interest. Make sure to apply the update by clicking on “Update Receiver Parameters”

## Use the Android App

1. Open the KrakenSDR Android app and enter the IP Address of the Pi 4 server in the settings.
2. Create a log file by pressing on the save button.
3. Press the Start DOA button to begin logging data and generating the heatmap.
4. When doing a drive search with your KrakenSDR, you can use the built-in navigation feature in the Android App, or by having your navigator direct you so that you move in the direction of the plotted bearing.

## Alternative: Connect to Offline Pi 4 Hotspot

Alternatively, if you do not want to create a mobile WiFi hotspot with your phone (no data plan, no mobile reception etc) you can use the hotspot created by the Pi 4. But there will be no internet connection:

1. Plug in your KrakenSDR Power port to a 5V 2.4A capable supply and plug the Data port into the Raspberry Pi 4.
2. Boot up the Raspberry Pi 4 with the KrakenSDR Direction Finding SD card image. The Pi 4 will create its own WiFi hotspot if it does not find any external hotspot it can connect to.
3. Open the KrakenSDR Android app, and use the download offline maps feature to download the maps for the region that you will be working in.
4. Connect to the KrakenSDR Wi-Fi hotspot on your Android device, with credentials krakensdr/krakensdr.
5. In your Android WiFi settings find out the IP address of the Pi 4.
6. Enter the IP Address in the KrakenSDR Android App settings.
7. You can now continue from "Start and Control the KrakenSDR" in the previous section.
