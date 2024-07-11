## Other projects used in this one

This is a collection of all external projects, which were used in this project. It also contains some links to pages, which helped me to implement my own code.

### LSLHoloBridge

[GitLab Repository](https://gitlab.csl.uni-bremen.de/fkroll/LSLHoloBridge/)

At some point, I found out that the LSL library is not compatible with ARM64. I wanted to compile the LSL code for ARM64 myself, but I encountered several compiler errors and gave up. After that, I found this project, which uses a Python script on a companion computer. The companion script handles the discovery and reception of an LSL stream and then waits for the Hololens to connect to it. After the Hololens has connected it sends the LSL stream values repacked in a custom format over UDP to the Hololens, which can then unpack the values and use them.

This repository contains everything needed for that, including the companion script and the C# scripts for Unity.

### ArUcoDetectionHoloLens-Unity

[GitHub Repository](https://github.com/doughtmw/ArUcoDetectionHoloLens-Unity)

I "borrowed" some code from this repository regarding the transformation of 3D positions from OpenCV to Unity coordinates. The parts were copied from the [ArUcoMarkerDetection.cs](https://github.com/doughtmw/ArUcoDetectionHoloLens-Unity/blob/master/ArUcoDetectionHoloLensUnity/Assets/Scripts/ArUcoMarkerDetection.cs) file, which handled transforming the coordinates. This file also uses some helper methods from the [CvUtils.cs](https://github.com/doughtmw/ArUcoDetectionHoloLens-Unity/blob/master/ArUcoDetectionHoloLensUnity/Assets/Scripts/CvUtils.cs) file, which I also copied.

### HoloLensCamCalib

[GitHub Repository](https://github.com/qian256/HoloLensCamCalib)

I used some code from this repository to calibrate the camera of the Hololens. I printed the checkerboard pattern from the repository on a piece of paper and glued this onto a flat piece of cardboard. I then took some photos of the pattern of different angles, rotations, and distances making sure that the pattern was clearly visible. I used the default recording capability of the Hololens for that instead of the FrameSaver application of the project, because that didn't work for me. I then resized the images to the resolution I wanted to use in my project later. After having resized the images, I fed them into the calibrate.py script, which calculated the camera matrix and distortion coefficients for me. I then used these values in my project to undistort the camera image, which is necessary for the ArUco detection to work correctly.

### ICP-algorithm-in-CSharp

[GitHub Repository](https://github.com/doesluck1026/ICP-algorithm-in-CSharp/)

This is the repository from which I got the ICP algorithm implementation for C#. Specifically, I used the [ICP.cs](https://github.com/doesluck1026/ICP-algorithm-in-CSharp/blob/master/ICP_Algorithm_In_CS/ICP_Algorithm.WFA/Methods/ICP.cs) file and added one method adapted to my use case to it.