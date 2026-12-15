# NOAA Buoy Water Temperature Analysis in MATLAB

This project analyzes 2015 water temperature measurements from NOAA
Buoy 41010 (Canaveral East). The script marks flagged readings as missing,
places the measurements on a 30-minute grid, and interpolates across
gaps shorter than two hours.

After subtracting the mean, the script uses the FFT to compute a one-sided
amplitude spectrum. It zooms in on 0.5–4 cycles per day and identifies
candidate peaks in that frequency range.

## How to run

Set MATLAB's current folder to the folder containing `2015NOAA.txt`
and run `noaa_water_temperature_analysis.m`.
