Suggested Reading:  
[SOLID (object-oriented design)](http://en.wikipedia.org/wiki/SOLID_(object-oriented_design))   
[PrinciplesOfOod ](http://butunclebob.com/ArticleS.UncleBob.PrinciplesOfOod)  
[Effective Java (2nd Edition)](http://www.amazon.com/Effective-Java-Edition-Joshua-Bloch/dp/0321356683/ref=sr_1_1?ie=UTF8&qid=1411129375&sr=8-1&keywords=effective+java)  
[Clean Code: A Handbook of Agile Software Craftsmanship](http://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882/ref=sr_1_1?ie=UTF8&qid=1411129335&sr=8-1&keywords=clean+code)  
[Working Effectively With Legacy Code](http://www.amazon.com/Working-Effectively-Legacy-Michael-Feathers/dp/0131177052/ref=sr_1_1?ie=UTF8&qid=1411129294&sr=8-1&keywords=working+effectively+with+legacy+code)   
[Design Patterns: Elements of Reusable Object-Oriented Software](http://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612/ref=sr_1_1?ie=UTF8&qid=1411129424&sr=8-1&keywords=design+patterns)  
[Refactoring: Improving the Design of Existing Code](http://www.amazon.com/Refactoring-Improving-Design-Existing-Code/dp/0201485672/ref=sr_1_1?ie=UTF8&qid=1411129465&sr=8-1&keywords=refactor)   



Software Agenda
- Future:  Re-establish fully functional autonomous with robo realm and hot goal capability
- Future:  Look at better event model mechanisms for solving iterative processing.  When we want to take some action we always have to account for the fact that we're going through an iterative loop.  How can we separate out timing from controlling?  
-- Plan:  Look a button event model and use it for a basis for discussions around why some of our controls don't seem to work reliably.  Could bouncing be the cause (how do we check?  maybe a press/hold display on screen that will show released to check for unexpected release events?  Radu?)?  How do we get the buttons to feel more responsive?  What other things can we do in the code to make a better event model and remove the dependencies on timing things in our code?  
- In progress:  Understand how to use the version control system (github) in order to reliably version the code  
-- Plan:  
--- Schedule training with github's educational support staff
--- Using the two laptops for the sibling and the competition bot demonstrate how code can be modified on one system and then synchronized on the other through github.  
--- Create a contrived conflict in the code and explore/demonstrate conflict resolution as a team.  Use this as an opportunity to highlight the Single Responsibility Principle.  By creating classes that have only one reason to change we decrease the likelihood of a conflict in the version control system as it becomes less likely that two authors will modify the same class at the same time.
- In progress:  Teach students how to safely and effectively refactor code without breaking it in order to provide better OO designs including readability, reuse and the creation of rich extensible libraries of classes.  
-- Plan:   
--- review introduce method, introduce parameter, introduce constant, etc.
- Future:  Demonstrate the use of TDD for creating high quality software and driving good OO design concepts including reducing the number of dependencies between classes and methods.  
-- Plan:  
--- As soon as the new eclipse based platform and new API become available I hope to introduce JUnit to further demonstrate safe refactoring techniques using TDD.  
--- Get some of the legacy code under test, particularly areas that may be problematic  
--- Review and refactor the button code which was developed using TDD.  Discuss some of the design concepts that were driven by TDD such as passing time values as method parameters to allow for better testing.  This eliminated the coupling with the system time.  The architecture of the button listener needs improving - you can't get from the handler to what button activates it easily.    
- Future:  Demonstrate the capabilities (value and accuracy) of various sensors including acoustic range finders, infrared range finders, break beam sensors, etc.  
-- Plan:  
--- Construct a test board with cRIO and various sensors  
--- Have students code sample programs with reusable classes using good OO design  
--- Interact with the smart dashboard where appropriate, in particular it would be highly desirable to be able to set a value from the dashboard in real time to fine tune settings.  Considerations:  range checking on inputs.  