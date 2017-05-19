
# 1 Overview
***slrt-dVRK-commander*** is developed to provide force-controlled exploration/palpation functionality using dVRK. The program is developed under Matlab Simulink Real-time environment which adds programming flexibility since the current dVRK is mainly developed under [cisst and ROS](https://github.com/jhu-cisst/cisst/wiki).

This page documents the main program that generates a raster trajectory scan pattern, executes(sends) the trajectory interpolation in real time, and calculates compatible (decomposed) positions in force-controlled direction and motion controlled direction (hybrid force position admittance control). The wiki page  [Model Mediated Tele Operation](model-mediated-teleoperation) explains the usage of this program in our collaborated demonstration development with Johns Hopkins University and Carnegie Mellon University.

The program design diagram is shown as below:

![](./images/force_controlled_xPC_diagram.png "xPC program diagram")

# 2 Installation 
- The code is currently hosted on ARMA Lab ftp, under cleaning up stage.
- Run the Matlab script **MAKE_PSMCMD.m** to compile the Simulink design to loadable program to xPC.

# 3 Running instruction
## 3.0 Start PSM
- **roslaunch dvrk\_nri_robot vu\_udp\_xpc** on the Linux machine to start the PSM program that will accept UDP command from xPC.
- Make sure PSM is ready to accept command from xPC. This can be tested by running **Initialize\_PSM\_CMD.m**
## 3.1 Define exploration scanning areas
- Run **DefineExplorationMapCorners.m**, and by following the command line instructions, you can select multiple points that can be used to define a polygon. 
- For each of the exploration map corner references saved as **MapCornersRefNameX.mat**, run **GenRasterScanPath('MapCornersReferenceNameX')**, then save the raster scan following the command line as **rasterScanNameX**. 
- Then you should expect to have the 2D raster scan pattern as below: (a) is the 2D raster scan and (b) is the executed exploration by the robot to give you an idea of the reality environment.

![](./images/force_controlled_xPC_raster.png "Raster scan pattern generated")
## 3.2 Run exploration scanning script
**Main\_Surface\_Explore.m** is the main script to run once you have generated a raster scan pattern for a defined region of interest. Run in the command line as one of the followings:

- **Main\_Surface\_Explore('rasterScanNameX')**
- **Main\_Surface\_Explore('rasterScanNameX','log name',dataSavedName)**

If without specifying options, the default options would apply.

## 3.3 Expected result
The expected result is a point cloud collection of the environment. The point cloud shown below is an example using PSM. The entire silicone phantom was partitioned into four zones to explore for surface points.

![](./images/PSM_exploration_map_partitioned.png "PSM exploration map partitioned")
















