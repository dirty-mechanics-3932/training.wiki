FIRST is encouraging teams to switch to Command Based programming for the robot.  Command based programming offers the advantage of providing interrupts for running tasks in an easy to use framework.  Additionally, the RobotBuilder provided by first can automate many of the simple things like allocating motors, speed controllers, joysticks and so on.  

The robot builder can be used to update code in addition to generating the initial project.  The RobotBuilder has more advantages too:
- Provides outline view of code   
-- makes it easier to show non-programmers things about the robot  
-- makes it easier to find and change IO ports  
-- makes it easier to find sensors, motors and other elements used in the robot design
-- makes it easier to insure all high level robot functions are accounted for
-- makes it easier to insure all high level subsystems are accounted for  
- Provides a specific code structure and style  
- Provides the ability to generate a wiring map  
- Provides ability to quickly define subsystems  
- Provides ability to quickly define commands  
- Prevents accidental duplicate use of ports  

Check out the 15 minute video on [YouTube](http://youtu.be/1cJ30wJ1LZc). 

Some important notes about the RobotBuilder and the video:
- You MUST uncheck the checkbox for "use default package" (see [video at 5:03](https://www.youtube.com/watch?v=1cJ30wJ1LZc#t=303))
- Sometimes the imports for the java class don't work correctly.  If you generate code for a broken class the class may be overwritten (see [video at 10:41](https://www.youtube.com/watch?v=1cJ30wJ1LZc#t=641)).  Go to the broken class and organize imports (shift cmd o).
- You need to use relative paths when configuring the RobotBuilder or all users must have the same path to the eclipse workspace on their computers.  The video doesn't show using a relative path.  A relative path would look like "2015CommandRobot" and would point the generator to the folder "next to" yml file that RobotBuilder is saved as.  We will want to version both of these things.