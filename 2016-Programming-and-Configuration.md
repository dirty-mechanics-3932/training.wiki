PROGRAMMING ENVIRONMENT:   
Install [Java](http://www.oracle.com/technetwork/java/javase/downloads/index.html)    
Install [Eclipse](http://www.eclipse.org/) for Java  
[Add the C++ environment](http://wpilib.screenstepslive.com/s/4485/m/13809/l/145002-installing-eclipse-c-java) through the "install new software" option in eclipse (under help)
Restart eclipse if prompted
Install the development plugins   
Install the [C++ Toolchain](http://first.wpi.edu/FRC/roborio/toolchains/)   
Add the [WPILib plugin](http://wpilib.screenstepslive.com/s/4485/m/13809/l/145002-installing-eclipse-c-java) (http://first.wpi.edu/FRC/roborio/release/eclipse/) to eclipse    
- help
- install new software
- add the url  http://first.wpi.edu/FRC/roborio/release/eclipse/
- install the available software   
Create a [benchtest robot](http://wpilib.screenstepslive.com/s/4485/m/13809/l/145307-creating-your-benchtop-test-program) to make sure Eclipse is fully configured    

DRIVER'S STATION:   
Install the [2016 Driver Station (PC Only)](http://wpilib.screenstepslive.com/s/4485/m/24192/l/144976-frc-driver-station-powered-by-ni-labview)    
Once the kit of parts has been received we can enter the 2016 license key (don't post license keys on the wiki!)      
 

GIT:  
Install a [GitHub client](https://desktop.github.com/) for Windows or Mac 
Checkout the source code for the appropriate project (e.g. [2015 java](https://github.com/dirty-mechanics-3932/2015Robot))   
Import the project into the workspace (File/Import/Existing...)  
Check for and fix any errors.  A common problem with the java setup seems to be missing the mapping for the classpath variables for wpilib and network tables.  To fix the problem right mouse the project, pick java build properties, go to the libraries tab and edit the wpilib variable.  Add a new variable (if you don't have it already) and use the "file" button to point it to the wpilib jar in the user's directory...
<path to user home>/wpilib/java/current/lib/WPILib.jar
  



HOW TO:   
[Image the roboRIO](http://wpilib.screenstepslive.com/s/4485/m/13503/l/144984-imaging-your-roborio)   
[Program the CAN bus devices](http://wpilib.screenstepslive.com/s/4485/m/13503/l/216217-updating-and-configuring-pneumatics-control-module-and-power-distribution-panel)   
[Use the RobotBuilder](https://www.youtube.com/watch?v=k7PaYcjDEDc)



Notes:  
The steps say install JDK 8 but show selecting JDK 7.  You probably MUST use JDK 8 this year.

If you need to install the JDK you will need to add the JVM to eclipse which involves figuring out where the JDK home directory is.  On a mac run...  
/usr/libexec/java_home  
...sorry, don't have the command for windows users.

You may need to map the 2 WPI libs (WPI and screensteps) in the classpath. (no tutorial yet)   

This years robot builder might not be including the src folder in the project classpath (or we all made the same mistake going through the tutorial).  If that happens follow the instructions on this [youtube video to add the src folder to the classpath](https://www.youtube.com/edit?o=U&video_id=ixMtCEGoYtM).   

[Using a configuration file with smart dashboard to set preferences](http://wpilib.screenstepslive.com/s/3120/m/7932/l/81114-setting-robot-preferences-from-smartdashboard)
[This year's images for vision processing](https://usfirst.collab.net/sf/frs/do/viewRelease/projects.wpilib/frs.2016_field_images.vision_target_images_for_2016;jsessionid=lTDivfO6aMqkbliUAUatkFk8.tf) can be found on the TeamForge website.  Note that there are also many other valuable resources there including source code for the WPI libraries and tools.


Notes on making Commands:

When writing open loop (fire and forget) commands put the command to run in initialize method with a timeout.  Put isTimedOut into the isFinished method so the command will stop when it times out.  Put something in the end method to make sure what ever action was started is stopped.

The command will run until the timeout is reached or it is interrupted.

When writing closed loop (do until some condition is sensed) commands put to run in the execute method.  You can still specify a timeout if that's desirable, e.g. you might want to run "crab left" but give up after 5 seconds if it hasn't succeeded.


[RoboRealm](http://www.roborealm.com/d.php?e=adamgresh@gmail.com&k=7054821)  
[NetworkTables](http://wpilib.screenstepslive.com/s/3120/m/7912/l/80205-writing-a-simple-networktables-program-in-c-and-java-with-a-java-client-pc-side)  
[OpenCV on Chief Delphi](http://www.chiefdelphi.com/forums/showthread.php?t=106121)  
[2012 Vision White Paper](https://decibel.ni.com/content/docs/DOC-20173)  

New to Java?  [Tutorials from Oracle](http://docs.oracle.com/javase/tutorial/) are available!


