## 0. Necessary Software

To use this project, you need the following software:

- AR EEG Unity Project installed on the Hololens 2
- A PC with Python installed and the "HoloLSLBridge.py" Python script from the "src/LSL/" folder of this project
- A running LSL stream, which you want to display in AR

The Hololens and the PC with the HoloLSLBridge.py script need to be in the same network as the PC running the LSL stream. Also, you need to know the IP Address of the PC running the HoloLSLBridge.py script.

## 1. Setup of the EEG cap

For the Hololens to be able to track the EEG cap in 3D space, there need to be markers attached to the cap. It uses 5 different ArUco markers, which are attached to the cap in the following way:

- Marker 1: Between Electrode AFZ and FPZ on the front of the cap
- Marker 2: Between Electrode OI1h and OI2h on the back of the cap
- Marker 3: Between Electrode C5 and T7 on the left side of the cap
- Marker 4: Between Electrode C6 and T8 on the right side of the cap
- Marker 5: Between Electrode CZ and FCZ on the top of the cap

You can print the markers from the "src/arucomarkers.pdf" file. Note that the markers need a bit of white space around them for the Hololens to be able to detect them better. The markers have the IDs 1 to 5 and are from the 4x4_50 dictionary. They have to be of the size 10x10mm.

[[/images/setup/arucomarkers.jpg|Example of how ArUco markers have to be placed onto the EEG cap]]

This image shows an example of some of the ArUco markers placed between electrodes on the EEG cap.

> [!IMPORTANT]
> If this application is used with a cap that has a different layout of electrodes, the positions of the markers have to be adjusted in the Unity project. The names of the electrodes are hardcoded in the "ElectrodeInitializer.cs" file. The available electrodes and their 3D positions are defined at the bottom of this script. The positions for ArUco markers are defined in the CalibrateAutomaticPose method of that script. Make sure to replace all occurrences of electrode names used in calls of the "averagePos([name1], [name2])" method. The two names should be the electrode the marker sits between.

## 2. Setup of the HoloLSLBridge.py script

> [!IMPORTANT]
> If this application is used with a cap that has a different amount of channels, the amount of channels in the "HoloLSLBridge.py" script must be changed!
> Line 13 contains the number of channels. Change it to the number of channels of the LSL stream.

The Hololens can't receive the LSL stream directly. That's why this LSL Bridge script is necessary. It receives the LSL stream and sends it to the Hololens.
At this point, you can start the script, which should autodetect the LSL stream and wait for the Hololens to connect.

It should output the following lines if it has found an LSL stream:

```powershell
...
Configure server…
Starting server on port 10000
```

After those lines appear, the script waits for the Hololens to connect.

> [!WARNING]
> If the Hololens loses connection to that script, it will exit and has to be restarted manually for a new connection.

## 3. Setup of the Hololens

After installing the AR EEG App Package on the Hololens you can start the Application.

It will show you 2 floating windows in front of you after starting. One of them is for the Connection to the LSL Bridge and the other one is for the Alignment of the EEG cap. First, you have to look at each marker on the cap. It will show you if it has detected the marker. If it hasn't detected the marker correctly the first time, just keep looking at the marker until the position seems to line up. Make sure that the person wearing the EEG cap is not moving their head at all while calibrating.

After all 5 markers have been detected you can see in the Alignment window that all checkboxes are ticked. Now you can click on the "Calibrate" button. The electrode visualizations should appear directly on top of the electrodes on the cap.

If the visualizations are still misaligned, you can click on the "Manual" button at the top of the Alignment window and adjust the position until they match up.

After the initial calibration, the position of the electrodes will update each time the hololens detects a marker.

> [!IMPORTANT]
> If the markers are still misaligned, the camera calibration may needs to be updated. It was originally done by using the checkerboard pattern of the repository [HoloLensCamCalib](https://github.com/qian256/HoloLensCamCalib/tree/master). The checkerboard pattern has to be printed on a piece of paper. The Hololens was used to take pictures of the pattern. Follow online instructions on how images have to be taken. The images were then resized to 1280x720 pixels and fed into the calibration script of the aforementioned repository. The script created calibration parameters that have to be put into the BThesisCV.cpp (lines 70 and 76) file of the BThesisCV project. This has to be recompiled and imported into the Unity project. For compilation instructions see the Installation instructions in this wiki.

## 4. Connecting to the LSL Stream

Now you can enter the IP Address of the PC running the "HoloLSLBridge.py" script into the text field in the LSL window. To connect to the stream just click on to button "Connect". It should now display some basic stream information. Check that the number of samples per second is updating and not staying at 0. If it stays at 0 the connection to the LSL Bridge wasn't successful.
