# Learning the Hardware Workshop - Instructor Guide

**Duration:** 3 hours  
**Prerequisites:** Completion of all previous workshops  
**Materials:** Practice robot, laptops, basic electronics tools, multimeter, safety equipment

---

## Pre-Workshop Setup (15 minutes before start)

### Instructor Preparation:
- [ ] Practice robot powered up and operational
- [ ] All motor controllers and sensors functional
- [ ] Universal and Robot2025 code deployable to practice robot
- [ ] Safety equipment available (safety glasses, closed-toe shoes required)
- [ ] Basic tools ready (multimeters, Allen keys, screwdrivers)
- [ ] Hardware identification sheets printed
- [ ] Camera/phone ready for documentation exercise

### Safety Check:
- [ ] Main breaker easily accessible and labeled
- [ ] Emergency stop procedures posted
- [ ] Clear workspace around robot (no trip hazards)
- [ ] First aid kit location known
- [ ] Fire extinguisher location noted
- [ ] All students briefed on safety rules

### Student Check:
- [ ] Safety glasses and closed-toe shoes
- [ ] Laptops with both repositories and driver station software
- [ ] Understanding of code structure from previous workshops
- [ ] Notebooks/devices for documentation

---

## 1. Robot Systems Overview (30 minutes)

### Safety Briefing (10 minutes)

**Critical safety rules:**
> "Before we touch any hardware, we must establish safety protocols. Robots can move unexpectedly and have stored electrical energy even when 'off'."

**Essential safety rules:**
1. **Power awareness:** "Main breaker OFF before any electrical work"
2. **Moving parts:** "Keep clear of robot when enabled"
3. **Emergency stop:** "Driver station disable stops all motion immediately"
4. **Capacitor safety:** "Wait 30 seconds after power-off before touching electrical components"
5. **Eye protection:** "Safety glasses required when robot is moving"

**Demonstrate emergency procedures:**
```
Instructor: "Let me show you the emergency stop procedures"
1. Show main breaker location and operation
2. Demonstrate driver station disable
3. Show emergency stop button if available
4. Practice emergency procedures with students
```

### Power and Control System Tour (20 minutes)

**Physical system walkthrough:**

1. **Power Distribution System**
   ```
   Instructor: "Let's start with how power flows through the robot"
   
   Show on practice robot:
   - Battery connection and main breaker
   - Power Distribution Panel (PDP/PDH)
   - 12V and 5V regulation systems
   - Motor controller power connections
   
   Instructor: "The PDP monitors current draw and can shut down overloaded circuits"
   Students: Locate PDP on practice robot and identify main power paths
   ```

2. **Control System Components**
   ```
   Show and explain each component:
   
   RoboRIO:
   - "Main computer running your code"
   - "Connects to sensors and motor controllers"
   - "Communicates with driver station wirelessly"
   
   Radio:
   - "Provides robot-to-driver station communication"
   - "Must be properly configured for competition"
   - "Different radio for practice vs competition"
   
   Driver Station:
   - "Laptop running driver station software"
   - "Shows robot status and enables operation"
   - "Sends joystick commands to robot"
   ```

3. **Connect to code examples**
   ```
   Instructor: "Open Universal's Config.java"
   Students: Find hardware port definitions
   
   Point out on robot:
   - "Port 1 motor controller corresponds to this code"
   - "RoboRIO digital input 0 connects to this limit switch"
   - "CAN ID 5 motor controller is physically labeled"
   
   Instructor: "Code and hardware must match exactly"
   ```

---

## 2. Motor Controllers and Motors Deep Dive (45 minutes)

### Motor Controller Identification Exercise (15 minutes)

**Hands-on hardware identification:**

1. **Locate different motor controller types**
   ```
   Instructor: "Let's find each type of motor controller on our robot"
   
   Create identification checklist:
   - [ ] TalonSRX (older, black, CAN connection)
   - [ ] SparkMax (REV, silver/red, CAN connection)
   - [ ] TalonFX/Kraken (newer, integrated with motor)
   - [ ] Any PWM controllers (direct RoboRIO connection)
   
   Students: Work in pairs to locate and identify each type
   ```

