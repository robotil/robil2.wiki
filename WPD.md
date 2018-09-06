# Simple Driving
## How To:
1. Run the simulation on an empty world:  
`roslaunch live_bobcat bobcat_tracked_static_arm_empty_world.launch`
1. Launch ROBIL:  
`roslaunch robil2conf frameworkInit.launch`
1. Launch RVIZ for WPD:  
`roslaunch robil2rviz WPD_test.launch`  

Then:
1. From RVIZ toolbar, select the 2D Nav Goal and pin it somewhere in the ground.

## Expected Results  
    1. The bobcat reach the goal
