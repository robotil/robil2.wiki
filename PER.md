This test will check the sanity of the location reported by LOC.
# Test Description
## How To:
1. Run the simulation on a stairs world:  
`roslaunch live_bobcat bobcat_static_arm_stair_world.launch`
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

## Expected Results
Stability in the axes displayed in RVIZ