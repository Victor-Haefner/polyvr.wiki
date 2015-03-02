PolyVR runs on Ubuntu 14.04 and soon Windows 7.

The PolyVR project consists of three repositories:

* `git clone https://github.com/Victor-Haefner/polyvr.git`
* `git clone https://github.com/Victor-Haefner/polyvr-depends.git`
* `git clone https://github.com/Victor-Haefner/polyvr-packaging.git`

The first repository contains the source of PolyVR, without dependencies.

The second repository contains the binary packages for PolyVR and its dependencies.

The last repository contains sources and scripts to build the dependencies.

What should you do?
* You want to install PolyVR: clone the first repository, run ./setup, and start PolyVR in console (`polyvr`)
This binary version may be old.
* You want to compile PolyVR from source: do as above, then start codeblocks, open the PolyVR codeblocks project and compile it.
* You want to compile the dependencies: clone the packaging repository and run the dedicated scripts 
