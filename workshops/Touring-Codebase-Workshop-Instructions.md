# Touring the Dirty Mechanics Codebase Workshop - Instructor Guide

**Duration:** 2.5 hours  
**Prerequisites:** Completion of Git/GitHub and Meet WPILib workshops  
**Materials:** Laptops with both Universal and Robot2025 repositories cloned

---

## Pre-Workshop Setup (10 minutes before start)

### Instructor Preparation:
- [ ] Both Universal and Robot2025 repositories cloned and working
- [ ] VSCode with both repositories open in separate windows
- [ ] Example code exploration paths prepared
- [ ] Group assignment cards prepared (4 groups)
- [ ] Scavenger hunt checklist printed
- [ ] Projector ready for code demonstrations

### Student Check:
- [ ] Universal repository accessible and up-to-date
- [ ] Robot2025 repository cloned and accessible
- [ ] VSCode can open both projects without errors
- [ ] Git extensions working for code exploration

---

## 1. Code Architecture Overview (30 minutes)

### Opening Challenge (5 minutes)
**Present the scenario:**
> "You just joined an established FRC team. There are 50,000+ lines of code across two repositories. Your first task is to add a simple feature: make the robot's LEDs flash red when the elevator reaches its maximum height. Where do you even start?"

**Ask students:**
- "How would you approach this problem?"
- "What would you look for first?"
- "How do you avoid getting overwhelmed by all the code?"

### Repository Comparison Overview (25 minutes)

**Side-by-side exploration:**

#### Universal Repository (Educational Focus) - 10 minutes

1. **Open Universal in VSCode**
   ```
   Instructor: "Let's start with Universal - our learning repository"
   Students: Open Universal repository
   
   Instructor: "Look at the top-level structure in the Explorer"
   Key directories:
   - src/main/java/frc/robot/ - "All robot code"
   - platforms/ - "Different robot configurations"
   - subsystems/ - "Hardware control modules"
   - commands/ - "Robot behaviors and actions"
   - utilities/ - "Helper functions and tools"
   ```

2. **Highlight key design principles**
   ```
   Instructor: "Universal follows three key principles:"
   
   1. Multi-robot support: "One codebase, many robots"
      - Show platforms/ directory
      - Explain Config.java switching
   
   2. Simple, direct patterns: "Easy to understand"
      - Open DrivetrainSRX.java
      - Show direct motor control in periodic()
   
   3. Educational focus: "Built for learning"
      - Show MotorTester.java interactive testing
      - Show LedSubsystem.java visual feedback
   ```

#### Robot2025 Repository (Competition Focus) - 10 minutes

1. **Open Robot2025 in separate VSCode window**
   ```
   Instructor: "Now let's look at Robot2025 - our competition robot"
   Students: Open Robot2025 in new VSCode window
   
   Instructor: "Notice the different structure"
   Key directories:
   - src/main/java/frc/robot/subsystems/ - "Complex subsystem implementations"
   - Each subsystem has multiple files (IO interfaces, implementations)
   - util/ - "Advanced utility classes and frameworks"
   - commands/ - "Sophisticated command compositions"
   ```

2. **Highlight advanced patterns**
   ```
   Instructor: "Robot2025 follows different principles:"
   
   1. Hardware abstraction: "Real/Sim/Replay support"
      - Show elevator/ directory structure
      - Explain IO interface pattern
   
   2. Professional practices: "Industry-standard architecture"
      - Show AdvantageKit integration
      - Show comprehensive logging
   
   3. Competition focus: "Maximum performance and reliability"
      - Show complex autonomous commands
      - Show vision integration
   ```

#### When to Use Each Approach - 5 minutes

**Decision matrix:**
```
Instructor: "When would you use each approach?"

Universal is better for:
- Learning fundamental concepts
- Rapid prototyping
- Simple robots and test platforms
- When you need multiple robot support
- Educational environments

Robot2025 is better for:
- Competition robots
- Complex subsystem coordination  
- Professional development practices
- Advanced debugging and analysis
- When maximum performance is required
```

---

## 2. Common Patterns Deep Dive (45 minutes)

### Hardware Abstraction Comparison (15 minutes)

**Start with Universal's direct approach:**

