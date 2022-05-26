# Interface Pages
#### Configuration 
The configuration page contains all the settings to change centre frequency, gain, and to adjust DoA parameters such as array size and algorithm type.

#### Spectrum
The spectrum page displays an RF spectrum and waterfall graph of the currently tuned frequency.

#### DOA Estimation 
The DOA Estimation page shows a graph of the currently estimated direction of arrival data.

# Configuration Page

## RF Receiver Configuration
#### Centre Frequency
The frequency at the center of the active bandwidth. Changing this frequency and clicking update will trigger the noise source and start the coherence calibration procedure.

#### Receiver Gain 
The universal gain setting for all five tuners. Check the SNR in the spectrum plot screen, and adjust the gain to achieve high SNR, and to avoid the spectrum overloading.

> **NOTE: Any changes to the center frequency or receiver gain are only applied when the “Update Receiver Parameters” button is pressed.**

## RF Receiver Configuration: Basic DAQ Settings
The DAQ setting can be controlled from the web interface too. However, we recommend that only advanced users change DAQ settings, even the basic DAQ settings.

**Changes to the basic or advanced DAQ settings can be applied by pressing the “Reconfigure & Restart DAQ Chain” button.** This restart process may take a couple of minutes to complete.

#### Preconfigured DAQ Files 
Choose a DAQ file configuration from a pre-set choice. Used mostly for switching between Kraken and legacy Kerberos settings.

#### Data Block Length
Integrated time of each processed block. Larger blocks provide more processing gain (higher SNR for weak signals), at the expense of slower update rates. The default of 436.9ms is optimal as it results in a power of 2 CPI size.

#### Recalibration Interval
How many minutes the system waits before checking up on coherence calibration and performing recalibration if calibration was lost for any reason. Under normal circumstances calibration should never be lost, but it’s a good idea to periodically check up on it anyway.

## RF Receiver Configuration: Advanced Custom DAQ Configuration
TODO: Add here

## DoA Configuration
<img src="https://user-images.githubusercontent.com/78108016/170477435-9876b424-0b5a-4c75-869d-dd52b564192d.png" width="500" align="right"/>
These settings need to be set for your particular antenna array setup and preferences.

#### Array Configuration 
Choose what antenna array type you are using, either a linear “ULA” or circular “UCA” antenna configuration. 

#### Antenna Radius/Interelement Spacing
Set the radius of the circular array, or the interelement spacing of a linear array here (in meters).

#### Wavelength Multiplier
(Non-Editable) Shows the spacing multiplier based on the frequency and array sizing. This should always be kept under 0.5, and ideally above 0.2.

#### Enable DoA Estimation
Enable computation of the direction-finding algorithms.

#### DoA Algorithm
Choose between various direction-finding algorithms. In almost all cases you will want to use the MUSIC algorithm.

#### Enable F-B Averaging
Forward-Backward Averaging. When you use a linear ULA array, this can be enabled and may improve multipath rejection.

#### ULA Output Direction
With a ULA array you will not be able to determine if a target is in front of, or behind the array. However, if you have prior knowledge and know the target is for sure either in front or behind the array, then you can truncate one direction using the settings here.

#### Array Offset
If the antenna array is oriented in a way that is not in-line with the vehicles axis of movement, then you can set the offset here. This is most useful for linear arrays that might be oriented along the front-back axis of a vehicle, as zero degrees for a linear array is orthogonal to the array. So in that case it would need to be rotated 90 degrees to be aligned with the vehicles axis of movement.

## Display options
These options affect the DOA graph display.

#### DoA Graph Type
Changes between a linear, polar, or compass style plot for displaying DoA bearings. The linear and polar plots operate in the unit circle convention where 90 degrees is anticlockwise from 0 degrees. The compass plot operates in the compass/map convention where 90 degrees is clockwise. This may be changed in a future version, where only the compass/map convention is used, to avoid confusion.

#### Compass Offset
If you use the compass plot, you can set a compass offset, to compensate for where your array is pointing.

## VFO Configuration

Configure properties relating to VFO handling. VFO's allow you to have multiple channels performing direction finding simultaneously within the active 2.4 MHz bandwidth.

#### Spectrum Calculation 

Choose between `Single Ch` an `All Ch (TEST ONLY)`. 

Single channel mode only displays the RF from CH-1, but you must use this mode if you are using the squelch feature. 

All Ch mode is for testing and troubleshooting purposes only. It will display the spectrum graphs for all channels, but this is with significantly reduced time resolution. So it will easily miss short intermittent signals.

#### VFO Mode
Choose between `Standard` and `VFO-0 Auto Max`.

In standard mode the VFO's are controlled manually. e.g. you set a frequency for the VFO.

In VFO-0 Auto Max mode, only VFO-0 is active, and it automatically tunes to the strongest signal in the spectrum.

#### Active VFOs
You can have up to 16 simultaneous VFO's. If necessary this can be increased beyond 16 - contact us if you have a need for more.

Note about computation power: On a Pi 4 adding more than 3-4 VFO's that are on always active signals may slow down the processing enough so that channels with intermittent signals get missed. If you are not watching for short intermittent signals then this slow down will not matter significantly.

If all channels are intermittent and properly squelched, then processing power should be sufficient as when channels are squelched they use no processing power.

#### Output VFO
You can choose between `ALL` or a single VFO. The ALL mode will output data for ALL active VFOs to the DOA Data Format. At the moment ALL only works with Kraken App, and the future Kraken Pro App. If you are using other DOA Data output formats, then you can choose a single VFO channel to output.

#### DSP Side Decimation
If you are looking at very narrowband signals over a small bandwidth, you can use decimation to reduce the full 2.4 MHz bandwidth to something smaller using decimation. A decimation factor of two will reduce the bandwidth by half to 1.2 MHz and so on.

# Spectrum Page
![image](https://user-images.githubusercontent.com/78108016/170456726-7e844dd7-71b5-424e-ae74-8b58f454ac1d.png)

The spectrum page shows the live spectrum display and waterfall. 

It also shows the center frequency, bandwidth and squelch level for all VFOs that have been set. A VFO will display as green when the squelch threshold is reached, and red when it is not.

## Click to tune
On the spectrum screen you select a VFO by clicking on the middle of it with the mouse. Once selected the border will thicken, indicating that this is the selected VFO. (Note that you may need to click more than once to register the click, unfortunately this is a bug with the current backend used)

Now you can click anywhere on the spectrum or waterfall to move that VFO to a new frequency.

