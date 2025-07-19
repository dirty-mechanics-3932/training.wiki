# Git and Github with VSCode Workshop - Instructor Guide

**Duration:** 2 hours  
**Prerequisites:** Students have VSCode with WPILib installed  
**Materials:** Laptops, GitHub accounts, Universal repository access

---

## Pre-Workshop Setup (5 minutes before start)

### Instructor Preparation:
- [ ] Universal repository is accessible to all students
  - [ ] Student list with GitHub usernames (if available)
  - [ ] Add student to Programming github team at https://github.com/orgs/dirty-mechanics-3932/teams/programming-team.
- [ ] Projector/screen ready for demonstrations
- [ ] Example conflict scenarios prepared

### Student Check:
- [ ] VSCode installed and working
- [ ] GitHub account created
- [ ] Internet connection working

---

## 1. Introduction to Version Control (15 minutes)

### Opening Questions (3 minutes)
**Ask students:**
- "Who has worked on a group project where multiple people edited the same document?"
- "What problems did you run into?"
- "How did you solve version conflicts?"

### Why Version Control Matters in Robotics (7 minutes)
**Explain with examples:**

**Multiple programmers scenario:**
> "Imagine Sarah is working on the drive system code while Jake is working on the intake system. Without version control, how would they combine their work? What if they both need to change the same configuration file?"

**Competition pressure example:**
> "It's 2 AM at competition. Your robot was working perfectly, but someone made a change and now the autonomous doesn't work. You need to get back to the working version IMMEDIATELY. Version control is your lifeline."

**Real team examples:**
- Show the Robot2025 repository on GitHub
- Point out the commit history: "See how we can track every change made to the robot code"
- Show contributors: "Multiple team members all working on the same codebase safely"

### Git vs GitHub vs VSCode (5 minutes)
**Use analogy:**
> "Think of Git like a super-powered save system for your code. GitHub is like Google Drive for Git repositories. VSCode is like Microsoft Word with Git built right in."

**Draw on board/screen:**
```
Your Computer (VSCode) ←→ Git (Local) ←→ GitHub (Cloud)
      ↑                        ↑              ↑
   Edit code              Track changes    Share & backup
```

---

## 2. VSCode Git Setup and Interface (25 minutes)

### GitHub Authentication Setup (10 minutes)

**Step-by-step with students:**

1. **Open VSCode**
   - "Everyone open VSCode now"

2. **Install GitHub Extension**
   - Press `Ctrl+Shift+X` (Extensions)
   - Search "GitHub Pull Requests and Issues"
   - Click Install if not already installed

3. **Sign into GitHub**
   - Press `Ctrl+Shift+P` (Command Palette)
   - Type "GitHub: Sign In"
   - Follow the browser authentication flow
   - **Wait for everyone to complete this step**

