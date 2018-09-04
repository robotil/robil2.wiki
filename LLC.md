# Basic
This test will check the basic behaviour of the LLC.
## How To:
1. After running simulation on an empty world:  
`roslaunch live_bobcat bobcat_tracked_static_arm_empty_world.launch`
1. Launch ROBIL:
`roslaunch robil2conf frameworkInit.launch`
1. Launch RQT LLC:
`roslaunch robil2rqt LLC_test.launch`
Then:
1. Publish with a 100 Hz frequency the following speeds:
    1. Linear speed: /WPD/Speed/twist/linear/x
    1. Angular: /WPD/Speed/twist/angular/z
## Expected Results
The bobcat behaves according the data inserted in the above topics.
1. The relevant graphs are:
    1. RQT_platform_velocity_monitor/linear/data
    1. RQT_platform_velocity_monitor/angular/data
    1. /LLC/EFFORTS/Steering/data
    1. /LLC/EFFORTS/Throttle/data