## 0. Prerequisites

### Unity Hub

In order to modify and compile the Unity project you need to have the Unity Engine installed. The Unity Engine can be installed through the Unity Hub. It can be downloaded from the official Unity website: [Unity Download](https://unity.com/de/download).

Follow the instructions of the Unity Hub installer. To use the Unity Engine you need to have a Unity Account with a free personal license.

[[/images/installation/UnityEngineModules.jpg|Unity Engine necessary modules]]

This project was developed with Unity 2022.3.20f1. When installing the Unity Engine make sure to select the following modules:
- "Universal Windows Platform Build Support"
- "Windows Build Support (IL2CPP)"

The installation of the Unity Engine also installs a version of Visual Studio Community. While installing Visual Studio you have to select Unity support.

### Git

Additionally, you need to have Git installed on your system.
Windows users can download Git from the official website: [Git Download](https://git-scm.com/download/win).

For other operating systems follow instructions for the specific operating system.

### CMake

In order to compile necessary libraries you need to have CMake installed on your system.

CMake can be downloaded from the official website: [CMake Download](https://cmake.org/download/).


## 1. OpenCV Compilation

> [!NOTE]
> The compilation of OpenCV is only necessary if you need another version or want to update the BThesisCV library.
> Otherwise the OpenCV DLLs used in the project are already compiled for x64 and ARM64 systems and can be found in the "AR EEG/Assets/Plugins" directory.
> The version of OpenCV as of writing this is: 4.10.0

The BThesis Library needs compiled OpenCV libraries to work.

### 1. Download the OpenCV source code

Download the OpenCV source code from the following GitHub repository: [OpenCV GitHub](https://github.com/opencv/opencv).
You can clone the repository or download the source code as a zip file.

This project was developed with OpenCV 4.10.0.

Extract the ZIP archive if necessary.

Do the same for OpenCV Contrib Modules: [OpenCV Contrib GitHub](https://github.com/opencv/opencv_contrib) and extract them into a folder next to the OpenCV source code.

### 2. CMake Configuration

Open the CMake GUI

[[/images/installation/CMakeOpenCVFolders.jpg|CMake GUI OpenCV Folders]]

Then select the folder of the OpenCV source code as the source code folder.

Create a new folder for the build files. In this case, create a folder called "build" in the OpenCV source code folder and select this folder as the build folder.

Click on the "Configure" button at the bottom of the CMake GUI.

[[/images/installation/CMakeOpenCVArchitecture.jpg|CMake GUI OpenCV Architecture Configuration]]

If CMake asks for a generator for the project select the Visual Studio version, which was installed by Unity. In this case "Visual Studio 17 2022". Select "ARM64" as the Architecture since the Hololens 2 uses an ARM64 processor. Then, select "Specify options for cross-compiling" and click on "Next".

[[/images/installation/CMakeOpenCVArchitecture2.jpg|CMake GUI OpenCV Architecture Configuration continued]]

In the next window put "WindowsStore" as the Operating System, "10.0" as the Version and "ARM64" as the Processor. Click on "Finish".

[[/images/installation/CMakeOpenCVConfiguration.jpg|CMake GUI OpenCV Configuration]]

After the configuration is done, the CMake GUI will show a list of configuration options, which may be marked red.

Now you need to **DESELECT** the following options:
- BUILD_DOCS
- BUILD_EXAMPLES
- BUILD_PERF_TESTS
- BUILD_TESTS
- BUILD_opencv_videoio

And **SELECT** the following option:
- BUILD_opencv_world

And deselect the following options if you want to save some space:
- BUILD_opencv_highui
- BUILD_opencv_python3
- BUILD_opencv_python_bindings_generator
- BUILD_opencv_python_tests
- BUILD_opencv_java
- BUILD_opencv_java_bindings_generator
- BUILD_opencv_js
- BUILD_opencv_js_bindings_generator

Additionally, you need to put the full path of the "opencv_contrib-4.x\modules" directory into the "OPENCV_EXTRA_MODULES_PATH" option.

In order to compile OpenCV for ARM64 you need to add the following options by clicking on Add Entry, Entering the Name, Selecting String Type and setting the value:
- CMAKE_VS_EFFECTIVE_PLATFORMS = "ARM64"

After deselecting and selecting the necessary options click on the "Configure" button again.

Make sure that the option "BUILD_opencv_aruco" is selected. If not, select it and press "Configure" again.

### 3. Compilation

When the configuration is done click on the "Generate" button to generate the Visual Studio project files.

Go into the build files folder you created and selected earlier. In the Explorer Shift-Right Click and click on "Open PowerShell window here".

In the PowerShell windows type the following command and press Enter:

```powershell
cmake --build . --config Release --target INSTALL
```

This will compile OpenCV into the "install" directory inside of the "build" folder.

## 2. Compilation of the BThesisCV library

> [!NOTE]
> The compilation of the BThesisCV library is only necessary if you want to update the library or compile it for another version of OpenCV.
> The current version is already compiled and imported into the Unity project.

Now that you have compiled OpenCV, you can continue to compile the BThesisCV library.

### 1. Open the Project

If you haven't cloned or downloaded the BSc2024_AR-EEG repository yet, do so now.

The BThesisCV project is located in the "src/BThesisCV" directory. Open the "BThesisCV.sln" solution file in Visual Studio.

If Visual Studio complains about missing workloads, select all of them and let Visual Studio install those. Upon opening the Visual Studio solution it may ask you if you are sure to open the project. Click on "Open".

### 2. Configure Dependencies

Make sure to select "ARM64" as the target platform in the top bar of Visual Studio.
Choose whether you want to build the project with the Debug or Release configuration. This can be done by selecting the configuration in the top bar of Visual Studio. It is recommended to build the project with the Release configuration.

Then open the Properties of the project by right-clicking on the "BThesisCV" project in the right-hand explorer sidebar and clicking on "Properties" in the context menu. Also make sure that the correct configuration is selected in the top bar of the Properties window.

[[/images/installation/BThesisCVConfiguration1.jpg|BThesisCV C/C++ General Configuration]]

In the "C/C++" - "General" section replace the path of the "Additional Include Directories" with the path to the "install/include" directory of the OpenCV build.

[[/images/installation/BThesisCVConfiguration2.jpg|BThesisCV Linker General Configuration]]

In the "Linker" - "General" section replace the path of the "Additional Library Directories" with the path to the "install/ARM64/vc17/lib" directory of the OpenCV build.

[[/images/installation/BThesisCVConfiguration3.jpg|BThesisCV Linker Input Configuration]]

Depending on the version of OpenCV you use, you may need to change the name of the OpenCV .lib file in "Additional Dependencies" in the "Linker" - "Input" section. The name of the .lib file should be "opencv_world4100.lib" for OpenCV 4.10.0. You can find your filename in the "install/ARM64/vc17/lib" directory of the OpenCV build.

After replacing all the paths you can close the Properties window by clicking on "OK".

### 3. Build the Project

Now to build the project, right-click on the solution in the right-hand sidebar and click on "Build Solution".

After the compilation is done the resulting "BThesisCV.dll" file will be located in the "BThesisCV/ARM64/Release" directory.
You can now close Visual Studio.


## 3. Set-up of the Unity project

Now that all dependencies are prepared you can set up the Unity project.

Open Unity Hub and go to "Projects". Then click the "Add" button at the top and select the "AR EEG" Folder located at "src/AR EEG" and click "Open".

Depending on what version of the Unity Engine you have installed it will ask you to confirm the upgrade of the project to the version of the Unity Engine you have installed. You can also download the original version used by the project if you want. In case you have chosen to use a newer version click on "Change version".

While opening the project Unity might ask if you want to open the project, which was made in another version. Click on "Continue".

After Unity has opened the project you need to copy multiple files into the Assets folder of the project.

- Copy the "opencv_world4100.dll" from the OpenCV directory "build/install/ARM64/vc17/bin" into the "AR EEG/Assets/Plugins/WSA" directory.
- Copy the "BThesisCV.dll" from the BThesisCV project directory "BThesisCV/ARM64/Release" into the "AR EEG/Assets/Plugins/WSA" directory.

> [!NOTE]
> If DLLs were compiled for x64 instead of ARM64 systems, the files need to go into the parent folder of the "WSA" directory.

After copying all files select each DLL in Unity and check whether they are excluded from any platform. This can be checked in the inspector panel on the right after clicking on one DLL in the Explorer in Unity. The DLLs should not be excluded from any platform.

> [!NOTE]
> The files only need to be copied if changed. The current version of those files is already available

## 4. Compilation of the Unity project

[[/images/installation/UnityCompilation1.jpg|Unity Project Build Settings]]

Click on "File" in the menu of Unity and then click on "Build Settings". In the window that opens up make sure to select "Universal Windows Platform" on the left. If this wasn't selected before click on "Switch Platform" in the bottom right.

Then make sure that the Architecture is set to "ARM 64-bit", the setting "Build and Run on" is set to "Local Machine" and the Build Configuration is set to "Release".

After that, you can click on Build, which will ask you for a directory for the build files. After selecting a directory Unity will generate the Visual Studio files for the Unity project. It will open a new Explorer window when it is done.

Open the earlier selected Build directory and open the "AR EEG.sln" solution in Visual Studio.

Click on "Project" in the top menu and select "Publish" and "Create App Packages...". In the separate window select "Sideloading" and click on "Next". Then click on "Next" again.

Select "ARM64" as the architecture and choose "Release (ARM64) in the dropdown next to it. Now click on "Create" and wait for it to finish compilation.

This will result in an App Package, which can be used to install the application on the Hololens. It will be located in the directory "AppPackages/AR EEG/AR EEG_X.X.X.X_ARM64_Test".

## 5. Deploying the Unity Application on the Hololens

There are multiple ways to sideload applications on the Hololens. Look up your favorite way and follow those instructions.

In this case, we sideload the application using the web interface (Windows Device Portal) of the Hololens. This web interface needs to be enabled on the Hololens.

To enable the web interface open the settings of the Hololens and navigate to "Update & Security" -> "For developers". There you can enable the "Device Portal" setting. It will show you the IP Address of the Hololens in its network. Make sure your PC is connected to the same Network as the Hololens.

Then open up the Device Portal by accessing the IP Address of the Hololens in a browser.

In the Device Portal click on "Views" and then "Apps". In the top left of the page select "Local Storage" and click on "Choose File" to select the App Package you created earlier. Then click on "Install" to install the application on the Hololens. Wait for it to finish uploading and installing. After that, the application is installed on the Hololens and can be started.