## OpenCVTests

This directory contains many Python scripts, which were used to test OpenCV Computer Vision code. It also includes some files like the 3D Electrode Positions of the EEG cap.

The following explanations for the files are more or less in chronological order of me creating and experimenting with them.

### CA-106.nlr....

Those files contain the 3D positions of the EEG cap. There is an original one, which is called "CA-106.nlr.elc". There is a cleaned version for scripts, one which has 3 colors of the electrodes in it and one which has 4 different colors in it. There is also one, which only contains one half of the electrodes.

The files are used in different scripts to get the pre-defined 3D positions of the electrodes in case they are needed.


### shapeDetectionTest.py

This script uses OpenCV to take camera frames and process them. It converts frames to greyscale, blurs them, applies a threshold and a bit more to make the detection of electrodes simpler. The first iteration of this script used contours to detect the positions of electrodes in the camera frame. But after some testing, I switched to HoughCircles and also another attempt with contours. I also played around with FeatureMatchers in OpenCV and tried the BFMatcher with ORB features and SIFT features and a FLANNMatcher. The Feature Matching attempts did not work out as well.

### customFeatureMatcher.py

After the Feature Matching algorithms with a reference image of one electrode did not work out, I tried to implement custom features (only positions of electrodes), which I could use with a feature matcher. This script has a similar structure to the shapeDetectionTest.py script. I tried FlannBasedMatchers again. After this hasn't worked out I wanted to try an Iterative Closest Point algorithm to match the predefined electrodes from Unity and the detected electrodes from the camera in order to map labels to the detected electrodes. But this also hasn't worked out that well.


### convertElectrodePositions.py

This file was used in combination with the prior script and some of the following scripts. It takes the 3D position files and converts the values to a format, which I could just copy and paste into the Python scripts. The file "virtualPoints.txt" contains the 2D positions from Unity (virtual electrode positions mapped to a virtual camera frame), which were used in the ICP algorithm.


### electrodeDetection.py

This script tries to find electrodes by using a reference template image again. It uses the "matchTemplate" function from OpenCV. Not much to say about it.

### ElectrodeColorSequenceTest.py

This script was used to test the possibility of identifying electrodes based on the colors of their neighbors. It just had some handwritten definitions and was used to test the idea.

### ColorSequenceGenerator.py

After all the prior attempts hadn't worked out that well, we wanted to try using the colors of the electrodes and the surrounding electrodes to identify labels for the electrodes. This script was used to generate the reference color sequences for each electrode. Initially, I used a simple distance to determine the neighbors of each electrode and sorted those by angle to get a color sequence for each electrode. This wasn't very good, so to improve this I converted the 3D positions into a spherical coordinate system. Then to get neighbors, the script rotates all positions so that the focused electrode is in the center of the spherical coordinate system. The i can use the angle Theta and Phi to gather neighbors and the sequences.

Those are written to the file "output.txt". very original.

### ColorSequenceTester.py

This script takes the output of the ColorSequenceGenerator.py script. It then checks each sequence against all others to find duplicates. This could be used to generate predefined electrode positions, which had no duplicate sequences in them.

### customFeatureMatcherEllipsis.py

This is the script that I worked on the most. It contained many different tests and has gone over many different iterations.

In its current form, it takes either a camera feed or a recorded video from the Hololens as input. It then has the same image processing as the first few OpenCV test scripts. The difference after that is that I tried ellipse fitting to find electrode positions. It uses Canny and findContours to detect contours, which then get filtered by the shape. Then it uses the "fitEllipse" function from OpenCV to get ellipse values for each "blob" in the image. To reduce false detection some more filtering happens, which excludes duplicate detections and checks some shape-related properties of each detected "blob".

After detecting electrodes, it creates a mask for each electrode, which isolates the electrode from the image and removes the center grey area. This mask is used to determine the average hue value of the electrode. This hue value then got mapped to a color (green, yellow, blue, and purple).

To determine the neighbors of each detected electrode, in its current form, the script projects all detected electrodes onto a hemisphere, so that it can get neighbors without being affected by the perspective warp on the edge of the cap in the camera frame. Earlier versions used a simple distance or an "ellipse radius" around each electrode to determine neighbors.

After determining the neighbors of each electrode, the script is able to generate the detected color sequence of each electrode, which then can be used to compare it against the predefined sequences.

In its current form, the script then uses a backtracking algorithm, which is explained below, to identify each detected electrode. If it finds dome matches, it then can pass those into a solvePNP function from OpenCV to calculate the 3D positions of the detected electrodes.