1. **Examine simple motor control**
   ```
   Instructor: "Open Universal's DrivetrainSRX.java"
   Students: Navigate to subsystems/DrivetrainSRX.java
   
   Key code to highlight:
   Line ~20: TalonSRX talonDriveRight = new TalonSRX(Robot.config.driveRight);
   Line ~30: talonDriveRight.set(ControlMode.PercentOutput, rightStick);
   
   Instructor: "Direct hardware control - simple and understandable"
   Instructor: "The hardware object is created once and used directly"
   ```

2. **Show Robot2025's abstraction layers**
   ```
   Instructor: "Now open Robot2025's Drive subsystem"
   Students: Navigate to subsystems/drive/Drive.java
   
   Key patterns to show:
   Line ~30: private final GyroIO gyroIO;
   Line ~40: private final Module[] modules = new Module[4];
   
   Instructor: "Hardware is accessed through interfaces, not directly"
   Instructor: "The Drive class doesn't know if it's talking to real hardware or simulation"
   
   Show ModuleIO.java interface:
   Instructor: "This interface defines what a swerve module can do"
   Instructor: "Different implementations handle real hardware vs simulation"
   ```

3. **Compare the tradeoffs**
   ```
   Universal approach pros:
   - Easy to understand
   - Fast to implement
   - Direct cause and effect
   - Good for learning
   
   Robot2025 approach pros:
   - Testable without hardware
   - Supports multiple hardware types
   - Professional development practice
   - Advanced debugging capabilities
   ```

### Constants and Configuration (15 minutes)

**Show different organization approaches:**

1. **Universal's Config system**
   ```
   Instructor: "Open Universal's Config.java"
   Students: Navigate to Config.java
   
   Show enum-based switching:
   public enum RobotType { KeithMini, BlondeMini, Sibling2025, ... }
   
   Show platform-specific configs:
   if (currentRobot == RobotType.KeithMini) {
       driveLeft = 1;
       driveRight = 2;
   }
   
   Instructor: "Simple switch-based configuration"
   Instructor: "Easy to add new robots by adding enum values"
   ```

2. **Robot2025's Constants pattern**
   ```
   Instructor: "Open Robot2025's Constants.java"
   Students: Navigate to Constants.java
   
   Show structured constants:
   public static final class DriveConstants {
       public static final Distance TRACK_WIDTH = Meters.of(0.5);
       public static final Distance WHEEL_BASE = Meters.of(0.5);
   }
   
   Show units integration:
   Instructor: "Notice everything has units - Meters, Volts, Amps"
   Instructor: "This prevents unit conversion errors"
   ```

3. **When to use each approach**
   ```
   Config.java approach:
   - Multiple similar robots
   - Simple configuration needs
   - Easy platform switching
   
   Constants.java approach:
   - Single complex robot
   - Type safety with units
   - Professional development
   - Complex configuration validation
   ```

### Command Patterns Evolution (15 minutes)

**Show progression from simple to complex:**

1. **Universal's simple commands**
   ```
   Instructor: "Open Universal's TestCmd.java"
   Students: Navigate to commands/TestCmd.java
   
   Show basic structure:
   - initialize() - "Set up the command"
   - execute() - "Run every 20ms"
   - isFinished() - "When to stop"
   - end() - "Clean up"
   
   Instructor: "Simple, straightforward command pattern"
   ```

2. **Robot2025's command composition**
   ```
   Instructor: "Open Robot2025's AutonomousCommands.java"
   Students: Navigate to commands/AutonomousCommands.java
   
   Show complex command building:
   return Commands.sequence(
       elevator.goToCommand(ElevatorConstants.HIGH_POSITION),
       intake.startIntakeCommand(),
       Commands.waitSeconds(2.0),
       intake.stopIntakeCommand()
   );
   
   Instructor: "Commands are composed together to create complex behaviors"
   Instructor: "Each piece is simple, but they combine into sophisticated actions"
   ```

3. **Command factory pattern**
   ```
   Show static factory methods:
   public static Command scoreHighCommand() {
       return Commands.sequence(...);
   }
   
   Instructor: "Factory methods create reusable command combinations"
   Instructor: "Other parts of code can use scoreHighCommand() without knowing the details"
   ```

