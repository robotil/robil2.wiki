# Navigation Commands
## How To:
1. After running simulation on an empty world:
`roslaunch live_bobcat bobcat_tracked_static_arm_empty_world.launch`
1. Launch ROS2Qinetic:
`roslaunch robil2conf frameworkInit_Platform_LLI_Test.launch`
1. Launch RQT LLC:
`roslaunch robil2rqt LLC_test.launch`
1. The relevant graphs are:
    1. RQT_platform_velocity_monitor/linear/data
    1. RQT_platform_velocity_monitor/angular/data
1. Publish with a 100 Hz frequency the following data:
    1. Linear navigation: LLC/efforts/throttle/data
    1. Turning: LLC/efforts/steering/data
## Expected Results