### ColorSequenceGeneratorAssignmentProblem.py

This script is a copy of the "ColorSequenceGenerator.py" script but with minor modifications. It also includes distances between each electrode, which are needed for the assignment problem approach.

### customFeatureMatcherEllipsisAssignmentProblem.py

This script is based on the script "customFeatureMatcherEllipsis.py" and contains a good first part of it. It differs in the identifying process. After determining the colors for each detected electrode, it constructs a cost matrix, which contains metrics like the distance between electrodes, their color, and the colors of their neighbors. The cost matrix is then passed into a linear_sum_assignment function of scipy, which solves the assignment problem for the detected and predefined electrodes.

This also did not work well.

### SubgraphMatchingTest.py

This script was a try to solve the identification of detected electrodes with a subgraph matching algorithm. I haven't put much work into this approach, but it doesn't work with a normal isomorphism check, because there will always be some differences in the predefined and detected electrodes. Some kind of noisy matching would be needed.

### ColorSequenceGeneratorBacktrackingAlgo.py

This script is also a copy of the "ColorSequenceGenerator.py" script but with some modifications. It also includes distances between each electrode and the "face position". It uses an electrode in the front of the cap as the face position. This metric was needed for the backtracking algorithm.

### RecursiveBacktrackAlgo.py

This script contains a test using a backtracking algorithm for assigning labels to detected electrodes. It starts at one electrode and gathers all possible labels (called assignments) for this electrode. It then calls itself recursively for each possible assignment. In each level, it assigns another electrode to one possible label.

This means it is trying, not all, but many different possible assignments for all detected electrodes and checks, whether they are correct by using color and neighbors. It also used the "distance to face" as a metric to determine the possible labels.

This worked better than the attempts before, but it needed a starting point. The starting point in most tests was the electrode CZ, because it had the only unique color sequence of neighbors of all electrodes. But sometimes I also tested with different neighbors of CZ preassigned.

The biggest problem with this algorithm is that it takes way too much time to test all possible assignments.

### IterativeAlgorithmTest.py

This script tests an iterative approach to the label assignment problem. It checks each electrode after another and removes impossible labels for each electrode. It then can assign a label to an electrode, if it has only one possibility left. This assignment can then be used to exclude more labels from other electrodes. It also includes some more checks like color, "distance to face" and neighbors. It also checks if there are multiple electrodes, which have the same possibilities in order to exclude those from others.

This algorithm worked even better than the recursive algorithm, but it still needs a starting point. I also used CZ and sometimes neighbors of it as a starting point.
And there are some scenarios in which this algorithm never stops because it can't find a solution.

The test script "customFeatureMatcherEllipses.py" already includes a version of this iterative algorithm, which I used to test the algorithm with an actual video.

### arucoDetection.py

This script was used to test the detection and tracking of ArUco markers with a webcam. It uses OpenCV to capture camera frames and convert them into a greyscale image. After that, it uses OpenCV's algorithm for ArUco detection and estimates the poses of those markers. These positions could later be used in Unity to get the 3D position of ArUco markers in the Unity world.

### customFeatureMatcherEllipsisAruco.py

This script contains a good part of the original "customFeatureMatcherEllipsis.py" script until the point, where it identifies the colors of electrodes. After that, it just contains the "arucoDetection.py" script to detect ArUco markers in the camera feed. It does nothing else and is kind of redundant.


## LSL

### LSLHoloBridge

