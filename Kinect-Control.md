The kinect controller is accessible as a pair of plain joysticks.

    KinectStick leftArm = new KinectStick(1);
    KinectStick rightArm = new KinectStick(2);

Your arm position is read vertically, with a 70-90 degree angle up corresponding to -1.0 and down corresponding to 1.0, off the Y axis.

    leftArm.getY();
    rightArm.getY();

Your remaining body parts are used for buttons. Button number...

1. Head to the right
2. Head to the left
3. Right leg out to the right
4. Left Leg out to the left
5. Right Leg Forward
6. Right Leg Back
7. Left Leg Forward
8. Left Leg Back

Buttons may be accessed from either "joystick".

    leftArm.getRawButton(5);

Button number 9 indicates whether you are in-range and your arms are in-plane; i.e. readable by the Kinect.

If either of your arms goes out of a vertical plane (forward or backward) or out of range of the Kinect (across your body), **every single button on the Kinect will return false and every axis 0**.  So if the robot goes out of control, **cross your arms across your chest**.

Source: [http://firstforge.wpi.edu/sf/go/doc1300?nav=1](http://firstforge.wpi.edu/sf/go/doc1300?nav=1)

driver station install device drivers for kinect
http://www.driverscape.com/download/xbox-nui-motor

Kinect server http://firstforge.wpi.edu/sf/frs/do/viewRelease/projects.wpilib/frs.2012_frc_kinect_server.frc_kinect_server_010712

sdk beta2 for kinect server
http://www.microsoft.com/en-us/download/confirmation.aspx?id=27876 