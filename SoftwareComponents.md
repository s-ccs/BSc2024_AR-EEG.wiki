## OpenCVTests

This directory contains many Python scripts, which were used to test OpenCV Computer Vision code. It also includes some files like the 3D Electrode Positions of the EEG cap.

The following explanations for the files is more or less in chronological order of me creating and experimenting with them.

### CA-106.nlr....

Those files contain the 3D positions of the EEG cap. There is an original one, which is called "CA-106.nlr.elc". There is a cleaned version for scripts, one which has 3 colors of the electrodes in it and one which has 4 different colors in it. There is also one, which only contains one half of the electrodes.

The files wre used in different scripts to get the pre-defined 3D positions of the electrodes in case they were needed.


### shapeDetectionTest.py

This script uses OpenCV to take camera frames and to process them. It converts frames to greyscale, blurs them, applies a threshold and a bit more to make detection of electrodes simpler. The first iteration of this script used contours to detect the positions of electrodes in the camera frame. But after some testing i switched to HoughCircles and also another attempt with contours. I also played around with FeatureMatchers in OpenCV and tried the BFMatcher with ORB features and SIFT features and a FLANNMatcher. The Feature Matching attempts did not work out as well.

### customFeatureMatcher.py

After trying out the Feature Matching algorithms with a reference image of one electrode did not work out, i tried to implement custom features (only positions of electrodes), which i could use with a feature matcher. This script has a similar structure to the shapeDetectionTest.py script. I tried FlannBasedMatchers again. After this hasn't worked out i wanted to try an Iterative Closest Point algorithm to match the predefiend electrodes from Unity and the detected electrodes from the camera in order to map labels to the detected electrodes. But this also hasn't worked out that well.


### convertElectrodePositions.py

This file was used in combination with the prior script and some of the following scripts. It takes the 3D position files and converts the values to a format, which i could just copy and paste into the python scripts. The file "virtualPoints.txt" are the 2D positions from Unity (virtual electrodes positions mapped to a virtual camera frame), which were used in the ICP algorithm.


### electrodeDetection.py

This script tries to find electrodes by using a reference template image again. It uses the "matchTemplate" function from OpenCV. Not much to say about it.

### ElectrodeColorSequenceTest.py

This script was used to test the possibility of identifiying electrodes based on colors of its neighbors. It just had some handwritten definitions and was used to test the idea.

### ColorSequenceGenerator.py

After all the prior attempots haven't worked out that well, we wanted to try using the colors of the electrodes and the sorrounding electrodes to identify labels for the electrodes. This script was used to generate the reference color sequences for each electrode. Initially i used a simple distance to determine neighbors of each electrode and sorted those by angle to get a color sequence for each electrode. This wasn't very good, so to improve this i convert the 3D positions into a spherical coordinate system. Then to get neighbors, the script rotates all positions so that the focused electrode is in the center of the spherical coordinate system. The i can use the angle Theta and Phi to gather neighbors and the sequences.

Those are written to the file "output.txt". very original.

### ColorSequenceTester.py

This script takes the output of the ColorSequenceGenerator.py script. It then checks each sequence against all others to find duplicates. I then could use this to generate predefined electrode positions, which had no duplicate sequences in it.

### customFeatureMatcherEllipsis.py

This is the script that i worked on the most. It contained many different tests and has gone over many different iterations.

In its current form, it takes either a camera feed or a recorded video from the Hololens as an input. It then has the same image processing as the first few OpenCV test scripts. The difference after that is that i tried ellipse fitting to find electrode positions. It uses Canny and findContours to detect contours, which then get filtered by the shape. Then it uses the "fitEllipse" function from OpenCV to get ellipse values for each "blob" in the image. To reduce false detection some more filtering happens, which excludes duplicate detections and checks some shape related properties of each detected "blob".

After detecting electrodes, it creates a mask for each electrode, which isolates the electrode from the image and removes the center grey area. This mask is used to determine the average hue value of the electrode. This hue value then got mapped to a color (green, yellow, blue and purple).

To determine neighbors of each detected electrode, in its current form, the script projects all detected electrodes onto a hemisphere, so that it can get neighbors without being affected by the perspective warp on the edge of the cap in the camera frame. Earlier versions used a simple distance or an "ellipse radius" around each electrode to determine neighbors.

After determining neighbors of each electrode, the script is able to generate the detected color sequence of each electrode, which then can be used to compare it against the predefined sequences.

In its current form the script then uses a backtracking algorithm, which is explained below, to identify each detected electrode. If it finds dome matches, it then can pass those into a solvePNP function from OpenCV to calculate 3D positions of the detected electrodes.

### ColorSequenceGeneratorAssignmentProblem.py

This script is a copy of the "ColorSequenceGenerator.py" script, but with minor modifications. It also includes distances between each electrode, which are needed for the assignment problem approach.

### customFeatureMatcherEllipsisAssignmentProblem.py

