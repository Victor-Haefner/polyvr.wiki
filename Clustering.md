PolyVR enables the deployment on distributed visualisation environments.
Such a system is cluster of workstations hosting all the grafic cards needed for all the displays of the virtual environment setup.
Typical systems are CAVEs or tiled powerwalls.

To setup your cluster environment you will need:
* OpenSG cluster server on each node, for each grafic card
    * Install OpenSG on each node
    * A suitable server can be found in the OpenSG examples or from PolyVR 
        * src/cluster/VRServer  # the application
        * src/cluster/start slave1    # start script, pass a name for multicast
* Configure PolyVR
    * Add a cluster window
        * add>window
    * Configure how many tiles the window has, Nx/Ny
        * for each entry (Nx*Ny), write the multicast name of the cluster server.
