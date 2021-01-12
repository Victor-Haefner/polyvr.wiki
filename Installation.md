This page is about getting PolyVR and its dependencies up and running on your system.
As no binary is currently provided this means installing the dependencies and compiling PolyVR from source.

PolyVR runs on:
* Ubuntu 16.04
* Ubuntu 18.04 (tested, recommended)
* Windows 10

* DEPRECATED
* Windows 10 ( with ubuntu bash, thus **not** under Enterprise edition )
* Windows 10 native (only OpenSG render slave)

# Installing on Ubuntu

open a termial (Ctrl + Alt + t) and enter the following lines:

`git clone https://github.com/Victor-Haefner/polyvr.git`

`cd polyvr && sudo ./install`

now start codeblocks, open the PolyVR codeblocks project and compile it.

# Installing on windows 10
* install git for windows
* open git bach and clone polyvr_packaging.git from github
* run the script windows2/setup.sh ..this will take ages..
* if everything compiled then go to folder repositories/polyvr and run start-win2.bat

# Installing on windows 10 - DEPRECATED
 ( **not** Enterprise edition )
* install update windows update 1607 in Settings > Update & Security
* activate dev mode, open Settings > Update & Security > For Developers and activate the "Developer Mode".
* download and install xming, https://sourceforge.net/projects/xming/
* open Control Panel > Programs and click "Turn Windows Features On or Off", enable "Windows Subsystem for Linux (Beta)"
* reboot windows
* start bash and follow the steps above for Ubuntu
* to start any grafical user interface like codeblocks or polyvr you will have to start xming first, and then type in bash `export DISPLAY=:0.0`

**known issues**
* CEF does not work! (website rendering to textures)
* Sound does not work!

# Compiling natively on Windows 10 - DEPRECATED

**Ongoing work**, this is not complete and will not yield a working installation

- install VS community edition -> https://www.visualstudio.com/vs/community/
- install git bash for windows -> https://git-scm.com/download/win
- install cmake 
-    VS 2017 -> https://cmake.org/files/v3.9/cmake-3.9.2-win64-x64.msi
-    VS 2019 -> https://cmake.org/files/v3.15/cmake-3.15.0-win64-x64.msi
- install make -> http://gnuwin32.sourceforge.net/downlinks/make.php

## Compile OpenSG
- install boost libraries **under C:\boost** -> https://sourceforge.net/projects/boost/files/boost-binaries/1.65.1/boost_1_65_1-msvc-14.1-64.exe/download
- execute script -> https://github.com/Victor-Haefner/polyvr-packaging/blob/master/windows/setup_dependencies.sh

(ignore message : Unknown compiler version - please run the configure tests and report the results)

### Tested with:
- Windows 10, Visual Studio Community 2017 Version 15.3.3
- Visual C++ 2017 00369-60000-00001-AA605

## Compile VRServer
- run in gitbash the src/cluster/setup-win script



# Other Ressources

The following information is relevant for maintainers of the dependencies and packaging

The PolyVR project consists of three repositories:

* `https://github.com/Victor-Haefner/polyvr.git`
* `https://github.com/Victor-Haefner/polyvr-depends.git`
* `https://github.com/Victor-Haefner/polyvr-packaging.git`

The first repository contains the source of PolyVR, without dependencies.

The second repository contains the binary packages of PolyVR dependencies.

The last repository contains sources and scripts to build the dependencies.