2. **Match hardware to code configuration**
   ```
   Instructor: "Open Universal's MotorTester.java"
   Students: Find motor controller instantiation code
   
   For each motor found:
   - Check physical CAN ID label
   - Find corresponding code configuration
   - Verify motor type matches code expectations
   
   Common code patterns:
   TalonSRX motor = new TalonSRX(canID);
   CANSparkMax motor = new CANSparkMax(canID, MotorType.kBrushless);
   ```

3. **Understand CAN bus wiring**
   ```
   Instructor: "Follow the CAN bus wires"
   Students: Trace yellow/green wire pairs between devices
   
   Key concepts:
   - Daisy-chain topology (device to device)
   - Each device needs unique CAN ID
   - Termination resistors at both ends
   - Signal integrity depends on proper wiring
   ```

### Motor Testing with Universal's MotorTester (20 minutes)

**Controlled motor testing exercise:**

1. **Deploy Universal code to practice robot**
   ```
   Instructor: "Let's put Universal code on the robot"
   
   Steps:
   - Connect laptop to robot via USB or WiFi
   - Open Universal in VSCode
   - Press Ctrl+Shift+P, select "WPILib: Deploy Robot Code"
   - Wait for successful deployment
   - Enable robot in driver station
   ```

2. **Use MotorTester for systematic testing**
   ```
   Instructor: "MotorTester lets us safely test each motor individually"
   
   Testing procedure:
   - Connect game controller to driver station
   - Use MotorTester buttons to cycle through motor types
   - Apply small joystick input to test motor response
   - Observe motor movement and direction
   - Note any motors that don't respond as expected
   
   Safety notes:
   - Start with very small joystick inputs
   - Be ready to disable robot if unexpected movement occurs
   - Keep clear of moving parts
   ```

3. **Observe different motor characteristics**
   ```
   Compare motor behaviors:
   
   TalonSRX with older motors:
   - May have more mechanical noise
   - Different torque characteristics
   - Simpler control options
   
   SparkMax with NEO motors:
   - Quieter operation
   - Higher efficiency
   - More advanced control features
   
   TalonFX/Kraken:
   - Integrated design
   - High resolution feedback
   - Advanced control capabilities
   ```

### Motor Control Concepts (10 minutes)

**Connect hardware behavior to control theory:**

1. **Open-loop vs closed-loop control**
   ```
   Demonstrate with MotorTester:
   
   Open-loop (percent output):
   - "Set motor to 50% power"
   - "Motor speed depends on load and battery voltage"
   - "No feedback to maintain consistent speed"
   
   Closed-loop (velocity control):
   - "Set motor to specific RPM"
   - "Controller automatically adjusts power to maintain speed"
   - "Requires encoder feedback"
   ```

2. **Encoder feedback demonstration**
   ```
   Show encoder connections on motors:
   - Optical encoders on older motors
   - Integrated encoders in NEO and Kraken motors
   - Absolute vs incremental encoders
   
   Connect to Robot2025 code:
   Instructor: "Robot2025 uses encoder feedback extensively"
   Show: Elevator position control, swerve module steering
   ```

---

## 3. Sensor Integration Workshop (50 minutes)

### Encoder and Position Feedback (15 minutes)

**Hands-on encoder exploration:**

1. **Locate encoders on practice robot**
   ```
   Find different encoder types:
   - Motor-integrated encoders (NEO, Kraken)
   - Separate optical encoders on older motors
   - Absolute encoders (CANcoders, through-bore encoders)
   - Potentiometers for simple position sensing
   
   Students: Document encoder locations and types
   ```

2. **Connect encoders to Robot2025 drive system**
   ```
   Instructor: "Open Robot2025's Module.java"
   Students: Find encoder setup code
   
   Key concepts:
   - Drive encoder measures wheel rotation
   - Turn encoder measures module angle
   - Both encoders needed for swerve drive
   - Encoder resolution affects precision
   
   Show physical swerve module if available:
   - Point out drive motor and encoder
   - Point out turn motor and absolute encoder
   - Explain why both are necessary
   ```