4. **Configure Git Identity**
   - Open Terminal in VSCode (`Ctrl+Shift+`` `)
   - Type these commands (have students substitute their info):
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "your.email@example.com"
   ```

### VSCode Git Interface Tour (15 minutes)

**Demonstrate each feature as you explain:**

1. **Source Control Panel**
   - "Press `Ctrl+Shift+G` to open Source Control"
   - "This is your main Git interface in VSCode"
   - Show empty state: "When you have no repository open, it looks like this"

2. **Clone the Universal Repository**
   - Press `Ctrl+Shift+P`
   - Type "Git: Clone"
   - Use Universal repository URL: `[provide actual URL]`
   - Choose a location (suggest Desktop/FRC folder)
   - Click "Open" when prompted

3. **Interface Elements Tour**
   - **File Explorer**: Point out file change indicators (M, U, A, D)
   - **Status Bar**: Show current branch name
   - **Source Control Panel**: Currently empty because no changes

**Have students follow along:**
- "Everyone should now have the Universal repository open in VSCode"
- "Raise your hand if you don't see the Source Control panel"

---

## 3. Basic Git Workflow in VSCode (35 minutes)

### Making and Tracking Changes (15 minutes)

**Guided exercise - everyone follows along:**

1. **Make a simple change**
   ```
   Instructor: "Open src/main/java/frc/robot/Robot.java"
   Students: Navigate to the file
   Instructor: "Add a comment at the top after the package line"
   Example: // Modified by [Your Name] in Git workshop
   Students: Add their own name
   ```

2. **Observe the changes**
   ```
   Instructor: "Look at the File Explorer - see the 'M' next to Robot.java?"
   Instructor: "That means Modified. Let's see what changed."
   Students: Click on Robot.java in Source Control panel
   ```

3. **View the diff**
   ```
   Instructor: "This split view shows what you changed"
   Instructor: "Red lines were removed, green lines were added"
   Instructor: "The '+' sign shows your new line"
   ```

### Staging and Committing (20 minutes)

**Step-by-step process:**

1. **Stage the changes**
   ```
   Instructor: "In Source Control panel, click the '+' next to Robot.java"
   Students: Click the + button
   Instructor: "Now it's moved to 'Staged Changes' - this means it's ready to commit"
   ```

2. **Write a commit message**
   ```
   Instructor: "In the message box at the top, type:"
   Example: "Add workshop participant name to Robot.java"
   Students: Type their own descriptive message
   Instructor: "Good commit messages explain WHY you made the change"
   ```

3. **Commit the changes**
   ```
   Instructor: "Click the checkmark button to commit"
   Students: Click commit
   Instructor: "Notice the Source Control panel is now clean"
   ```

4. **Push to remote**
   ```
   Instructor: "Look at the status bar - see the sync arrow?"
   Instructor: "Click it to push your changes to GitHub"
   Students: Click sync button
   Instructor: "You may need to authenticate - follow the prompts"
   ```

**Troubleshooting pause:**
- "Raise your hand if you got any errors"
- Common issues: authentication, network problems
- Help students individually

---

## 4. Branching in VSCode (30 minutes)

### Understanding Branches (10 minutes)

**Analogy explanation:**
> "Branches are like parallel universes for your code. You can experiment in a branch without affecting the main timeline. If your experiment works, you merge it back. If not, you delete the branch and pretend it never happened."

**Real-world example:**
> "Sarah wants to add a new autonomous routine, but she doesn't want to break the existing autonomous that works. She creates a branch called 'feature/sarah-auto-routine' and experiments there."

### Creating Branches (20 minutes)

**Guided exercise:**

1. **Create a new branch**
   ```
   Instructor: "Click on 'main' in the status bar"
   Students: Click on branch name
   Instructor: "Click 'Create new branch from...'"
   Instructor: "Name it: feature/[yourname]-led-experiment"
   Example: "feature/alex-led-experiment"
   Students: Create their own branch
   ```

2. **Make branch-specific changes**
   ```
   Instructor: "Open src/main/java/frc/robot/subsystems/LedSubsystem.java"
   Students: Navigate to file
   Instructor: "Find the setAllColors method"
   Instructor: "Add a comment above it explaining what it does"
   Students: Add their own comment
   ```

3. **Commit on the branch**
   ```
   Instructor: "Stage and commit this change"
   Students: Use Source Control panel
   Instructor: "Notice you're on your feature branch, not main"
   Students: Check status bar shows their branch name
   ```

4. **Switch between branches**
   ```
   Instructor: "Click your branch name, select 'main'"
   Students: Switch to main branch
   Instructor: "Notice your LED comment disappeared - it's only on your feature branch"
   Instructor: "Switch back to your feature branch"
   Students: Switch back and see their changes return
   ```

---

## 5. GitHub Integration in VSCode (20 minutes)

### Creating Pull Requests (15 minutes)

**Demonstrate the workflow:**

1. **Push feature branch**
   ```
   Instructor: "Make sure you're on your feature branch"
   Instructor: "Push your changes using the sync button"
   Students: Push their feature branches
   ```

2. **Create PR from VSCode**
   ```
   Instructor: "Open the GitHub Pull Requests extension panel"
   Instructor: "Click 'Create Pull Request'"
   Instructor: "Title: 'Add LED subsystem documentation'"
   Instructor: "Description: Explain what you changed and why"
   Students: Create their own PRs with descriptive titles
   ```

### Reviewing Code (5 minutes)

**If time permits:**
```
Instructor: "Let's look at someone's PR"
Students: Navigate to GitHub.com or use VSCode PR extension
Instructor: "This is how we review each other's code"
Instructor: "You can comment, suggest changes, or approve"
```

---

## 6. Conflict Resolution Demo (15 minutes)

### Create a Conflict Scenario

**Instructor demonstration:**

1. **Set up the conflict**
   ```
   Instructor: "I'll show you what happens when two people edit the same line"
   Instructor: Creates conflict by having two students edit Robot.java line 1
   ```

2. **Resolve using VSCode**
   ```
   Instructor: "VSCode shows conflicts with these markers"
   Instructor: "Accept Current Change = keep your version"
   Instructor: "Accept Incoming Change = keep their version"  
   Instructor: "Accept Both Changes = combine them"
   Instructor: "Or edit manually to create the perfect solution"
   ```

3. **Complete the merge**
   ```
   Instructor: "After resolving, stage and commit the merge"
   Instructor: "The conflict is now resolved and code is merged"
   ```

---

## 7. Practical Exercise: Team Development Simulation (25 minutes)

### Pair Students and Assign Roles

**Instructions for pairs:**

**Student A Task (10 minutes):**
1. Create branch `feature/studentA-motor-improvements`
2. Open `src/main/java/frc/robot/subsystems/MotorTester.java`
3. Add a comment explaining what the `selectNextMotor()` method does
4. Commit and push the branch
5. Create a pull request

**Student B Task (10 minutes - simultaneously):**
1. Create branch `feature/studentB-config-updates`
2. Open `src/main/java/frc/robot/Config.java`
3. Add a comment explaining what the `RobotType` enum represents
4. Commit and push the branch
5. Create a pull request

**Collaboration Phase (10 minutes):**
1. Review each other's pull requests
2. Add at least one comment or suggestion
3. Approve the pull request
4. Merge one of the PRs

**Instructor circulates and helps during this exercise**

---

## 8. Command Line vs VSCode Discussion (10 minutes)

### When to Use Each Tool

**Show examples:**

**VSCode GUI is better for:**
- Viewing code changes side-by-side
- Resolving merge conflicts visually
- Day-to-day coding workflow
- Beginners learning Git concepts

**Command line is better for:**
- Complex Git operations
- Automation and scripting
- Some advanced features not in GUI
- When you become a Git expert

**Essential commands to remember:**
```bash
git status        # What's changed?
git log --oneline # History of commits
git stash         # Temporarily save work
git reset         # Undo things
```

---

## 9. Wrap-up and Assessment (10 minutes)

### Quick Skills Check

**Ask students to demonstrate:**
1. "Clone a repository using VSCode" *(have them clone a practice repo)*
2. "Create a branch for a new feature" *(have them create `test-branch`)*
3. "Make a change, commit, and push" *(add a comment anywhere)*
4. "Create a pull request" *(if time permits)*

### Key Takeaways Review

**Ask students:**
- "What's the difference between Git and GitHub?"
- "When should you create a new branch?"
- "How do you resolve a merge conflict?"
- "What makes a good commit message?"

### Next Steps

**Assign practice homework:**
- "Before the next workshop, practice cloning Robot2025 repository"
- "Try making a small change and creating a pull request"
- "Don't worry about breaking anything - that's what version control is for!"

---

## Troubleshooting Guide for Instructors

### Common Issues and Solutions:

**"Git is not recognized" error:**
- Git isn't installed properly
- Restart VSCode after installing Git
- Check system PATH variable

**"Authentication failed" error:**
- GitHub credentials not set up
- Need to use personal access token instead of password
- Try signing out and back in to GitHub in VSCode

**"Permission denied" error:**
- Student doesn't have access to repository
- Check repository permissions
- Use HTTPS instead of SSH for cloning

**"Merge conflict seems broken":**
- Close and reopen the file
- Use Command Palette: "Git: Merge Conflict"
- Ensure conflict markers are completely removed

**Student confused about current state:**
- Check status bar for current branch
- Use Source Control panel to see pending changes
- Run `git status` in terminal for detailed info

### Backup Plans:

**If GitHub is down:**
- Focus on local Git operations
- Use local repositories for practice
- Demonstrate concepts without remote pushing

**If VSCode Git integration fails:**
- Fall back to command line demonstrations
- Show GitHub web interface instead
- Use simplified local-only exercises

**If students are struggling:**
- Pair struggling students with successful ones
- Focus on core concepts over advanced features
- Extend workshop time if possible, or schedule follow-up
