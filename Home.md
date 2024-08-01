Welcome to the wiki pages for the project BSc2024_AR-EEG!

This is the repository accompanying the Bachelor Thesis "Augmented Reality to improve EEG cap preparation". It contains all the code and documentation necessary to install and set up this application.

This project uses Unity as the main project, which is designed to run on the Microsoft Hololens 2. It might be possible to adapt the project for other AR headsets, like the Meta Quest.
It uses a separate library containing code using OpenCV for computer vision tasks.

It uses ArUco markers to track the position of the EEG cap with the camera of the Hololens. It can use five markers to scale, rotate, and transform the virtual representation of the EEG cap to match up with the real one.

This wiki includes installation and setup instructions, as well as an explanation for most of the projects and Python scripts in this repository.

## Folder Structure

```
│
├── report
│   ├── proposal                    Proposal PDF
│   ├── thesis                      All files related to the final thesis
│   └── talks                       All files related to the Midterm & Final-Talk
│       ├── Mid-Term Presentation
│       └── Final Presentation
│
└── src                             Source Code of this project
    ├── AR EEG                      Main Unity Project
    ├── BThesisCV                   Visual Studio Library project including all code that uses OpenCV
    ├── LSL                         All files related to the LSL part of this project
    └── OpenCVTests                 Several test scripts, which were used to test OpenCV

```

## Installation

There is a [detailed installation guide](Installation.md) available, which explains how to compile the projects and how to run it.

## Setup

The [setup guide](Setup.md) explains how to set up the EEG cap, the LSL Bridge, and the Hololens to use this application.