3. **Encoder calibration and zeroing**
   ```
   Demonstrate encoder concepts:
   
   Incremental encoders:
   - Must be zeroed on robot startup
   - Lose position when power is lost
   - High resolution for precise control
   
   Absolute encoders:
   - Remember position when power is restored
   - Used for critical positioning systems
   - Calibration sets "zero" reference point
   ```

### Limit Switches and Safety Systems (15 minutes)

**Safety system exploration:**

1. **Find limit switches on practice robot**
   ```
   Locate different switch types:
   - Mechanical limit switches (lever arm type)
   - Magnetic switches (proximity sensors)
   - Optical beam-break sensors
   - Current-based limit detection
   
   Students: Test switches manually (robot disabled)
   - Press limit switch and observe LED indicator
   - Use multimeter to verify switch operation
   ```

2. **Connect to Robot2025 elevator safety**
   ```
   Instructor: "Open Robot2025's ElevatorIOTalonFX.java"
   Students: Find limit switch handling code
   
   Show safety mechanisms:
   - Hardware limit switches prevent overextension
   - Software limits provide backup protection
   - Current limiting detects mechanical binding
   - Emergency stop procedures
   
   Code example:
   if (inputs.lowerLimitPressed) {
       io.setVoltage(Volts.zero());
   }
   ```

3. **Test limit switch behavior**
   ```
   If elevator available on practice robot:
   - Deploy Robot2025 code
   - Manually trigger limit switches
   - Observe robot response in dashboard
   - Verify safety systems activate properly
   
   Safety note: Always test limit switches before operating mechanisms
   ```

### Vision Systems Introduction (20 minutes)

**Camera and vision system exploration:**

1. **Identify vision hardware**
   ```
   Find vision components on practice robot:
   - Limelight cameras (if available)
   - USB cameras connected to RoboRIO
   - Processing indicators (LED rings, targeting lights)
   - Camera mounting and field of view
   
   Students: Note camera locations and orientations
   ```

2. **Connect to Robot2025 vision subsystem**
   ```
   Instructor: "Open Robot2025's Vision.java"
   Students: Examine vision processing code
   
   Key concepts:
   - AprilTag detection for field positioning
   - Target tracking for autonomous navigation
   - Multiple camera support
   - Real-time image processing
   
   Show VisionConstants.java:
   - Camera mounting positions and angles
   - Target identification parameters
   - Vision processing pipeline settings
   ```

3. **Demonstrate vision system operation**
   ```
   If vision system operational:
   - Deploy Robot2025 code with vision enabled
   - Show camera feed in dashboard
   - Use AprilTag targets to demonstrate detection
   - Observe robot's response to vision targets
   
   Alternative if vision not available:
   - Show recorded vision footage
   - Explain vision processing concepts
   - Connect vision data to autonomous navigation
   ```

---

## 4. Pneumatics and Actuators (35 minutes)

### Pneumatic System Overview (15 minutes)

**Air-powered system exploration:**

1. **Locate pneumatic components**
   ```
   Find pneumatic system parts:
   - Air compressor and storage tank
   - Pressure regulation and relief valves
   - Solenoid valves for air flow control
   - Pneumatic cylinders and actuators
   - Pressure sensors and gauges
   
   Students: Trace air flow from compressor to cylinders
   ```

2. **Connect to Universal pneumatic code**
   ```
   Instructor: "Open Universal's MySolenoidPCM.java"
   Students: Examine solenoid control code
   
   Key concepts:
   - Single vs double solenoids
   - Pneumatic Control Module (PCM) interfaces
   - Pressure monitoring and control
   - Air flow direction control
   
   Code patterns:
   Solenoid valve = new Solenoid(PneumaticsModuleType.CTREPCM, 0);
   valve.set(true);  // Extend cylinder
   valve.set(false); // Retract cylinder
   ```

### Pneumatic System Operation (20 minutes)

**Hands-on pneumatic testing:**

