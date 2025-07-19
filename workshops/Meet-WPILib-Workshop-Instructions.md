# Meet WPILib Workshop - Instructor Guide

**Duration:** 2 hours  
**Prerequisites:** Completion of Git/GitHub workshop, basic Java knowledge  
**Materials:** Laptops with WPILib VSCode, Universal repository access

---

## Pre-Workshop Setup (10 minutes before start)

### Instructor Preparation:
- [ ] Universal repository cloned and working on instructor machine
- [ ] WPILib simulator tested and working
  - [ ] Open Universal project in VSCode
  - [ ] Press Ctrl+Shift+P → "WPILib: Simulate Robot Code"
  - [ ] Select robot type (e.g., "DarrylMini")
  - [ ] Verify simulation GUI opens with Robot State, Joysticks, and other windows
  - [ ] Test that robot can be enabled/disabled in Driver Station simulation
  - [ ] Confirm joystick/keyboard input is detected in System Joysticks
  - [ ] Deploy and test basic robot functionality (drive, LEDs if available)
- [ ] Example "disco robot" code prepared for demonstration
- [ ] Projector ready for code demonstrations
- [ ] Student progress tracking sheet

### Student Check:
- [ ] WPILib VSCode installed and tested
- [ ] Universal repository cloned from previous workshop
- [ ] Java extension pack installed in VSCode
- [ ] Robot simulator can launch (test with any existing project)
  - [ ] Have students open Universal in VSCode
  - [ ] Test: Press Ctrl+Shift+P → "WPILib: Simulate Robot Code"
  - [ ] Verify simulation windows open without errors
  - [ ] If simulation fails, note student for individual help during workshop

---

## 1. WPILib Introduction (20 minutes)

### Opening Hook (3 minutes)
**Show video or demo:**
> "Let me show you what you'll be able to do by the end of this workshop"

**Demonstrate:**
- Open Universal project
- Run simulation
- Control simulated robot with gamepad/keyboard
- Show LED colors changing in real-time

**Ask students:**
- "What do you think is happening between the controller and the robot?"
- "How does the computer know what to do with joystick movements?"

### What is WPILib? (7 minutes)
**Use analogy:**
> "WPILib is like the operating system for FRC robots. Just like your phone has iOS or Android to manage apps, hardware, and user input, WPILib manages motors, sensors, and driver controls for robots."

**Key concepts to emphasize:**
- **Framework, not just a library:** "It provides structure for your entire program"
- **Cross-platform:** "Same code works on Windows, Mac, and Linux"
- **Industry standard:** "Every competitive FRC team uses this"

**Show real examples:**
```
Instructor: "Open src/main/java/frc/robot/Robot.java in Universal"
Students: Navigate to the file
Instructor: "This extends TimedRobot - that's WPILib providing the robot foundation"
```

### Development Environment Tour (10 minutes)

**WPILib VSCode Features:**
1. **Command Palette WPILib Commands**
   ```
   Instructor: "Press Ctrl+Shift+P and type 'WPILib'"
   Students: Open command palette
   Instructor: "See all these robot-specific commands? These are added by WPILib"
   Show: WPILib: Create new project, Deploy robot code, Start simulation
   ```

2. **Project Structure**
   ```
   Instructor: "Let's understand what we inherited from Universal"
   Navigate through:
   - src/main/java/frc/robot/ - "Your robot code lives here"
   - src/main/deploy/ - "Configuration files that go on the robot"
   - build.gradle - "Project dependencies and build settings"
   - vendordeps/ - "Third-party hardware vendor libraries"
   ```

3. **Robot Program Lifecycle**
   ```
   Instructor: "Open Robot.java and let's trace through what happens"
   Point out each method:
   - robotInit() - "Runs once when robot starts up"
   - robotPeriodic() - "Runs every 20ms - that's 50 times per second!"
   - teleopPeriodic() - "Runs during driver-controlled period"
   - autonomousPeriodic() - "Runs during autonomous period"
   ```

---

## 2. Basic Robot Structure Using Universal (40 minutes)

### Robot.java Fundamentals (15 minutes)

**Code walkthrough with students following:**

1. **Examine Robot.java structure**
   ```
   Instructor: "Let's look at Universal's Robot.java line by line"
   Students: Have Robot.java open
   
   Line 1-10: Package and imports
   Instructor: "These import WPILib classes we'll use"
   
   Line ~15: "public class Robot extends TimedRobot"
   Instructor: "We inherit robot behavior from WPILib's TimedRobot"
   
   Line ~20: "Config config = new Config();"
   Instructor: "Universal's smart configuration system"
   ```