---

## 3. Subsystem Study Session (60 minutes)

### Group Formation and Assignment (10 minutes)

**Divide class into 4 groups:**

1. **Group 1: Drive Systems**
   - Universal: DrivetrainSRX.java, DrivetrainSpark.java
   - Robot2025: Drive.java, Module.java, ModuleIO implementations

2. **Group 2: Game Piece Manipulation**
   - Universal: Basic motor control patterns
   - Robot2025: AlgaeIntake, CoralIntake, EndEffector

3. **Group 3: Positioning Systems**
   - Universal: Simple subsystem patterns
   - Robot2025: Elevator.java with closed-loop control

4. **Group 4: Utilities and Support Systems**
   - Universal: Util.java, MotorTester.java
   - Robot2025: assembly/ package, logging utilities

**Give each group their assignment card with specific questions:**

### Group Work Session (35 minutes)

**Assignment cards for each group:**

#### Group 1: Drive Systems
```
Your mission: Understand how robots move

Questions to answer:
1. In DrivetrainSRX.java, trace the path from joystick input to motor output
2. What's the difference between tank drive and arcade drive?
3. In Robot2025's Drive.java, what is a swerve module?
4. How many motors does a swerve drive use vs tank drive?
5. Why is swerve drive more complex?

Files to examine:
- Universal: subsystems/DrivetrainSRX.java
- Universal: subsystems/DrivetrainSpark.java  
- Robot2025: subsystems/drive/Drive.java
- Robot2025: subsystems/drive/Module.java

Prepare to explain:
- How joystick input becomes wheel movement
- Pros/cons of each drive system
- Why Robot2025 uses the more complex approach
```

#### Group 2: Game Piece Manipulation  
```
Your mission: Understand how robots interact with game objects

Questions to answer:
1. How do the intake subsystems detect when they have a game piece?
2. What sensors are used in Robot2025's intake systems?
3. What is a state machine and why is it used?
4. How do Universal's simple motor patterns compare to Robot2025's complexity?
5. What safety features prevent damage to the robot?

Files to examine:
- Universal: subsystems/MotorTester.java (simple motor control)
- Robot2025: subsystems/intake/algae/AlgaeIntake.java
- Robot2025: subsystems/intake/coral/CoralIntake.java
- Robot2025: subsystems/intake/end_effector/EndEffector.java

Prepare to explain:
- How sensors provide feedback for intake control
- Why complex intakes need state machines
- Safety mechanisms that protect the robot
```

#### Group 3: Positioning Systems
```
Your mission: Understand precise robot positioning

Questions to answer:
1. What is closed-loop control and why is it needed?
2. How does the elevator know its current position?
3. What happens if the elevator tries to go too high?
4. How do limit switches provide safety?
5. What is a PID controller?

Files to examine:
- Universal: subsystems/ (simple positioning examples)
- Robot2025: subsystems/elevator/Elevator.java
- Robot2025: subsystems/elevator/ElevatorIO.java
- Robot2025: subsystems/elevator/ElevatorIOTalonFX.java

Prepare to explain:
- How encoders measure position
- Software vs hardware limit switches  
- Why precise positioning is important in competition
```

#### Group 4: Utilities and Support Systems
```
Your mission: Understand helper systems and tools

Questions to answer:
1. What mathematical utilities does Util.java provide?
2. How does MotorTester help with hardware debugging?
3. What is the assembly/ package in Robot2025 for?
4. How do logging and debugging tools work?
5. What utilities make programming easier?

Files to examine:
- Universal: utilities/Util.java
- Universal: subsystems/MotorTester.java
- Robot2025: util/assembly/ (entire package)
- Robot2025: util/Log.java

Prepare to explain:
- How utility functions simplify common tasks
- Debugging tools that help find problems
- Why good utilities make teams more productive
```

**Instructor circulates during group work:**
- Answer questions and provide guidance
- Help groups find relevant code sections
- Ensure groups are making progress
- Take notes on common questions for whole-class discussion

### Group Presentations (15 minutes)

**Each group presents for 3-4 minutes:**

