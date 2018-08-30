Those are the tests that are performed on ROBIL when getting a new version.
# Install ROBIL2
See [RobilOCU](http://www.robil.org/trac_robil/wiki/RobilOCU)
# Compilation
After pulling version from git, go to the repository's directory and:
1. Clean repository:
`catkin_make clean`
1. Delete build and devel directories:
`rm -rf build devel`
1. Compile:
`catkin_make install`
# Run
אחרי שהתקנו את השו"ב (או שכבר היה קיים במחשב) נריץ אותו ע"י הפקודות הבאות:

הרצת העולם: roslaunch live_bobcat bobcat_tracked_empty_world.launch

הרצת המעטפת: roslaunch robil2conf frameworkInit.launch

הרצת השו"ב: roslaunch ocu ocuServer.launch

עכשיו ניתן לפתוח את השוב בזה שנפעיל את הקובץ: RobilOCU.html