This directory includes the Python code from the LSLHoloBridge Repository from Felix Kroll, which can be accessed here [LSLHoloBridge](https://gitlab.csl.uni-bremen.de/fkroll/LSLHoloBridge).

### HoloLSLBridge.py

This script contains the code for the LSL Bridge to the Hololens. It looks for a running LSL Stream and then waits for the Hololens to connect. After the Hololens connects, it sends the LSL Stream to the Hololens.

### LSLTestStream-10Float.py

This script spins up a test LSL EEG stream with 10 channels. The values of each channel are random floats between 0 and 1. It is used to test the LSL Bridge and the Hololens App.


## BThesisCV-x64

This is a Visual Studio Project, which results in a DLL file that can be imported into the Unity project. It contains all the OpenCV code, which has to be in C++. The code is a result of the different tests in the OpenCVTests directory.

One part of this code is the detection of electrodes by using contours and filtering for ellipses. It returns a list of 2D positions and colors of the detected electrodes.

The other part of this is the ArUco detection and tracking. It also runs the pose estimation for each ArUco marker and returns a list of 2D positions, 3D positions, and sizes of the detected ArUco markers. This is currently used in the Unity project to get the 3D positions of the ArUco markers in the Unity world.

## BThesisCV

This is a copy of the BThesisCV-x64 project but is a UWP DLL, which will be compiled into an ARM64 DLL. This is necessary for the Hololens 2 to use the DLL in the Unity project. It only contains the code for detecting ArUco markers and not the electrode detection code.

## AR EEG

This is the Unity project, which combines everything. It uses the BThesisCV DLL to get the 3D positions of the ArUco markers in the Unity world. It also uses the LSLHoloBridge to get the LSL Stream from the PC and displays the EEG data on the electrodes in AR.

The project is built for the Hololens 2 and uses the MRTK3 for the UI and the interaction with the Hololens.

All of the interesting stuff is in the "Assets" folder of the Unity project. There are several subfolders, some of which I'll explain in the following sections.

### Models

This folder contains all 3D models used in this project. This is currently a Photoscan of the EEG cap on the styrofoam head and a circle 3D model with a hole, which is used as a temporary visualization for the electrodes until there is a better one.

### Plugins

This folder contains all external DLLs, that need to be imported into the project. In the Plugins folder itself, there are DLLs for x64 systems. There is the BThesisCV DLl, which contains all of the OpenCV code. Then there is a HoloLensCameraStream DLL, which is the dummy part of the HoloLensCameraStream project so that the unity project can be run in the Editor even though it only works for the Hololens. [HoloLensCameraStream](https://github.com/EnoxSoftware/HoloLensCameraStream) is the GitHub repository of this DLL and it contains a better explanation of the 2 DLLs that come with it. Lastly, there is an "opencv_world" DLL, which is OpenCV compiled for x64 and is needed for the BThesisCV DLL to work.

But there is also a subfolder called "WSA", which stands for Windows Store Apps. This folder contains the DLLs built for ARM64, which are needed to run the Unity application on the Hololens. It contains all of the DLLs ARM64 versions from above. The HoloLensCameraStream DLL is the actual DLL, which is not just a dummy.

### Prefabs

This folder contains all of the Prefabs of the Unity project. Prefabs are premade components, which can be reused in the project multiple times.

The "Electrode" prefab is just the 3D model of the ring with a script attached to it, which handles displaying impedance values as colors. This is used by the following prefabs.

Then there is also the "EEGCapV2" prefab, which contains the components needed to initialize the "virtual electrodes" by creating an "Electrode" prefab for each electrode at its predefined position. It also contains the 3D mesh of the EEG cap for testing purposes. This prefab is not meant to be used alone.

The "QRCode" and "QRCodeBack" prefabs use the "EEGCapV2" prefab. They additionally add components that are necessary to align the electrodes with the actual cap based on QR codes on the front and the back respectively.

There is also a prefab called "EEGCapAruco", which is the latest version of the EEG cap prefabs. It works similarly to the QR code version but uses 5 ArUco markers instead of QR codes to align the electrodes with the cap.

The "LSLStreamSelector" prefab is a UI window, which was used to display all detected LSL streams on the network. The user then could select one to connect to. It used the "LSLStreamItem" prefab, which is the UI stuff for a single stream in the list. However, since the LSL libraries are not compatible with ARM64, this was reworked a bit to contain an IP Address input field, which can be used to connect to a specific IP Address. This needs to be a computer running the LSLHoloBridge.

The "SpatialMeshPrefab" just contains the necessary components to display the spatial mesh of the Hololens and to make it interactable. This is not used anymore but may be interesting in the future. The idea was to use the spatial mesh to detect the EEG cap and place the electrodes on it, but the spatial mesh is too rough and not accurate enough for this.

Then there is the prefab "ArucoMarker", which is used to visualize detected ArUco markers in 3D space. It is used to help the user check, whether all the ArUco markers have been detected at the correct positions.

### Scenes

This folder contains all the Unity scenes. There is one called "SimpleQRAlignment", which was used to test the alignment of the electrodes with the EEG cap using QR codes. It is not used anymore. The scene that is used currently is called "ArucoAlignment" and it contains everything needed to use this project with ArUco markers.

### Scripts

The Scripts folder contains all C# Scripts used in this project. There are several subfolders in this folder, which are separated into different categories. All of the scripts, which are currently in use and some more contain comments and explanations themselves, but this documentation is meant to explain the scripts on a higher level.

#### Camera

The Camera folder contains all scripts related to the detection of stuff through the camera.

The script "CameraTest" contained test code to get frames from the Hololens camera via the PhotoCapture API. It then feeds the camera frames into an old version of BThesisCV, which has the electrode detection code in it. The detected electrodes were then used to test some assignment algorithms and to display them temporarily. This hasn't worked out to work.

After this, I tested the "HoloLensCameraStream" API, which was supposed to be a better way of getting camera frames without taking a second every time. This already uses the ArUco detection. It worked but wasn't better than the PhotoCapture API and had some problems with providing the parameters of the LocatableCamera, which means it wasn't possible to get the camera to world matrix of the camera. This matrix is needed to transform the 3D position OpenCV calculates into the Unity world.

So I switched back to the PhotoCapture API with the script "CameraTestNewAlgoOldStream". This is almost the same code as the script before, but it uses the PhotoCapture API and it contains some more code, which lets the image processing happen on a separate thread. This improves the freezing of the application every time a frame is taken and processed.

The final version of this code is put into the "ArucoManager" script. It contains the same code but is refactored a bit to be cleaner and contains some comments to explain everything.

The script "ArucoCalibrationUI" contains the code to display detected ArUco markers in the alignment UI window. It also receives button press events for the "Calibrate" and the "Reset Calibration" buttons and passes them to the "ElectrodeInitializer" script, which is explained further below.

The last script in this folder is called "VirtualExporter" and it was used to take the 3D positions of the "virtual electrodes" in Unity and output the 2D positions, where the electrodes are on the screen. It was used to get the "virtual electrodes" positions for the OpenCV tests.

#### Electrodes

This folder contains scripts related to displaying LSL stream values in AR. The "ElectrodeDisplay" script is added for every electrode and registers itself to the LSL client. It then receives its LSL value and is responsible for displaying the value. Currently, it changes the color of the Electrode "ring" model based on the impedance value of the electrode.

Then there is the "ElectrodeInitializer" script. It contains all the predefined 3D positions of the electrodes and uses them to create a new "Electrode" prefab for each electrode. It then rotates the prefab, so that it "points" towards the center of the head. That is not the most accurate rotation for all electrodes, but it worked ok for now. The script also contains all the code for aligning the electrodes in different ways. There is code in it for taking the positions of detected ArUco markers and using them for calibrating the position, rotation, and scale of the electrodes. It then updates the position every time some ArUco marker is detected. It also contains the code for manual alignment with the manual alignment sliders in the alignment UI window.

The folder also includes a script called "ElectrodeInitializerBackup", which is an older version of the script above, but just stored as a backup in case it was needed again.

The last script in this folder is the "ManualAlignmentController". It takes values, which are input using the manual alignment sliders in the UI, and sends those to the "ElectrodeInitializer" script.

#### ICP

This folder contains just one file, which is called "ICPDL". This file is an implementation of the Iterative Closest Point algorithm in C#. The DL in the name of the file stands for "Download" because I used an implementation from this Repository: [ICP-algorithm-in-CSharp](https://github.com/doesluck1026/ICP-algorithm-in-CSharp/). I just added a method fitted for my purpose, which I could call.

#### LSL

This folder contains all scripts related to the LSL Reception. The script "LSLStreamManager" contains all the code to find and connect to LSL streams on the network. It uses the LSL library, which is not compatible with ARM64, so this script is not used anymore, but I left it in in case of future compatibility.

The new version called "LSLStreamManagerNewClient" uses the [LSLHoloBridge](https://gitlab.csl.uni-bremen.de/fkroll/LSLHoloBridge/) project. It uses a Python script on a companion computer, which receives an LSL stream and sends it to the Hololens. This script takes an IP Address to connect to the companion script and then receives the LSL values. The electrode visualizations register themselves to this script to receive their values.

The files "LSLClient" and "NTPSync" are from the LSLHoloBridge project and handle the reception of values over the network.

The scripts "LSLStreamSelector" and "LSLStreamItem" are used by their respective prefabs, which are used to display available LSL streams and to connect to them. Also reworked to take an IP Address as an input and connect to that instead. After a connection to a stream has been made the "LSLStreamInfoUI" script is used to display the stream information, like name, hostname, samples per second, etc., in the UI. It is unable to display all of the information with the current LSL Client and was originally designed to work with the LSL library.

#### QRTracking

This folder contains all scripts related to the tracking of QR codes. There is a "QRCodeManager" script, which uses the "Microsoft.MixedReality.QR" API of the Hololens to use the QR code detection of the Hololens itself. If there is a QR code detected, it creates a new QRCode Prefab. It uses a QRCodeWatcher for this.

The "QRCodeTracker" script then takes a SpatialGraphNode from the Hololens, which was assigned to this respective QR code, and updates its position based on the position of the SpatialGraphNode.