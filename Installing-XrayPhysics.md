

## Dependencies
[cmake version 3.0 or newer](https://cmake.org/download/)

Linux: gcc compiler

Windows: [Visual Studio 2019](https://my.visualstudio.com/Downloads?q=visual%20studio%202019&wt.mc_id=o~msft~vscom~older-downloads)
(be sure to check the box that says "Desktop development with C++")

If using the Python binding, one only needs the standard Python packages, including numpy.

## Install using PIP
```
pip install .
```

## Install on Linux using CMake
```
> cd XrayPhysics
> ./etc/build.sh
```

## Install on Mac OS using CMake
Needs to be compiled with gcc

## Install on Windows using CMake
```
> cd XrayPhysics
> .\etc\win_build.bat
```
After running the command above, one may use Visual Studio to make changes and re-compile by using the solution file here: XrayPhysics\win_build\xrayphysics.sln
