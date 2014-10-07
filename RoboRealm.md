Instructions for RoboRealm programming are in the 2014 programming guide (WPILib_programming.pdf) pages 99-105.  Here are some important highlights:

RoboRealm is a program that does client-side (PC) vision processing. RoboRealm can connect to a camera on a robot and do real-time tracking of field targets and sending the results back to the robot. In the past this required writing custom networking code for the PC to robot communications. RoboRealm now has a built-in NetworkTables client and this allows the RoboRealm program to send values directly back to the robot via some shared variables.

[RoboRealm Robot Setup](http://www.roborealm.com/help/Network_Tables.php)
[More Targeting Tutorials](http://www.roborealm.com/FRC2013/slide060.php)

The RoboRealm program can be used to do all of the target analysis on the driver station and then uses a communications protocol called "NetworkTables" to send the data that you want to send back to the driver station.

Steps to get vision working:
Install RoboRealm
Create a set of filters that execute in this order  
* Grey Scale  
* Exponential  
* Blob Filter - Brightest with count threshold 1000  
* Shape_Match - Display cofidence, box; Rotational Invariance checked; Min conf. 30, Max conf. 100; filter size 0-1000; filter orientation 0-360; Select to 3.  
* Click Train and create a folder with the EXACT image you're trying to find.  
* Set variables - HOT_CONFIDENCE for example  
* Display Variables  
* Use roborealm's network tables function to push the value to network tables.  

Check out the screen - it should make you happy.
Save the filter.  

Follow the steps in the programming guide for network tables setup.  There are 2 pieces to this - roborealm writes the value to network tables and the robot reads the value from network tables.  Now the robot code can take action based on the value pushed through network tables.

According to the docs you should be able to see the value being passed in the default LabView dashboard.  You can also see the value in the Java dashboard.

