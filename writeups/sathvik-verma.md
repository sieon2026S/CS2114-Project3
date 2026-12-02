# Write-up: Sathvik Verma

**1. What changed from the specification, and why?**
The biggest change was in the return types. In the specification, methods such as addParty, seatAt, etc. returned void, but with the addition of messages (which the controller required to identify who was seated or not), we now have these methods return Party or a Boolean. When we added parties of 7-8, we also increased our size-group queues from 3 to 4. We also split the code into three packages: model, view, and controller, because the project did not compile on integration without real packages.

**2. How do you define "separation of concerns" in relation to this project?**
As it relates to this project it means every piece of the code only does its specific task. In our case, the model only has the business rules, the view only draws to the GUI, and the controller connects the two. The easiest way I can validate that separation was achieved is if I can perform unit testing on a class without opening the GUI.

**3. Where did decoupling the model from the view help?**
Mostly in the D4 feature. The view was barely changed when adding the feature Combine Tables. The view only had to be modified slightly to label the tables if isJoined() was true. The code for Zolo's wait-time also didn't affect the view. It was possible to build TableTimeWindow even when the model wasn't completed because we had already decided the names of the methods to implement.

**4. What did adding the D4 feature tell you about your design, and what would you draw differently?**
The wait list used a specific field for each queue, along with a toggle, which implied that adding a new group of queues (such as those with 7-8 people) would have required editing four different places. In hindsight I'd use a mapping from the size group to the respective queue, as adding a new group would have only required one line. Some tests used the number "7" as an invalid value and they all failed at the moment it became valid — this would be resolved simply by using a constant.

**5. Where did MVC feel like an overhead and what did you do to manage it?**
It got frustrating wiring everything up: the window needed a controller and vice versa, so in the TableTimeApp I created a setController() method. Each new input would also mean making changes at all three levels. Number parsing started to be repeated so I made a method to parse the whole number. At first, it all felt like a lot for a small app, but it made changes easier by the time D4.

**6. How did your approach to using GenAI shift across all three projects?**

Project 1: we used it to have an idea of what we were doing and we started heavily in order to help all around here and there.

Project 2 (Cave-In): mostly we use it to outline specification parts of the project such as our class design and diagram, and then we looked at our outline to compare with the rubric.

Project 3: I utilized this tool way more; I wrote tests using our Test Plan, checked if we had any errors when compiling all code from teammates and cross-referenced with the rubric. Example: when I gave the Exceeds rubric to it and asked it to "make sure we're hitting all those bullets" it found three gaps for us, e.g. testing for mixing enqueue and dequeue.
