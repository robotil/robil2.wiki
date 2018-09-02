Those are the tests that are performed on ROBIL when getting a new version.
# Sanity
## Install ROBIL2
See [RobilOCU](http://www.robil.org/trac_robil/wiki/RobilOCU)
## Compilation
### How To:
After pulling version from git, go to the repository's directory and:
1. Clean repository:
`catkin_make clean`
1. Delete build and devel directories:
`rm -rf build devel`
1. Compile:
`catkin_make install`
### Expected Results:
No compilation errors
## Run
### How To:  
1. Simulation:  
On empty world: `roslaunch live_bobcat bobcat_tracked_empty_world.launch`  
It is proper to try other worlds:  
For example on TestWorld4 
`roslaunch live_bobcat bobcat_tracked_TestWorld4.launch`
1. Robot:  
`roslaunch robil2conf frameworkInit.launch`
1. OCU:  
Open the file: $ROBIL2/src/Framework/ocu/src/RobilOCU.html on a browser.  
**_Note_** You have to refresh the OCU each time the robot reboots.
## Expected Results:  
* Simulation is open and we can see the bobcat on the terrain.
* Robot is running without errors in the terminal.
* OCU displays map, with the bobcat represented as an arrow. 
* The field "ROS Bridge:" shows connected.

## System Sanity (short)
### How To:  
In the OCU, construct an itinerary by setting points on the map.  
### Expected Results:  
1. The mission status displays: "Loaded" -> "Pending" -> "Spooling" 
1. The arrow that represents the bobcat moves according to the way-points.
1. The bobcat moves accordingly, in gazebo.  

## System Sanity (long)
In this stage we want to check the navigation's quality by providing a goal to the robot and observe the robot's behaviour:
* Ibeo raw data matches map data in RVIZ.
* Correct data published on topics: "/LLC/EFFORTS/Throttle", "/LLC/EFFORTS/Steering".
* Correct messages on the platform in RQT: "/gazebo/model_states" (displayed as "/RQT_platform_velocity_monitor/linear", "/RQT_platform_velocity_monitor/angular").  

Repeat this stage twice. First without obstacles and then with a few.
### How To: 
After simulation and robot are up and running, launch the following files:
* RVIZ  
`roslaunch robil2rviz WPD_test.launch`
* RQT  
`roslaunch robil2rqt LLC_test.launch`  
* In RVIZ, select "2D Nav Goal" and pin goals on the RVIZ map.  
### Expected Results:  
The robot moves according to the way-points.
## TF Tree
This test comes to check the validity of the TF tree.
### How To: 
After simulation and robot are up and running, launch the following files:
* RQT TF plugins   
`rosrun rqt_tf_tree rqt_tf_tree`  
### Expected Results:
We should see the following relationships:
1. world_gazebo --> WORLD  
   world_gazebo --> body  
1. WORLD  
       1. WORLD --> ODOM  
       2. ODOM --> ROBOT_CENTER  
       3. ODOM --> GPS  
       4. ODOM --> IBEO  
       5. ODOM --> INS  
       6. ODOM --> TRACKS_BOTTOM
1. body
    1. body --> base_arm  
    1. body --> cogwheel_left  
    1. body --> supporter  
    1. body --> hydraulics_bottom  
    1. body --> cogwheel_right  
1. base_arm  
    1. base_arm --> main_arm
1. main_arm
    1. main_arm --> loader
    1. main_arm --> hydraulics_top
1. loader
    1. loader --> brackets


  