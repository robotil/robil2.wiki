This test will check the sanity of the location reported by LOC.
# Test Description
## How To:
1. Run the simulation on a stairs world:  
`roslaunch live_bobcat bobcat_tracked_static_arm_stair_world.launch`
1. Launch ROBIL after having commented the LLC:  
`roslaunch robil2conf frameworkInit.launch`
1. Launch RVIZ for localization:
`roslaunch robil2rviz PER_test.launch`
1. Launch RQT:  
`roslaunch robil2rqt LLC_test.launch`
Then:
1. Publish with a 100 Hz frequency the following speeds:
    1. /LLC/EFFORTS/Steering/data = 0.7 (70% effort)
    1. /LLC/EFFORTS/Throttle/data = 0.3 (30% effort)
1. Repeat with a 100 Hz frequency the following speeds:
    1. /LLC/EFFORTS/Steering/data = 0.5 (50% effort)
    1. /LLC/EFFORTS/Throttle/data = 0.5*sin(i/100*2*3.14*1)

## Expected Results  
RVIZ displays:  
    1. The displayed point cloud is continuous and stable without serious jumps  
    1. No noise from the stairs  
    1. The barrels are clearly identified in the point cloud  
    1. Obstacles are well identified and displayed in the TYPEMAP as blue circles. No phantom obstacles.  
    1. Obstacles are well identified and displayed in the costmap (/move_base/local_costmap)  
    1. When the robot passes near the barrel from different directions, it doesn't multiply itself and it stays at the same place  