1. **Test pneumatic system operation**
   ```
   If pneumatics available on practice robot:
   - Deploy Universal code with pneumatic controls
   - Connect controller for solenoid activation
   - Test cylinder extension and retraction
   - Monitor air pressure during operation
   
   Safety considerations:
   - Ensure proper pressure regulation
   - Check for air leaks
   - Verify emergency air release valve
   ```

2. **Understand pneumatic advantages and limitations**
   ```
   Discuss pneumatic characteristics:
   
   Advantages:
   - High force output
   - Simple control (extend/retract)
   - Reliable in harsh environments
   - Fast actuation speed
   
   Limitations:
   - Limited air supply
   - Binary positioning (not proportional)
   - Requires compressor and pressure system
   - Air leaks reduce efficiency
   ```

3. **Compare to electric actuators**
   ```
   Show comparison with motor-driven systems:
   
   Pneumatic actuators:
   - Fast, powerful, binary motion
   - Good for grippers, pushers, clamps
   - Limited positioning precision
   
   Electric actuators (motors):
   - Precise positioning and speed control
   - Proportional control
   - No air supply needed
   - More complex control systems
   ```

---

## 5. Wiring and CAN Bus Deep Dive (30 minutes)

### Electrical System Architecture (15 minutes)

**Systematic wiring exploration:**

1. **Power distribution tracing**
   ```
   Trace power flow through robot:
   - Battery → Main Breaker → PDP
   - PDP → Motor controller power (high current)
   - PDP → RoboRIO power (low current)
   - PDP → Pneumatic compressor
   - PDP → LED strips and accessories
   
   Students: Use multimeter to verify voltage at key points
   Safety: Only measure with instructor supervision
   ```

2. **CAN bus network mapping**
   ```
   Map CAN network connections:
   - RoboRIO as CAN bus master
   - Motor controllers as CAN devices
   - Pneumatic Control Module (PCM)
   - Other CAN sensors and devices
   
   Students: Follow yellow/green CAN wires
   Document: Device type, CAN ID, physical location
   ```

3. **Digital and analog I/O connections**
   ```
   Identify sensor connections:
   - Digital inputs (limit switches, encoders)
   - Analog inputs (potentiometers, pressure sensors)
   - PWM outputs (simple motor controllers, servos)
   - I2C/SPI communications (advanced sensors)
   
   Connect to RoboRIO documentation and port diagrams
   ```

### Troubleshooting Common Issues (15 minutes)

**Practical debugging scenarios:**

1. **CAN device communication problems**
   ```
   Common symptoms and solutions:
   
   "CAN device not found":
   - Check CAN ID conflicts (duplicate IDs)
   - Verify CAN wiring connections
   - Check for proper termination resistors
   - Use driver station to scan for CAN devices
   
   Demonstration:
   - Disconnect CAN device and observe error
   - Show diagnostic tools in driver station
   - Reconnect and verify proper operation
   ```

2. **Sensor reading issues**
   ```
   Troubleshooting sensor problems:
   
   "Limit switch not working":
   - Verify wiring connections
   - Test switch manually with multimeter
   - Check software configuration (pull-up resistors)
   - Confirm correct digital input port
   
   "Encoder giving bad readings":
   - Check encoder power and signal connections
   - Verify encoder type matches code configuration
   - Look for mechanical damage or misalignment
   - Test encoder resolution and direction
   ```

3. **Motor control problems**
   ```
   Motor troubleshooting approaches:
   
   "Motor not responding":
   - Check motor controller CAN communication
   - Verify motor power connections
   - Test with MotorTester for hardware validation
   - Check for motor controller fault codes
   
   "Motor moves wrong direction":
   - Software inversion vs hardware wiring
   - Phase order for brushless motors
   - Encoder direction configuration
   ```

---

## 6. Hardware-Software Integration Challenge (45 minutes)

### Challenge Setup and Team Formation (10 minutes)

**Practical integration exercise:**

**Challenge Description:**
> "Your team has just received a practice robot, but the documentation is incomplete. You need to create a comprehensive hardware-software mapping that future programmers can use to understand and modify the robot."