**Presentation format:**
1. **What your subsystem does** (30 seconds)
2. **Key differences between Universal and Robot2025** (1 minute)
3. **Most interesting thing you discovered** (1 minute)
4. **One question that stumped your group** (30 seconds)

**Instructor facilitation:**
- Keep presentations on time
- Ask follow-up questions to deepen understanding
- Connect concepts between groups
- Address questions that stumped groups

---

## 4. Code Navigation Workshop (25 minutes)

### IDE Navigation Techniques (10 minutes)

**Teach essential VSCode navigation:**

1. **Go to Definition**
   ```
   Instructor: "Right-click on any method or class name"
   Instructor: "Select 'Go to Definition' or press F12"
   
   Demo: In Robot2025's Robot.java, right-click on "drive.periodic()"
   Students: Follow the navigation to Drive.java
   
   Instructor: "This is how you trace code execution"
   ```

2. **Find All References**
   ```
   Instructor: "Right-click on a method, select 'Find All References'"
   
   Demo: Find all references to "setAllColors" in Universal
   Students: See everywhere LEDs are controlled
   
   Instructor: "This shows you the impact of changing a method"
   ```

3. **Symbol Search**
   ```
   Instructor: "Press Ctrl+Shift+O to search symbols in current file"
   Instructor: "Press Ctrl+T to search symbols across entire project"
   
   Demo: Search for "elevator" across Robot2025
   Students: See all elevator-related code
   
   Instructor: "Fast way to find specific functionality"
   ```

4. **File Search**
   ```
   Instructor: "Press Ctrl+P to quickly open files by name"
   
   Demo: Type "Drive" to find drive-related files
   Students: Practice finding subsystems quickly
   
   Instructor: "Faster than clicking through directories"
   ```

### Reading Unfamiliar Code (15 minutes)

**Systematic approach to code exploration:**

1. **Start with interfaces and method signatures**
   ```
   Instructor: "When exploring new code, start with the 'what' before the 'how'"
   
   Example with Robot2025's ElevatorIO.java:
   - Look at method names: setHeight(), updateInputs()
   - Read comments and documentation
   - Understand the contract before the implementation
   
   Students: Examine ModuleIO.java interface
   Task: "List what a swerve module can do based on the interface"
   ```

2. **Follow data flow**
   ```
   Instructor: "Trace how data flows through the system"
   
   Example: Controller input → RobotContainer → Command → Subsystem → Hardware
   
   Demo in Universal:
   - Controller button press in platform file
   - Command execution
   - Subsystem method call
   - Hardware output
   
   Students: Trace elevator control flow in Robot2025
   ```

3. **Use comments and documentation**
   ```
   Instructor: "Good code tells you why, not just what"
   
   Show examples of helpful comments:
   - Intent comments: "// Ensure we don't exceed safe elevator height"
   - Warning comments: "// CAUTION: This assumes encoder is zeroed"
   - TODO comments: "// TODO: Add current limiting for motor protection"
   
   Students: Find and discuss good comments in both repositories
   ```

4. **Identify patterns and conventions**
   ```
   Instructor: "Look for consistent patterns across the codebase"
   
   Universal patterns:
   - Platform classes all extend RobotRunnable
   - Subsystems all extend SubsystemBase
   - Config system consistent across platforms
   
   Robot2025 patterns:
   - IO interfaces for hardware abstraction
   - Constants classes for configuration
   - Logged inputs/outputs for debugging
   
   Students: Find pattern examples in their assigned subsystems
   ```

---

## 5. Code Exploration Scavenger Hunt (35 minutes)

### Scavenger Hunt Setup (5 minutes)

**Explain the rules:**
> "You'll work in pairs to find specific code elements across both repositories. This simulates real scenarios where you need to locate and understand existing functionality before making changes."

**Distribute scavenger hunt sheets:**
- Pairs work together
- Use any navigation techniques learned
- Document file paths and line numbers
- Explain what you found, don't just copy code

### Scavenger Hunt Questions (25 minutes)

**Students work in pairs to find:**

#### Basic Navigation (Find file paths and explain purpose)
1. **Where is the main robot loop implemented?**
   - Find the method that runs every 20ms in both repositories
   - Explain what each implementation does differently