2. **Understand the robot lifecycle**
   ```
   Instructor: "Let's trace what happens when a robot starts up"
   
   robotInit() method:
   Instructor: "This runs ONCE when the robot boots up"
   Instructor: "Look - it loads the platform configuration"
   
   robotPeriodic() method:
   Instructor: "This runs 50 times per second, always"
   Instructor: "Notice how it runs the selected platform's periodic method"
   
   teleopPeriodic() method:
   Instructor: "This ALSO runs 50 times per second, but only during driver control"
   ```

3. **Platform Selection System**
   ```
   Instructor: "Open Config.java - this is Universal's secret sauce"
   Students: Navigate to Config.java
   
   Instructor: "See the RobotType enum? This lets one codebase work on many robots"
   Instructor: "The config file on the robot determines which platform loads"
   
   Show: Different robot configurations in platforms/ directory
   ```

### Subsystem Pattern Deep Dive (25 minutes)

**Use LedSubsystem as primary example:**

1. **Open and analyze LedSubsystem.java**
   ```
   Instructor: "Open src/main/java/frc/robot/subsystems/LedSubsystem.java"
   Students: Navigate to the file
   
   Instructor: "This is our simplest subsystem - perfect for learning"
   
   Key points to highlight:
   - "extends SubsystemBase" - "All subsystems inherit from this"
   - Constructor - "Sets up hardware connections"
   - Methods like setAllColors() - "High-level operations other code can call"
   - periodic() method - "Runs automatically every robot cycle"
   ```

2. **Trace hardware connection**
   ```
   Instructor: "Look at line [X] - new AddressableLED(config.ledPort)"
   Instructor: "This connects to physical LED strip on the robot"
   Instructor: "The config.ledPort comes from our platform configuration"
   
   Show in Config.java:
   Instructor: "Each robot platform defines its own LED port number"
   ```

3. **Understanding subsystem methods**
   ```
   setAllColors() method:
   Instructor: "This method lets other parts of the code control LEDs"
   Instructor: "See how it sets the buffer and then calls ledStrip.setData()?"
   Instructor: "That's the pattern: modify internal state, then send to hardware"
   
   setRangeOfColor() method:
   Instructor: "This is more advanced - controlling individual LEDs"
   ```

**Compare with a motor subsystem:**

4. **Look at DrivetrainSRX.java**
   ```
   Instructor: "Open platforms/DarrylMini.java to see how subsystems connect"
   Students: Navigate to the file
   
   Instructor: "See how it creates a DrivetrainSRX? Let's look at that"
   Open: src/main/java/frc/robot/subsystems/DrivetrainSRX.java
   
   Key comparisons:
   - "Same SubsystemBase pattern"
   - "Different hardware: TalonSRX motor controllers instead of LEDs"
   - "Same method pattern: high-level operations like tankDrive()"
   ```

---

## 3. Command Pattern Introduction (25 minutes)

### Understanding Commands (10 minutes)

**Start with analogy:**
> "Commands are like giving instructions to a robot helper. Instead of saying 'move your left arm up 30 degrees, then forward 6 inches,' you say 'pick up that cup.' Commands package complex actions into simple instructions."

**Examine existing commands:**

1. **Look at simple commands first**
   ```
   Instructor: "Open src/main/java/frc/robot/commands/ZeroPose.java"
   Students: Navigate to the file
   
   Instructor: "This is a simple, instant command"
   Instructor: "It extends InstantCommand - runs once and finishes"
   Instructor: "The lambda (arrow function) is the actual action"
   ```

2. **Look at continuous commands**
   ```
   Instructor: "Open commands/TestCmd.java"
   Students: Navigate to the file
   
   Instructor: "This extends CommandBase - can run continuously"
   Key methods:
   - initialize() - "Runs once when command starts"
   - execute() - "Runs every 20ms while command is active"
   - end() - "Runs once when command finishes"
   - isFinished() - "Tells the scheduler when to stop this command"
   ```

### Connecting Commands to Controls (15 minutes)

**Examine controller binding:**

1. **Open platform file to see controller setup**
   ```
   Instructor: "Open platforms/DarrylMini.java"
   Students: Navigate to file
   
   Find controller binding section:
   Instructor: "Look for where it sets up button bindings"
   Instructor: "See driveController.a().onTrue(...) ?"
   Instructor: "This connects the A button to a command"
   ```