**Form teams of 3-4 students:**
- **Hardware specialist**: Documents physical components
- **Software specialist**: Maps code to hardware
- **Testing specialist**: Verifies functionality
- **Documentation specialist**: Creates reference guide

### Phase 1: Hardware Audit (15 minutes)

**Systematic documentation exercise:**

1. **Create hardware inventory**
   ```
   Students document for each subsystem:
   - Motor controllers (type, CAN ID, location)
   - Sensors (type, connection port, purpose)
   - Pneumatic components (solenoid ports, cylinder type)
   - Power connections and current limits
   
   Use provided hardware audit worksheet:
   - Component photos with labels
   - Wiring diagrams and connections
   - Physical measurements and specifications
   ```

2. **Map electrical connections**
   ```
   Create connection diagrams:
   - RoboRIO port usage (digital, analog, PWM)
   - CAN bus device layout and IDs
   - Power distribution and current draw
   - Pneumatic control module connections
   
   Tools: Multimeter, camera, measuring tape
   ```

### Phase 2: Code-Hardware Correlation (15 minutes)

**Connect software to physical reality:**

1. **Match code configurations to hardware**
   ```
   For each subsystem found:
   - Find corresponding code in Universal/Robot2025
   - Verify port numbers and device IDs match
   - Document any discrepancies found
   - Note software configurations vs hardware setup
   
   Create mapping table:
   Hardware Component | Code Location | Configuration Details
   TalonSRX CAN ID 5  | DrivetrainSRX.java line 25 | Left drive motor
   ```

2. **Verify software-hardware integration**
   ```
   Testing checklist for each subsystem:
   - Deploy relevant code to robot
   - Test basic functionality with MotorTester
   - Verify sensor readings in dashboard
   - Check limit switch and safety systems
   - Document any non-functional components
   ```

### Phase 3: Functionality Testing (15 minutes)

**Systematic testing and validation:**

1. **Test each subsystem systematically**
   ```
   Create test procedures:
   - Motor direction and speed verification
   - Sensor reading accuracy and range
   - Safety system activation and response
   - Pneumatic operation and pressure monitoring
   
   Document results:
   - Pass/fail for each test
   - Notes on unexpected behavior
   - Recommendations for fixes or improvements
   ```

2. **Integration testing**
   ```
   Test subsystem interactions:
   - Multiple subsystems operating simultaneously
   - Command coordination and scheduling
   - Safety systems under load
   - Communication reliability under stress
   
   Performance metrics:
   - Response time to commands
   - Accuracy of positioning systems
   - Reliability of sensor readings
   ```

---

## 7. Documentation and Presentation (20 minutes)

### Create Hardware Reference Guide (10 minutes)

**Collaborative documentation creation:**

**Each team creates:**
1. **Visual hardware map** with photos and labels
2. **Code-hardware correlation table** 
3. **Testing results summary**
4. **Troubleshooting guide** for common issues
5. **Recommendations** for improvements or fixes

**Documentation standards:**
- Clear, labeled photographs
- Consistent naming conventions
- File locations and line numbers for code references
- Step-by-step procedures for testing

### Team Presentations (10 minutes)

**Each team presents for 2-3 minutes:**

**Presentation format:**
1. **Hardware overview** - What's on this robot?
2. **Key findings** - Most important discoveries
3. **Integration challenges** - Problems encountered and solved
4. **Recommendations** - What needs attention or improvement

**Instructor facilitation:**
- Keep presentations focused and on time
- Ask clarifying questions about technical details
- Highlight good documentation practices
- Note common issues across teams

---

## 8. Wrap-up and Assessment (15 minutes)

### Skills Demonstration (7 minutes)

**Practical assessment scenarios:**

**Ask students to demonstrate:**

1. **Safe robot operation**
   ```
   Scenario: "Show me how to safely enable the robot for testing"
   
   Correct procedure:
   - Verify all personnel clear of robot
   - Check emergency stop accessibility
   - Enable robot in driver station
   - Start with minimal inputs
   - Monitor for unexpected behavior
   ```

