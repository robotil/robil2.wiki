Those are the tests that are performed on ROBIL when getting a new version.

# Compilation
After pulling version from git, go to the repository's directory and:
1. Clean repository:
`catkin_make clean`
1. Delete build and devel directories:
`rm -rf build devel`
1. Compile:
`catkin_make install`
## OCU
בשביל להריץ את השו"ב נעבור על השלבים הבאים:

אם עמדת הבדיקות היא עמדה חדשה אז צריך ללחוץ על הקישור הבא: 

http://www.robil.org/trac_robil/wiki/RobilOCU.


אחרי שהתקנו את השו"ב (או שכבר היה קיים במחשב) נריץ אותו ע"י הפקודות הבאות:

הרצת העולם: roslaunch live_bobcat bobcat_tracked_empty_world.launch

הרצת המעטפת: roslaunch robil2conf frameworkInit.launch

הרצת השו"ב: roslaunch ocu ocuServer.launch

עכשיו ניתן לפתוח את השוב בזה שנפעיל את הקובץ: RobilOCU.html


