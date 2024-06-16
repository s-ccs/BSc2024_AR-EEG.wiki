# Installation

## 0. Prerequisites

### Unity Hub

In order to modify and compile the Unity project you need to have the Unity Engine installed. The Unity Engine can be installed through the Unity Hub. It can be downloaded from the official Unity website: [Unity Download](https://unity.com/de/download).

Follow the instructions of the Unity Hub installer. To use the Unity Engine you need to have a Unity Account with a free personal license.

![Unity Engine necessary modules](/images/installation/UnityEngineModules.jpg)

This project was developed with Unity 2022.3.20f1. When installing the Unity Engine make sure to select the following modules:
- "Universal Windows Platform Build Support"
- "Windows Build Support (IL2CPP)"

The installation of the Unity Engine also installs a version of Visual Studio Community. While installing Visual Studio you have to select Unity support.

### Git

Additionally you need to have Git installed on your system.
Windows users can download Git from the official website: [Git Download](https://git-scm.com/download/win).

For other operating systems follow instructions for the specific operating system.

### CMake

In order to compile necessary libraries you need to have CMake installed on your system.

CMake can be downloaded from the official website: [CMake Download](https://cmake.org/download/).


## 1. OpenCV Compilation

The BThesis Library needs compiled OpenCV libraries to work.

### 1. Download OpenCV source code

Download the OpenCV source code from the following GitHub repository: [OpenCV GitHub](https://github.com/opencv/opencv).
You can clone the repository or download the source code as a zip file.

This project was developed with OpenCV 4.10.0.

Extract the ZIP archive if necessary.

### 2. CMake Configuration

Open the CMake GUI

![CMake GUI OpenCV Folders](/images/installation/CMakeOpenCVFolders.jpg)

Then select the folder of the OpenCV source code as the source code folder.

Create a new folder for the build files. In this case create a folder called "build" in the OpenCV source code folder and select this folder as the build folder.

Click on the "Configure" button at the bottom of the CMake GUI.

If CMake asks for a generator for the project select the Visual Studio version, which was installed by Unity. In this case "Visual Studio 17 2022".

![CMake GUI OpenCV Configuration](/images/installation/CMakeOpenCVConfiguration.jpg)

After the configuration is done, the CMake GUI will show a list of configuration options, which may be marked red.

Now you need to **DESELECT** the following options:
- BUILD_DOCS
- BUILD_EXAMPLES
- BUILD_PERF_TESTS
- BUILD_TESTS

And **SELECT** the following option:
- BUILD_opencv_world

After deselecting and selecting the necessary options click on the "Configure" button again.

### 3. Compilation

When the configuration is done click on the "Generate" button to generate the Visual Studio project files.

Go into the build files folder you created and selected earlier. In the Explorer Shift-Right Click and click on "Open PowerShell window here".

In the PowerShell windows type the following command and press Enter:

```powershell
cmake --build . --config Release --target INSTALL
```

This will compile OpenCV into the "install" directory inside of the "build" folder.

## 2. Compilation of the BThesisCV library

Now that you have compiled OpenCV, you can continue to compile the BThesisCV library.

### 1. Open the Project

If you haven't cloned or downloaded the BSc2024_AR-EEG repository yet, do so now.

The BThesisCV project is located in the "src/BThesisCV" directory. Open the "BThesisCV.sln" solution file in Visual Studio.

If Visual Studio complains about missing workloads, select all of them and let Visual Studio install those. Upon opening the Visual Studio solution it may ask you if you are sure to open the project. Click on "Open".

### 2. Configure Dependencies

Choose whether you want to build the project with Debug or Release configuration. This can be done by selecting the configuration in the top bar of Visual Studio.

Then open the Properties of the project by right-clicking on the "BThesisCV" project in the right hand explorer sidebar and clicking on "Properties" in the context menu.

![BThesisCV VC++ Directories Configuration](/images/installation/BThesisCVConfiguration1.jpg)

In the properties window navigate to "VC++ Directories".
There you need to replace the OpenCV path of the "Include Directories" with the path to the "install/include" directory of the OpenCV build.
You can replace the path by clicking on the path and then on the small arrow pointing down at the end of the input and clicking on "Edit...". You can then edit the path in the small window that opens up.

Also replace the path of the "Library Directories" with the path to the "install/x64/vc17/lib" directory of the OpenCV build.

![BThesisCV C/C++ General Configuration](/images/installation/BThesisCVConfiguration2.jpg)

In the "C/C++" - "General" section replace the path of the "Additional Include Directories" with the path to the "install/include" directory of the OpenCV build.

After replacing all the paths you can close the Properties window by clicking on "OK".

### 3. Build the Project

Now to build the project, right-click on the solution in the right hand sidebar and click on "Build Solution".

After the compilation is done the resulting "BThesisCV.dll" file will be located in the "BThesisCV/x64/Release" directory.
You can now close Visual Studio.


## 3. Set-up of the Unity project

Now that all dependencies are prepared you can set up the Unity project.

Open Unity Hub and go to "Projects". Then click the "Add" button in the top and select the "AR EEG" Folder located at "src/AR EEG" and click "Open".

Depending on what version of the Unity Engine you have installed it will ask you to confirm the upgrade of the project to the version of the Unity Engine you have installed. You can also download the original version used by the project if you want. In case you have chosen to use a newer version click on "Change version".

While opening the project Unity might ask if you want to open the project, which was made in another version. Click on "Continue".

After Unity has opened the project you need to copy multiple files into the Assets folder of the project.

- Copy the "opencv_world4100.dll" from the OpenCV directory "build/install/x64/vc17/bin" into the "AR EEG/Assets/Plugins/" directory.
- Copy the "BThesisCV.dll" from the BThesisCV project directory "BThesisCV/x64/Release" into the "AR EEG/Assets/Plugins/" directory.

After copying all files select each DLL in Unity and check whether they are excluded from any platform. This can be checked in the inspector panel on the right after clicking on one DLL in the Explorer in Unity. The DLLs should not be excluded from any platform.


## 4. Compilation of the Unity project

![Unity Project Build Settings](/images/installation/UnityCompilation1.jpg)

Click on "File" in the menu of Unity and then click on "Build Settings". In the window that opens up make sure to select "Universal Windows Platform" on the left. If this wasn't selected before click on "Switch Platform" in the bottom right.

Then make sure that the Architecture is set to "ARM 64-bit", the setting "Build and Run on" is set to "Local Machine" and the Build Configuration is set to "Release".

After that you can click on Build, which will ask you for a directory for the build files. After selecting a directory Unity will generate the Visual Studio files for the Unity project. It will open a new Explorer window when it is done.

Open the earlier selected Build directory and open the "AR EEG.sln" solution in Visual Studio.

Click on "Project" in the top menu and select "Publish" and "Create App Packages...". In the separate window select "Sideloading" and click on "Next". Then click on "Next" again.

Select "ARM64" as the architecture and choose "Release (ARM64) in the dropdown next to it. Now click on "Create" and wait for it to finish compilation.

This will result in an App Package, which can be used to install the application on the Hololens. It will be located in the directory "AppPackages/AR EEG/AR EEG_X.X.X.X_ARM64_Test".

## 5. Deploying the Unity Application on the Hololens

There are multiple ways to sideload applications on the Hololens. Look up your favorite way and follow those instructions.

In this case we sideload the application using the web interface (Windows Device Portal) of the Hololens. This web interface needs to be enabled on the Hololens.

To enable the web interface open the settings of the Hololens and navigate to "Update & Security" -> "For developers". There you can enable the "Device Portal" setting. It will show you the IP Adress of the Hololens in its network. Make sure your PC is connected to the same Network as the Hololens.

Then open up the Device Portal by accessing the IP Adress of the Hololens in a browser.

In the Device Portal click on "Views" and then "Apps". In the top left of the page select "Local Storage" and click on "Choose File" to select the App Package you created earlier. Then click on "Install" to install the application on the Hololens. Wait for it to finish uploading and installing. After that the application is installed on the Hololens and can be started.