2. **Hardware troubleshooting**
   ```
   Scenario: "The left drive motor isn't working - what would you check?"
   
   Good troubleshooting approach:
   - Check CAN communication (driver station diagnostics)
   - Verify motor controller power connections
   - Test with MotorTester to isolate hardware/software
   - Check code configuration against hardware labels
   - Use multimeter to verify electrical connections
   ```

3. **Code-hardware connection**
   ```
   Scenario: "Explain how joystick input becomes motor movement"
   
   Complete answer includes:
   - Controller input through driver station
   - Network communication to robot
   - Code processing in robot program
   - CAN bus communication to motor controller
   - Motor controller driving physical motor
   ```

### Key Concepts Review (8 minutes)

**Comprehensive knowledge check:**

**Essential concepts students should understand:**
- **Power system:** Battery → breaker → PDP → devices
- **Communication:** Driver station ↔ Radio ↔ RoboRIO ↔ CAN devices
- **Control loop:** Sensor → Code → Motor controller → Motor → Mechanism → Sensor
- **Safety systems:** Emergency stops, limit switches, current limiting
- **Debugging approach:** Start with simple tests, isolate problems systematically

**Real-world application:**
> "You now understand how software controls hardware in competition robots. This knowledge helps you debug problems quickly, design better systems, and work effectively with both code and mechanical teams."

**Career connections:**
- Industrial automation and robotics
- Automotive control systems  
- Aerospace flight control systems
- Medical device development
- Any system combining software and hardware

---

## Troubleshooting Guide for Instructors

### Safety Issues:

**Robot moving unexpectedly:**
- Immediately disable robot via driver station
- Check for stuck joystick inputs
- Verify code is correct for robot configuration
- Review safety procedures with students

**Electrical safety concerns:**
- Always power down before electrical work
- Verify capacitor discharge procedures
- Use proper tools and PPE
- Have qualified adult supervise all electrical work

### Technical Problems:

**Robot won't enable:**
- Check battery voltage and connections
- Verify radio communication link
- Look for CAN device faults in driver station
- Check for code deploy errors

**CAN devices not responding:**
- Scan for CAN devices in driver station
- Check for duplicate CAN IDs
- Verify CAN wiring integrity
- Power cycle robot and re-test

**Sensors giving bad readings:**
- Check wiring connections and power
- Verify sensor type matches code configuration
- Test sensor independently with multimeter
- Check for interference or mechanical damage

### Workshop Management:

**Students overwhelmed by complexity:**
- Focus on one subsystem at a time
- Use simpler examples before complex ones
- Pair struggling students with successful ones
- Emphasize understanding over memorization

**Time management issues:**
- Prioritize safety and core concepts
- Adjust hands-on activities based on progress
- Use advanced students as peer helpers
- Extend workshop if facility allows

**Equipment failures:**
- Have backup robots or components if possible
- Focus on working subsystems
- Use photos/videos of non-functional systems
- Emphasize troubleshooting skills over perfect demos

### Extension Activities:

**For advanced students:**
- Explore advanced motor control (FOC, current limiting)
- Investigate sensor fusion and filtering
- Study power management and optimization
- Research competition-specific hardware requirements

**Follow-up projects:**
- Create detailed wiring diagrams for practice robot
- Develop troubleshooting procedures for common problems
- Design hardware improvements or additions
- Mentor newer students in hardware concepts

### Assessment Rubric:

**Excellent (4):**
- Demonstrates comprehensive understanding of hardware-software integration
- Can independently troubleshoot complex problems
- Explains concepts clearly to others
- Follows all safety procedures automatically

**Proficient (3):**
- Understands major hardware concepts and safety procedures
- Can troubleshoot common problems with guidance
- Makes appropriate connections between code and hardware
- Generally follows safety procedures

**Developing (2):**
- Shows basic understanding of hardware components
- Needs assistance with troubleshooting
- Can identify some code-hardware connections
- Follows safety procedures when reminded

**Beginning (1):**
- Limited understanding of hardware concepts
- Cannot troubleshoot without significant help
- Difficulty connecting code to physical systems
- Requires constant safety supervision