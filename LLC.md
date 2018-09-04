This test will check the basic behaviour of the LLC.
# Test Description
## How To:
1. After running simulation on an empty world:  
`roslaunch live_bobcat bobcat_tracked_static_arm_empty_world.launch`
1. Launch ROBIL:
`roslaunch robil2conf frameworkInit.launch`
1. Launch RQT LLC:
`roslaunch robil2rqt LLC_test.launch`
1. Repeat test in a challenging environment:  
`roslaunch live_bobcat bobcat_tracked_static_arm_empty_world.launch`
Then:
1. Publish with a 100 Hz frequency the following speeds:
    1. Linear speed: /WPD/Speed/twist/linear/x
    1. Angular: /WPD/Speed/twist/angular/z
1. Publish:  
    1. /WPD/Speed/twist/angular/z = 0.2, 0.5, 0.7, -0.2, -0.5, -0.7 rad/sec
    1. Linear= 0.5 m/s and angular: 0.5 rad/sec, -0.2 rad/sec
    1. Linear= -0.5 m/s and angular: -0.5 rad/sec, 0.2 rad/sec
1. Repeat test in a more challenging environment:  
`roslaunch live_bobcat bobcat_tracked_static_arm_TestWorld4.launch`
## Expected Results
The bobcat behaves according the data inserted in the above topics.
1. The relevant graphs are:
    1. RQT_platform_velocity_monitor/linear/data
    1. RQT_platform_velocity_monitor/angular/data
    1. /LLC/EFFORTS/Steering/data
    1. /LLC/EFFORTS/Throttle/data
1. The speed should stabilize around the value requested with a response time of up to 5 seconds
1. Positive angular speed turns right while negative angular speed turns left
1. More specific:
    1. Linear 0.5 m/s and angular 0.5 rad/s ==> car moves forward with strong turn right
    1. Linear 0.5 m/s and angular -0.2 rad/s ==> car moves forward with light turn left
    1. Linear -0.5 m/s and angular -0.5 rad/s ==> car moves backward with strong turn left
    1. Linear -0.5 m/s and angular 0.2 rad/s ==> car moves backward with light turn right