This script is based on the script "customFeatureMatcherEllipsis.py" and contains a good first part of it. It differs in the identifying process. After determining the colors for each detected electrode, it constructs a costMatrix, which contains metrics like distance between electrodes, their color and colors of its neighbors. The costMatrix is then passed into a linear_sum_assignment function of scipy, which solves the assignment problem for the detected and predefined electrodes.

This also did not work good.

### SubgraphMatchingTest.py

This script was a try to solve the identification of detected electrodes with a subgraph matching algorithm. I haven't put much work into this approach, but i doesn't work with a normal isomorphism check, because there will always be some differences in the predefined and detected electrodes. Some kind of noisy matching would be needed.

### ColorSequenceGeneratorBacktrackingAlgo.py

This script is also a copy of the "ColorSequenceGenerator.py" script, but with some modifications. It also includes distances between each electrode and the "face position". It uses an electrode in the front of the cap as the face position. This metric was needed for the backtracking algorithm.

### RecursiveBacktrackAlgo.py

This script contains a test of using a backtracking algorithm for assigning labels to detected electrodes. It starts at one electrode and gathers all possible labels (called assignments) for this electrode. It then calls itself recursively for each possible assignment. In each level it assignes another electrode to one possible label.

This means it is trying, not all, but many different possible assignments for all detected electrodes and checks, whether they are correct by using color and neighbors. It also used the "distance to face" as a metric to determine the possible labels.

This worked better then the attempts before, but it needed a starting point. The starting point in most tests was the electrode CZ, because it had the only unique color sequence of neighbors of all electrodes. But sometimes i also tested with different neighbors of CZ preassigned.

The biggest problem of this algorithm is that it takes way too much time to test all possible assignments.

### IterativeAlgorithmTest.py

This script tests an iterative approach to the label assignment problem. It check each electrode after another and removes impossible labels for each electrode. It then can assign a label to an electrode, if it has only one possibility left. This assignment can then be used to exclude more labels from other electrodes. It also includes some more check like color, "distance to face" and neighbors. It also checks if there are multiple electrodes, which have the same possibilities in order to exclude those from others.

This algorithm worked even better than the recursive algorithm, but it still needs a starting point. I also used CZ and sometimes neighbors of it as a starting point.
And there are some scenarios in which this algorithm never stops, because it can't find a solution.

The test script "customFeatureMatcherEllipses.py" already includes a version of this iterative algorithm, which i used to test the algorithm with an actual video.

### arucoDetection.py

This script was used to test the detection and tracking of ArUco markers with a webcam. It uses OpenCV to capture camera frames and converts them into a greyscale image. After that it uses OpenCV's algorithm for ArUco detection ans estimates the poses of those markers. These position could later be used in Unity to get the 3D position of ArUco markers in the Unity world.

### customFeatureMatcherEllipsisAruco.py

This script contains a good part of the original "customFeatureMatcherEllipsis.py" script until the point, where it identifies the colors of electrodes. After that it just contains the "arucoDetection.py" script to detect ArUco markers in the camera feed. It does nothing else and is kind of redundant.


## LSL

### LSLHoloBridge

This directory includes the Python code from the LSLHoloBridge Repository from Felix Kroll, which can be accessed here [LSLHoloBridge](https://gitlab.csl.uni-bremen.de/fkroll/LSLHoloBridge).

### HoloLSLBridge.py

This script contains the code for the LSL Bridge to the Hololens. It looks for a running LSL Stream and then waits for the Hololens to connect. After the Hololens connected, it sends the LSL Stream to the Hololens.

### LSLTestStream-10Float.py

This script spins up a test LSL EEG stream with 10 channels. The values of each channel are random floats between 0 and 1. It is used to test the LSL Bridge and the Hololens App.


## BThesisCV-x64

This is a Visual Studio Project, which results in a DLL file that can be imported into the Unity project. It contains all the OpenCV code, which has to be in C++. The code is a result from the different tests in the OpenCVTests directory.

One part of this code is the detection of electrodes by using contours and filtering for ellipses. It returns a list of 2D positions and colors of the detected electrodes.

The other part of this is the ArUco detection and tracking. It also runs the pose estimation for each ArUco marker and returns a list of 2D positions, 3D positions and sizes of the detected ArUco markers. This is currently used in the Unity project to get the 3D positions of the ArUco markers in the Unity world.

## BThesisCV

This is a copy of the BThesisCV-x64 project, but is a UWP DLL, which will be compiled into a ARM64 DLL. This is necessary for the Hololens 2 to use the DLL in the Unity project. It only contains the code for detecting ArUco markers and not the electrode detection code.

## AR EEG

This is the Unity project, which combines everything together. It uses the BThesisCV DLL to get the 3D positions of the ArUco markers in the Unity world. It also uses the LSLHoloBridge to get the LSL Stream from the PC and displays the EEG data on the electrodes in AR.

The project is built for the Hololens 2 and uses the MRTK3 for the UI and the interaction with the Hololens.