2. **How are motor controllers configured?**
   - Find where TalonSRX controllers are set up in Universal
   - Find where TalonFX controllers are configured in Robot2025
   - Compare the configuration approaches

3. **Where are controller button bindings defined?**
   - Find controller bindings in a Universal platform
   - Find controller bindings in Robot2025's RobotContainer
   - Explain the difference in organization

#### Intermediate Exploration (Trace code relationships)
4. **How does the elevator know its position?**
   - Find the encoder setup in Robot2025's elevator subsystem
   - Trace how position data flows from hardware to software
   - Identify what units are used for position

5. **What safety mechanisms protect the elevator?**
   - Find limit switch handling in the elevator code
   - Find software limits that prevent overextension
   - Explain what happens when limits are reached

6. **How are autonomous commands structured?**
   - Find an autonomous command that moves multiple subsystems
   - Trace the command composition pattern
   - Explain how commands coordinate multiple actions

#### Advanced Investigation (Understand design decisions)
7. **Why does Robot2025 use IO interfaces?**
   - Find a real hardware implementation and simulation implementation
   - Compare what's different between them
   - Explain the benefits of this abstraction

8. **How does Universal support multiple robots?**
   - Find where robot type is determined
   - Trace how different configurations are loaded
   - Find an example of platform-specific configuration

9. **What debugging tools are available?**
   - Find logging implementations in Robot2025
   - Find debugging utilities in Universal
   - Explain how each approach helps troubleshoot problems

#### Challenge Questions (For advanced students)
10. **How would you add a new subsystem?**
    - Identify the pattern used for existing subsystems
    - List the files you would need to create
    - Explain how you would integrate it with commands

### Scavenger Hunt Review (5 minutes)

**Quick sharing session:**
- Pairs share their most interesting discovery
- Discuss challenges encountered during navigation
- Highlight effective search strategies used

---

## 6. Testing and Debugging Patterns (20 minutes)

### Universal's Approach to Testing (8 minutes)

**Show educational debugging tools:**

1. **MotorTester for hardware verification**
   ```
   Instructor: "Open subsystems/MotorTester.java"
   Students: Navigate to the file
   
   Key features to highlight:
   - selectNextMotor() cycles through different motor types
   - Interactive testing through controller buttons
   - Real-time feedback for motor behavior
   
   Instructor: "This lets you test motors without writing complex code"
   Instructor: "Great for diagnosing hardware problems"
   ```

2. **LED feedback for visual debugging**
   ```
   Instructor: "LEDs provide immediate visual feedback"
   
   Show examples:
   - LEDs change color when subsystems are active
   - Different colors indicate different robot states
   - Visual confirmation that commands are executing
   
   Instructor: "Visual debugging is powerful for understanding robot behavior"
   ```

3. **Simple print statement debugging**
   ```
   Show examples in Universal code:
   System.out.println("Button pressed!");
   System.out.println("Motor speed: " + motorSpeed);
   
   Instructor: "Sometimes the simplest approach is the best"
   Instructor: "Print statements help you understand program flow"
   ```

### Robot2025's Advanced Debugging (12 minutes)

**Show professional debugging tools:**

1. **AdvantageKit logging and replay**
   ```
   Instructor: "Open any Robot2025 subsystem"
   Students: Look at elevator or drive subsystem
   
   Show logging patterns:
   Logger.recordOutput("Elevator/Position", position);
   Logger.recordOutput("Drive/Velocity", velocity);
   
   Instructor: "AdvantageKit records everything for later analysis"
   Instructor: "You can replay robot behavior in simulation"
   ```

2. **Dashboard integration**
   ```
   Show SmartDashboard usage:
   SmartDashboard.putNumber("Target Height", targetHeight);
   SmartDashboard.putBoolean("At Target", atTarget);
   
   Instructor: "Dashboard shows real-time robot data"
   Instructor: "Drivers and programmers can monitor robot health"
   ```

3. **Simulation testing for complex behaviors**
   ```
   Instructor: "Robot2025 has sophisticated simulation"
   
   Show simulation capabilities:
   - Physics simulation of robot movement
   - Sensor simulation with realistic noise
   - Vision system simulation with virtual cameras
   
   Instructor: "Test complex autonomous routines safely"
   Instructor: "Develop and debug without physical robot"
   ```