2. **Understand the binding pattern**
   ```
   Example patterns to show:
   - .onTrue() - "Command runs once when button pressed"
   - .whileTrue() - "Command runs continuously while button held"
   - .onFalse() - "Command runs once when button released"
   
   Instructor: "This is how joystick input becomes robot action"
   ```

3. **Create a simple command binding**
   ```
   Instructor: "Let's add a new LED command binding"
   Instructor: "We'll make the B button turn LEDs red"
   
   Add to DarrylMini.java in configureBindings():
   driveController.b().onTrue(
       Commands.runOnce(() -> ledSubsystem.setAllColors(255, 0, 0))
   );
   
   Instructor: "This creates an instant command that turns LEDs red"
   ```

---

## 4. Hands-on Programming: Disco Robot Project (45 minutes)

### Project Setup (10 minutes)

**Goal explanation:**
> "We're going to create a 'disco robot' that changes LED colors based on controller input and can run an automatic light show. This teaches you subsystems, commands, and autonomous programming."

**Setup steps:**

1. **Create a working branch**
   ```
   Instructor: "Let's create a branch for our disco robot"
   Students: Use VSCode Git interface
   Branch name: "feature/[yourname]-disco-robot"
   ```

2. **Choose a platform to modify**
   ```
   Instructor: "We'll modify the DarrylMini platform"
   Instructor: "Open platforms/DarrylMini.java"
   Students: Navigate to the file
   Instructor: "This platform already has LEDs set up - perfect for our project"
   ```

### Phase 1: Manual LED Control (15 minutes)

**Add individual color controls:**

1. **Plan the controls**
   ```
   Instructor: "Let's map controller buttons to colors"
   - A button: Red LEDs
   - B button: Blue LEDs  
   - X button: Green LEDs
   - Y button: Yellow LEDs
   - Left bumper: Rainbow pattern
   - Right bumper: Turn off LEDs
   ```

2. **Implement button bindings**
   ```
   Instructor: "In DarrylMini.java, find the configureBindings() method"
   Students: Locate the method
   
   Instructor: "Add these bindings one by one"
   
   // Red LEDs
   driveController.a().onTrue(
       Commands.runOnce(() -> ledSubsystem.setAllColors(255, 0, 0))
   );
   
   // Blue LEDs  
   driveController.b().onTrue(
       Commands.runOnce(() -> ledSubsystem.setAllColors(0, 0, 255))
   );
   
   // Green LEDs
   driveController.x().onTrue(
       Commands.runOnce(() -> ledSubsystem.setAllColors(0, 255, 0))
   );
   
   // Yellow LEDs
   driveController.y().onTrue(
       Commands.runOnce(() -> ledSubsystem.setAllColors(255, 255, 0))
   );
   
   // Turn off
   driveController.leftBumper().onTrue(
       Commands.runOnce(() -> ledSubsystem.setAllColors(0, 0, 0))
   );
   ```

3. **Test the basic controls**
   ```
   Instructor: "Let's test this in simulation"
   Students: Follow along
   
   Steps:
   - Save all files
   - Press Ctrl+Shift+P
   - Type "WPILib: Simulate Robot Code"
   - Select "DarrylMini" when prompted for robot type
   - Use keyboard or connect controller to test buttons
   ```

### Phase 2: Create a Light Show Command (20 minutes)

**Build an autonomous light sequence:**

1. **Create the command file**
   ```
   Instructor: "Right-click on the commands folder"
   Instructor: "Create new file: DiscoLightShow.java"
   Students: Create the file
   ```

