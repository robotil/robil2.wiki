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
1. Open RQT for WPD: `roslaunch robil2rqt WPD_test.launch` and check that the platform reacts correctly to the input command:   
    1. /RQT_WPD_command/linear/data --> /RQT_platform_velocity_monitor/linear/data
    1. /RQT_WPD_command/angular/data --> /RQT_platform_velocity_monitor/angular/data

# One obstacle avoidance
## How To:
1. Run the simulation on an empty world:  
`roslaunch live_bobcat bobcat_tracked_static_arm_empty_world.launch`
1. Launch ROBIL:  
`roslaunch robil2conf frameworkInit.launch`
1. Launch RVIZ for WPD:  
`roslaunch robil2rviz WPD_test.launch`  

Then:
1. On gazebo, insert a barrel
1. From RVIZ toolbar, select the 2D Nav Goal and pin it somewhere after the barrel.

## Expected Results  
1. The bobcat avoids the obstacle and reach the goal
1. Open RQT for WPD: `roslaunch robil2rqt WPD_test.launch` and check that the platform reacts correctly to the input command:   
    1. /RQT_WPD_command/linear/data --> /RQT_platform_velocity_monitor/linear/data
    1. /RQT_WPD_command/angular/data --> /RQT_platform_velocity_monitor/angular/data
1. Obstacles should be avoided from 1 to 3 meters.

# Several obstacles avoidance
## How To:
1. Run the simulation on an empty world:  
`roslaunch live_bobcat bobcat_tracked_static_arm_empty_world.launch`
1. Launch ROBIL:  
`roslaunch robil2conf frameworkInit.launch`
1. Launch RVIZ for WPD:  
`roslaunch robil2rviz WPD_test.launch`  

Then:
1. On gazebo, insert several barrels and cubes
1. From RVIZ toolbar, select the 2D Nav Goal and pin it somewhere after the obstacles.

## Expected Results  
1. The bobcat avoids the obstacles and reach the goal
1. Obstacles should be avoided from 1 to 3 meters.