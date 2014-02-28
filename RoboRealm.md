Instructions for RoboRealm programming are in the 2014 programming guide (WPILib_programming.pdf) pages 99-105.  Here are some important highlights:

RoboRealm is a program that does client-side (PC) vision processing. RoboRealm can connect to a camera on a robot and do real-time tracking of field targets and sending the results back to the robot. In the past this required writing custom networking code for the PC to robot communications. RoboRealm now has a built-in NetworkTables client and this allows the RoboRealm program to send values directly back to the robot via some shared variables.

[RoboRealm Robot Setup](http://www.roborealm.com/help/Network_Tables.php)

The RoboRealm program can be used to do all of the target analysis on the driver station and then uses a communications protocol called "NetworkTables" to send the data that you want to send back to the driver station.