To recalibrate the CubeSat's "hard-iron" magnetometer offsets, follow the following steps:

Go to the imucal folder in this repository

There are two files:
* "imucal.ino" = script that runs on the CubeSat Teensy [use ArduinoIDE]
* "Mag_Gyro_Calibration.ipynb" = script that runs on PC to read Teensy print statements

Both have to be running at the same time (on their respective devices) for this to work. Not important which one is started first.

For the Jupyter script, you'll need to also install the pyserial library. You can do this on the Anaconda Navigator app:
![image](https://github.com/Alpha-CubeSat/ACS_Data_Analysis/assets/73617223/c6fe28a7-e660-4ac2-b521-63429f325f8c)

You may also need to install the ipympl library use the Anaconda Prompt to install: `conda install -c conda-forge ipympl`

Be sure to type in the correct COM port name. And make sure to close that COM port if it is open on another application on your computer. (It may be safer to unplug and replug the Teensy USB cable into your computer after uploading the Arduino script to ensure no interference)
![image](https://github.com/Alpha-CubeSat/ACS_Data_Analysis/assets/73617223/28535ddf-e77e-4313-abb9-3713da7ef3ae)

For the magnetometer, you will rotate the CubeSat until 3 spheres appear on the animation. Once the "spheres" are sufficiently spherical, you can click the image to stop the data collection. Hard-iron offsets will then be calculated in the next cell.
<p align="center">
<img width="500" alt="P2-Schematics" src="https://github.com/Alpha-CubeSat/ACS_Data_Analysis/assets/73617223/f847bec5-037d-48c3-a467-d11f92bb0c58">
</p>
![image](https://github.com/Alpha-CubeSat/ACS_Data_Analysis/assets/73617223/f847bec5-037d-48c3-a467-d11f92bb0c58)

For the gyro section, leave the CubeSat stationary on the lab bench, and it will computer the offsets from 0 rad/s.
![image](https://github.com/Alpha-CubeSat/ACS_Data_Analysis/assets/73617223/9c48e6e8-a338-4378-bca3-d29ba87e8bd2)
