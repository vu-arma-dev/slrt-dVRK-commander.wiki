
***slrt-dVRK-commander*** is developed to provide force-controlled exploration/palpation functionality using dVRK. The program is developed under Matlab Simulink Real-time environment which adds programming flexibility since the current dVRK is mainly developed under [cisst and ROS](https://github.com/jhu-cisst/cisst/wiki). 

The current repository works with a legacy cisst UDP communication version at [sawUDPPSM](https://github.com/wanglong06/sawUDPPSM/tree/dev). The legacy cisst UDP has been re-written and completed as socket utilities as [sawIntuitiveResearchKit sockets](https://github.com/jhu-dvrk/sawIntuitiveResearchKit/tree/master/components/code)

The wiki page [Force-controlled scan using Simulink Real-time](Force-controlled-scan-xPC) documents the main usage of this repository that generates a raster trajectory scan pattern, executes(sends) the trajectory interpolation in real time, and calculates compatible (decomposed) positions in force-controlled direction and motion controlled direction (hybrid force position admittance control).

The wiki page  [Model Mediated Tele Operation](Model-mediated-teleoperation) explains the usage of this program in our collaborated demonstration development with Johns Hopkins University and Carnegie Mellon University.