2. **Build the command structure**
   ```
   Instructor: "Let's build this step by step"
   Students: Type along with instructor
   
   File content:
   ```java
   package frc.robot.commands;
   
   import edu.wpi.first.wpilibj2.command.SequentialCommandGroup;
   import edu.wpi.first.wpilibj2.command.Commands;
   import frc.robot.subsystems.LedSubsystem;
   
   public class DiscoLightShow extends SequentialCommandGroup {
       public DiscoLightShow(LedSubsystem ledSubsystem) {
           addCommands(
               // Red for 0.5 seconds
               Commands.runOnce(() -> ledSubsystem.setAllColors(255, 0, 0))
                   .andThen(Commands.waitSeconds(0.5)),
               
               // Blue for 0.5 seconds  
               Commands.runOnce(() -> ledSubsystem.setAllColors(0, 0, 255))
                   .andThen(Commands.waitSeconds(0.5)),
               
               // Green for 0.5 seconds
               Commands.runOnce(() -> ledSubsystem.setAllColors(0, 255, 0))
                   .andThen(Commands.waitSeconds(0.5)),
               
               // Yellow for 0.5 seconds
               Commands.runOnce(() -> ledSubsystem.setAllColors(255, 255, 0))
                   .andThen(Commands.waitSeconds(0.5)),
               
               // Purple for 0.5 seconds
               Commands.runOnce(() -> ledSubsystem.setAllColors(255, 0, 255))
                   .andThen(Commands.waitSeconds(0.5)),
               
               // Turn off
               Commands.runOnce(() -> ledSubsystem.setAllColors(0, 0, 0))
           );
       }
   }
   ```

3. **Connect the light show to a button**
   ```
   Instructor: "Back in DarrylMini.java, let's add the light show"
   Students: Return to DarrylMini.java
   
   Add import:
   import frc.robot.commands.DiscoLightShow;
   
   Add binding in configureBindings():
   driveController.rightBumper().onTrue(new DiscoLightShow(ledSubsystem));
   ```

4. **Test the complete disco robot**
   ```
   Instructor: "Let's test our complete disco robot"
   Students: Follow along
   
   - Save all files
   - Restart simulation
   - Test individual color buttons
   - Test the light show sequence
   - Celebrate success!
   ```

---

## 5. Simulation and Testing (30 minutes)

### Understanding Simulation (10 minutes)

**Explain simulation concepts:**
> "Robot simulation lets us test code without a physical robot. It's like a flight simulator for robots - safe to crash, fast to iterate, and available 24/7."

**Show simulation interface:**

1. **Launch and explore simulation**
   ```
   Instructor: "When we run simulation, several windows open"
   Point out:
   - Robot code console - "Shows print statements and errors"
   - Simulation GUI - "Virtual robot and field"
   - Driver Station - "Same interface used in competition"
   ```

2. **Connect input devices**
   ```
   Instructor: "Let's connect a controller or set up keyboard controls"
   In simulation GUI:
   - Go to System Joysticks
   - Enable keyboard or detect controller
   - Test that inputs register
   ```

### Testing Strategies (20 minutes)

**Systematic testing approach:**

1. **Test individual features**
   ```
   Instructor: "Let's test each button systematically"
   Create testing checklist:
   - [ ] A button turns LEDs red
   - [ ] B button turns LEDs blue
   - [ ] X button turns LEDs green
   - [ ] Y button turns LEDs yellow
   - [ ] Left bumper turns LEDs off
   - [ ] Right bumper runs light show
   
   Students: Test each item and check off
   ```

2. **Debug common issues**
   ```
   Common problems and solutions:
   
   "Nothing happens when I press buttons":
   - Check controller is connected in simulation GUI
   - Verify button bindings syntax
   - Look for compile errors in console
   
   "LEDs don't change colors":
   - Check if LEDs are enabled in simulation
   - Verify LED port configuration
   - Check for runtime errors in console
   
   "Light show doesn't run":
   - Verify command is properly imported
   - Check for missing semicolons or brackets
   - Ensure commands are added in correct order
   ```

3. **Using debugging tools**
   ```
   Instructor: "Let's add some debugging output"
   
   Add to DiscoLightShow command:
   System.out.println("Starting disco light show!");
   
   Add to button bindings:
   System.out.println("Red button pressed!");
   
   Instructor: "Now we can see in the console when things happen"
   ```

---

## 6. Platform Switching Demo (15 minutes)

### Understanding Multi-Robot Support (8 minutes)

**Demonstrate Universal's power:**

1. **Show different robot configurations**
   ```
   Instructor: "Let's see Universal's magic - one codebase, many robots"
   
   Navigate through platforms folder:
   - DarrylMini.java - "Simple test robot with basic drive and LEDs"
   - BlondeMini.java - "Different motor controllers and sensor setup"  
   - Sibling2025.java - "Complex competition robot configuration"
   ```

2. **Compare platform differences**
   ```
   Instructor: "Open BlondeMini.java and compare to DarrylMini.java"
   Students: Open both files
   
   Point out differences:
   - Motor controller types (SparkMax vs TalonSRX)
   - Port numbers and configurations
   - Available subsystems (some robots have more/fewer)
   - Control mappings may be different
   ```

### Switch Platforms in Simulation (7 minutes)

**Live platform switching:**

1. **Change robot configuration**
   ```
   Instructor: "In Config.java, change the robot type"
   Students: Open Config.java
   
   Change: currentRobot = RobotType.BlondeMini;
   Instructor: "Now we're simulating a different robot with different hardware"
   ```

2. **Test different robot behavior**
   ```
   Instructor: "Restart simulation and test"
   Students: Restart simulation
   
   Instructor: "Notice how the same buttons might do different things"
   Instructor: "This robot might have different drive characteristics"
   Instructor: "Same codebase, different robot behavior"
   ```

**Explain real-world benefits:**
> "This is incredibly powerful for teams. You can test code on practice robots, then deploy the same codebase to your competition robot. You can even switch between different years' robots for testing."

---

## 7. Wrap-up and Assessment (10 minutes)

### Skills Demonstration (5 minutes)

**Quick practical assessment:**

**Ask students to demonstrate:**
1. **Create a new color command**
   ```
   Task: "Add a purple LED command bound to the start button"
   Success criteria:
   - Creates proper Commands.runOnce() binding
   - Uses correct RGB values for purple (255, 0, 255)
   - Binds to driveController.start()
   ```

2. **Modify the light show**
   ```
   Task: "Add one more color to the disco light show sequence"
   Success criteria:
   - Adds new color command to sequence
   - Includes proper wait time
   - Syntax is correct
   ```

3. **Explain a subsystem**
   ```
   Ask: "Explain what LedSubsystem.setAllColors() does"
   Good answer includes:
   - Takes RGB color values as parameters
   - Updates internal LED buffer
   - Sends data to physical LED hardware
   ```

### Key Concepts Review (5 minutes)

**Rapid-fire Q&A:**
- "What does TimedRobot give us?" *(Robot lifecycle and 20ms timing)*
- "What's the difference between robotPeriodic() and teleopPeriodic()?" *(Always vs only during teleop)*
- "How do subsystems and commands work together?" *(Commands tell subsystems what to do)*
- "What makes Universal special?" *(One codebase works on multiple robots)*
- "Why use simulation?" *(Safe testing without physical robot)*

### Next Workshop Preview

**Set expectations:**
> "In the next workshop, we'll explore both Universal and Robot2025 codebases. You'll see how simple concepts like LEDs and commands scale up to complex competition robots with swerve drive, computer vision, and autonomous navigation. You'll learn to read and navigate large, professional codebases."

**Homework assignment:**
- "Practice creating different LED patterns"
- "Try modifying other platforms to add LED controls"
- "Explore the Robot2025 repository - don't worry about understanding everything, just get familiar with the structure"

---

## Troubleshooting Guide for Instructors

### Common Issues and Solutions:

**"Simulation won't start":**
- Check Java installation and version
- Verify WPILib is properly installed
- Try creating a new blank robot project to test
- Restart VSCode and try again

**"Controller not detected":**
- Check USB connection
- Enable joystick in simulation GUI System Joysticks
- Try keyboard controls as fallback
- Some controllers need additional drivers

**"LEDs don't show up in simulation":**
- LEDs may not be visually simulated
- Check console output for LED commands
- Use print statements to verify commands are running
- Focus on code logic rather than visual feedback

**"Compile errors":**
- Check for missing semicolons
- Verify import statements are correct
- Look for mismatched brackets/parentheses
- Use VSCode error highlighting to identify issues

**"Commands don't seem to work":**
- Verify button bindings are in configureBindings() method
- Check that subsystem is properly instantiated
- Ensure commands are imported correctly
- Add debug print statements to verify execution

### Backup Plans:

**If simulation fails completely:**
- Focus on code structure and explanation
- Use static code analysis and discussion
- Show pre-recorded simulation videos
- Emphasize understanding over hands-on execution

**If time runs short:**
- Prioritize basic subsystem understanding
- Skip advanced light show creation
- Focus on core concepts over complete implementation
- Assign remaining work as homework

**If students struggle with Java syntax:**
- Provide more guided copying rather than independent typing
- Focus on concepts over perfect syntax
- Pair struggling students with successful ones
- Emphasize that syntax comes with practice

### Extension Activities for Advanced Students:

**If students finish early:**
- Add motor control to the disco robot
- Create more complex LED patterns
- Explore other subsystems in the Universal codebase
- Try switching to different robot platforms
- Investigate autonomous command sequences