**Compare approaches:**
```
Universal debugging:
- Interactive hardware testing
- Visual feedback systems
- Simple, immediate results
- Great for learning and basic debugging

Robot2025 debugging:
- Comprehensive data logging
- Professional analysis tools
- Complex behavior simulation
- Advanced troubleshooting capabilities
```

---

## 7. Wrap-up and Assessment (15 minutes)

### Practical Knowledge Check (8 minutes)

**Scenario-based assessment:**

**Present scenarios and ask students to identify where they would look:**

1. **Scenario: "The robot's LEDs aren't working"**
   ```
   Good answers include:
   - Check LedSubsystem.java for hardware setup
   - Look at controller bindings for LED commands
   - Verify LED port configuration in Config.java
   - Check for error messages in console output
   ```

2. **Scenario: "The elevator moves too slowly"**
   ```
   Good answers include:
   - Look in ElevatorIO implementation for motor speed settings
   - Check Constants.java for elevator speed limits
   - Examine PID controller tuning parameters
   - Verify motor controller configuration
   ```

3. **Scenario: "Need to add a new autonomous routine"**
   ```
   Good answers include:
   - Look at existing autonomous commands for patterns
   - Check AutonomousCommands.java for command composition
   - Understand subsystem command factories
   - Test in simulation before deploying
   ```

### Key Takeaways Discussion (7 minutes)

**Rapid review of major concepts:**

**Ask students:**
- "What's the biggest difference between Universal and Robot2025 architectures?"
- "When would you choose simplicity over abstraction?"
- "What navigation technique was most helpful for exploring code?"
- "How do you approach unfamiliar code without getting overwhelmed?"

**Reinforce key principles:**
1. **Start with interfaces and high-level structure**
2. **Use IDE navigation tools effectively**
3. **Follow data flow from input to output**
4. **Look for patterns and consistency**
5. **Use appropriate debugging tools for the situation**

### Next Workshop Preview

**Set expectations for hardware workshop:**
> "Next workshop connects all this code to physical reality. You'll see how the software concepts we explored control actual motors, sensors, and mechanisms. We'll map the code you now understand to the hardware it controls."

**Preparation assignment:**
- "Choose one subsystem you explored today"
- "Read through its code again, focusing on hardware interactions"
- "Come to the hardware workshop ready to find that subsystem on the physical robot"

---

## Troubleshooting Guide for Instructors

### Common Issues and Solutions:

**"Students can't find the code they're looking for":**
- Teach symbol search (Ctrl+T) early and often
- Show multiple navigation approaches
- Pair struggling students with successful ones
- Provide specific file paths when needed

**"Code seems overwhelming to students":**
- Emphasize starting with method signatures and comments
- Focus on understanding purpose before implementation
- Break complex code into smaller, understandable pieces
- Remind students that understanding takes time

**"Groups finish at very different speeds":**
- Prepare extension questions for fast groups
- Have advanced students help struggling groups
- Adjust presentation timing based on group progress
- Use early finishers as peer tutors

**"Students get lost in implementation details":**
- Redirect focus to high-level concepts
- Use whiteboards to diagram system relationships
- Emphasize understanding over memorization
- Connect details back to bigger picture

### Backup Plans:

**If repository access fails:**
- Use local offline copies of key files
- Focus on printed code examples
- Emphasize conceptual understanding over hands-on exploration
- Show pre-captured screenshots of code navigation

**If time runs short:**
- Prioritize group presentations over scavenger hunt
- Focus on major architectural differences
- Assign detailed exploration as homework
- Extend session if possible

**If students struggle with Java syntax:**
- Focus on structure and patterns over syntax details
- Use pseudocode to explain complex concepts
- Emphasize that syntax familiarity comes with practice
- Connect concepts to familiar programming patterns

### Extension Activities:

**For advanced students who finish early:**
- Explore git history to see how code evolved
- Find and explain design patterns in the code
- Identify potential improvements or refactoring opportunities
- Help other students with their exploration

**Additional challenges:**
- Compare similar subsystems across both repositories
- Find examples of good vs poor code comments
- Identify code that could benefit from abstraction
- Explore how testing is implemented in both codebases