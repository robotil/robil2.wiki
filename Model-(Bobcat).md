# Navigation Commands
This test will check the behaviour of the model isolated from the rest of the software.
## How To:
1. After running simulation on an empty world:  
`roslaunch live_bobcat bobcat_tracked_empty_world.launch`
1. Launch platform only (robot with LLI):   
`roslaunch robil2conf frameworkInit_Platform_LLI_Test.launch`
1. Launch RQT LLC:
`roslaunch robil2rqt LLC_test.launch`  
Then:
1. Publish with a 100 Hz frequency the following data:
    1. Linear navigation: /LLC/EFFORTS/Throttle/data
    1. Turning: /LLC/EFFORTS/Steering/data
## Expected Results
The bobcat behaves according the data inserted in the above topics.
1. The relevant graphs are:
    1. RQT_platform_velocity_monitor/linear/data
    1. RQT_platform_velocity_monitor/angular/data
    1. /LLC/EFFORTS/Steering/data
    1. /LLC/EFFORTS/Throttle/data
# Recordings
[Bag Files](https://www.dropbox.com/sh/w9ucsbrrd7fn3r7/AABMBTgDExg7ydt7wPraoz8ma?dl=0)

## How To:
1. After running simulation on an empty world:    
`roslaunch live_bobcat bobcat_tracked_empty_world.launch`
1. Launch platform only (robot with LLI):  
`roslaunch robil2conf frameworkInit_Platform_LLI_Test.launch`
1. Launch RQT LLC:  
`roslaunch robil2rqt PLAT_test.launch`

# Linear driving 
## How To: 
1. After running simulation on an empty world:  
`roslaunch live_bobcat bobcat_tracked_empty_world.launch`
1. Launch platform only (robot with LLI):  
`roslaunch robil2conf frameworkInit_Platform_LLI_Test.launch`
1. Launch RQT LLC:  
`roslaunch robil2rqt PLAT_test.launch`
1. Try to set the /LLC/EFFORTS/Throttle/data to:
    1. 40%
    1. 70%
    1. 100%
    1. -40%
    1. -70%
    1. -100%

## Expected Results:
1. When configuring /LLC/EFFORTS/Throttle/data then RQT_platform_velocity_monitor/linear/data should be:
    1. 40% ==> 0.35m/sec
    1. 70% ==> 1.10m/sec
    1. 100% ==> 2.10m/sec
    1. -40% ==> -0.35m/sec
    1. -70% ==> -1.10m/sec
    1. -100% ==> -2.10m/sec


# Steering 
## How To: 
1. After running simulation on an empty world:  
`roslaunch live_bobcat bobcat_tracked_empty_world.launch`
1. Launch Launch platform only:  
`roslaunch robil2conf frameworkInit_Platform_LLI_Test.launch`
1. Launch RQT LLC:  
`roslaunch robil2rqt PLAT_test.launch`
1. Try to set the /LLC/EFFORTS/Steering/data to:
    1. 40%
    1. 70%
    1. 100%
    1. -40%
    1. -70%
    1. -100%

## Expected Results:
1. When configuring /LLC/EFFORTS/Steering/data then RQT_platform_velocity_monitor/angular/data should be:
    1. 40% ==> 0. rad/sec
    1. 70% ==> 0.3 rad/sec
    1. 100% ==> 1.5 rad/sec
    1. -40% ==> -0. rad/sec
    1. -70% ==> -0.3 rad/sec
    1. -100% ==> -1.5 rad/sec

# Linear and Steering 
## How To: 
1. After running simulation on an empty world:
`roslaunch live_bobcat bobcat_tracked_empty_world.launch`
1. Launch platform only:
`roslaunch robil2conf frameworkInit_Platform_LLI_Test.launch`
1. Launch RQT LLC:
`roslaunch robil2rqt PLAT_test.launch`
1. Try to set the (/LLC/EFFORTS/Throttle/data,/LLC/EFFORTS/Steering/data) to:
    1. (40%, 40%)
    1. (70%, 70%)
    1. free

## Expected Results:
1. When configuring /LLC/EFFORTS/Throttle/data then RQT_platform_velocity_monitor/linear/data should be:
    1. (40%, 40%) ==> (0.25m/s, 0.14rad/s)
    1. (70%, 70%) ==> (1 m/s, 0.67rad/s)
    1. As expected from a free drive