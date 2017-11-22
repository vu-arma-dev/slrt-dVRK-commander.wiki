# 1 Overview
This page documents an xPC program that generates a raster trajectory scan pattern, executes(sends) the trajectory interpolation in real time, and calculates compatible (decomposed) positions in force-controlled direction and motion controlled direction (hybrid force position admittance control). The program design diagram is shown as below:

![](./images/force_controlled_xPC_diagram.png "xPC program diagram")

# 2 Installation 
- There are two parts needed for this repository to work. The first part is the Simulink Real-Time code (this repository.) The second part is the cisst repository part.
- For the Simulink Real-Time part, run the Matlab script **MAKE_PSMCMD.m** to compile the Simulink design to loadable program to xPC.
- The [cisst-saw-nri](https://git.lcsr.jhu.edu/nri-csa/cisst-saw-nri) repository needs to be installed and the code script to use is [PSM xPC at VU](https://git.lcsr.jhu.edu/nri-csa/nri-ros/blob/master/dvrk_nri_robot/launch/vu_udp_xpc.launch) (or [PSM xPC at CMU](https://git.lcsr.jhu.edu/nri-csa/nri-ros/blob/master/dvrk_nri_robot/launch/vu_udp_master.launch))

# 3 Running instruction
## 3.0 Force sensor frame registration
If a force sensing plate is used (as in the following example figure), the frame registration between the force sensor frame and the robot base frame is needed. This may be done by using the correspondence points in both frames. In other words, we can digitize some known land mark locations in force sensor frame using the robot. 

![](./images/force_sensors_gamma.png "Registering the force sensor to robot base frame - example of Gamma at Vanderbilt")

As shown in the figure, the locations of the screw heads, **A**, **B**, **C**, **D**, are given according to the force sensor specification. Using the digitized coordinates in robot base frame, we can easily get the transformation using frame calculation if these points construct a frame or using Arun's method.

In the current code, to calculate this transformation:

- Run **CollectForceSensorFrameData.m**, and following the command window to save the land mark points **A**, **B**, **C**, **D**.
- Run **CalculateFrameTF\_PSM.m**, and the result is saved in the default location afterwards at "slrt-dVRK-commander/Model/Config_Mat/"

## 3.1 Start PSM
- **roslaunch dvrk\_nri_robot vu\_udp\_xpc** on the Linux machine to start the PSM program that will accept UDP command from xPC.
- Make sure PSM is ready to accept command from xPC. This can be tested by running **Initialize\_PSM\_CMD.m**
## 3.2 Define exploration scanning areas
- Run **DefineExplorationMapCorners.m** in the folder Model\Config_Func\, and by following the command line instructions, you can select multiple points that can be used to define a polygon. 
- For each of the exploration map corner references saved as **MapCornersRefNameX.mat**, the script will automatically run **GenRasterScanPath('MapCornersReferenceNameX')**, then save the raster scan following the command line as **rasterScanNameX**. 
- Then you should expect to have the 2D raster scan pattern as below: (a) is the 2D raster scan and (b) is the executed exploration by the robot to give you an idea of the reality environment.

![](./images/force_controlled_xPC_raster.png "Raster scan pattern generated")
## 3.3 Run exploration scanning script
**Main\_Surface\_Explore.m** is the main script to run once you have generated a raster scan pattern for a defined region of interest. Run in the command line as one of the followings:

- **Main\_Surface\_Explore('rasterScanNameX')**
- **Main\_Surface\_Explore('rasterScanNameX','log name',dataSavedName)**

If without specifying options, the default options would apply.

## 3.3 Expected result
The expected result is a point cloud collection of the environment. The point cloud shown below is an example using PSM. The entire silicone phantom was partitioned into four zones to explore for surface points.

![](./images/PSM_exploration_map_partitioned.png "PSM exploration map partitioned")

## 3.4 Logged data format and its usage
The data is logged in Matlab using a class **dvrk_logger**. All of the data samples are logged using struct format, associated with time, force measurement, position and orientation (quaternion representation). To see the exploration result, one need to first load the saved data to Matlab workspace, and then run the following in command line:

* **logger.compute_contact;**
* **logger.plot\_explr\_map;**

To generate a video of the exploration, named "Hamlyn", run the following command line:

* **logger.gen\_explr\_video('video name','Hamlyn')**

## Record the Fiducial Locations (Optional)
The fiducial locations are needed if the exploration data is expected to be used in another setup, i.e. the deformation of the model w.r.t. to its model frame does not change but the model frame in robot frame changes.

There are four fiducials labeled in the figure of the setup, as **A**, **B**, **C**, **D**. 

<img src="./images/fiducial_phantom.png" alt="Fiducial locations on the kidney phantom" style="width: 200px;"/>

Run **DefineFiducialLocations('FiducialHamlyn2017VU')**




