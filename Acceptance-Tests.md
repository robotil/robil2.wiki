Those are the tests that are performed on ROBIL when getting a new version.
# Install ROBIL2
See [RobilOCU](http://www.robil.org/trac_robil/wiki/RobilOCU)
# Compilation
## How To:
After pulling version from git, go to the repository's directory and:
1. Clean repository:
`catkin_make clean`
1. Delete build and devel directories:
`rm -rf build devel`
1. Compile:
`catkin_make install`
## Expected Results:
No compilation errors
# Run
## How To:  
1. Simulation:  
On empty world: `roslaunch live_bobcat bobcat_tracked_empty_world.launch`  
It is proper to try other worlds:  
For example on TestWorld4 
`roslaunch live_bobcat bobcat_tracked_TestWorld4.launch`
1. Robot:  
`roslaunch robil2conf frameworkInit.launch`
1. OCU:  
Open the file: $ROBIL2/src/Framework/ocu/src/RobilOCU.html on a browser.  
## Expected Results:  
* Simulation is open and we can see the bobcat on the terrain.
* Robot is running without errors in the terminal.
* OCU displays map with the bobcat and "ROS Bridge:" field shows connected.
# Sanity Navigation Task:  
