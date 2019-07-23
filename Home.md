This project provides tools for developing and maintaining the Magic Lantern Android Studio and application framework. It is also used to capture the instructions for building and testing the source.

# Developer Information
Most of the information for developing Magic Lantern Android Studio can be found on the [project wiki](https://github.com/magic-lantern-android-studio/mle-documentation/wiki).

## Build Instructions
Instructions for building the Magic Lantern SDK for the Android platform can be found [here](https://github.com/magic-lantern-android-studio/mle-tools/wiki/Magic-Lantern-SDK-Build-Environment).

## Tools
The following tools are available:

* **mlbuild.py** - a Python script used to build the SDK in batch mode
* **pull.sh** - a shell script used to pull the source from the Github git repositories
* **gstatus.sh** - a shell script used to determine what the git status is for the repositories
* **stagelibs.py** - a Python script used to stage, or copy, the libraries to where there are component dependencies (used by the exportJar gradle task(