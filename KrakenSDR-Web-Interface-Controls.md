INTERFACE PAGES
Configuration: The configuration page contains all the settings to change centre frequency, gain, and to adjust DoA parameters such as array size and algorithm type.
Spectrum: The spectrum page displays an RF spectrum and waterfall graph of the currently tuned frequency.
DOA Estimation: The DOA Estimation page shows a graph of the currently estimated direction of arrival data.
CONFIGURATION PAGE SETTINGS
Centre Frequency: The frequency at the centre of the active bandwidth.
Receiver Gain: The universal gain setting for all 5 tuners. Check the SNR in the spectrum plot screen, and adjust the gain to achieve high SNR, and to avoid the spectrum overloading.
Any changes to the centre frequency or receiver gain are only applied when the “Update Receiver Parameters” button is pressed.
Antenna Configuration: Choose what antenna array type you are using, either a linear “ULA” or circular “UCA” antenna configuration. 
Antenna Radius/Interelement Spacing: Set the radius of the circular array, or the interelement spacing of a linear array here (in meters).
Wavelength Multiplier: Shows the spacing multiplier based on the frequency and array sizing. This should always be kept under 0.5, and ideally above 0.2.
Enable DoA Estimation: Enable computation of the direction-finding algorithms.
DoA Algorithm: Choose between various direction-finding algorithms. In almost all cases you will want to use the MUSIC algorithm.
Enable F-B Averaging: When you use a linear ULA array, this can be enabled and may improve direction finding performance.
DoA Graph Type: Changes between a linear, polar, or compass style plot for displaying DoA bearings. If you use the compass plot, you can set a compass offset, to compensate for where your array is pointing.
BASIC DAQ SETTINGS
The DAQ setting can be controlled from the web interface too. However, we recommend that only advanced users change DAQ settings.
Preconfigured DAQ Files: Choose a DAQ file configuration from a pre-set choice. 
Data Block Length: Integrated time of each processed block. Larger blocks provide more processing gain (higher SNR for weak signals), at the expense of slower update rates.
Decimated Bandwidth: The bandwidth of the system after decimation. Decimation may be required to keep the computational update rate fast enough for intermittent signals.
Recalibration Interval: How many minutes the system waits before checking up on coherence calibration and performing recalibration if calibration was lost for any reason. Under normal circumstances calibration should never be lost, but it’s a good idea to periodically check up on it anyway.
The advanced DAQ settings will not be described here. For those settings, please refer to the technical documentation of the code.
Any changes to the basic or advanced DAQ settings can be applied by pressing the “Reconfigure & Restart DAQ Chain” button. This restart process may take a couple of minutes to complete.
