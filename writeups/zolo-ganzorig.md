Write-up: Zolo
1. What changed from the spec, and why?
Most of the model's method signatures changed. In the spec, addParty, seatAt and removeParty returned void. But the controller needed to know who was seated or removed so it could show a message. So addParty and seatAt now return the Party, and removeParty returns a boolean. "Nothing to do" cases also changed. The test plan said removing a party who isn't on the list would throw an exception, but now it just returns false. I kept exceptions for real rule violations and wrote their messages so they read well, like "Table 5 is already taken." That way the controller can show e.getMessage() directly. In D4, the party size limit went from 6 to 8. That meant adding an XLARGE size group to Waitlist, and my wait-time feature added getEstimatedWait to Restaurant.
2. What does "separation of concerns" mean to you after this project?
To me it means the model is the only place where the rules of the restaurant live. It decides who can be seated, where, and in what order. It has no idea whether a window exists. If a rule changes, only the model should change. If a rule ends up in the controller or the view, it's in the wrong place.
3. Where did keeping the model and view apart pay off?
It let me test everything without a window. All 72 tests run on the model directly, so I could check seating and waitlist order without clicking through the GUI. My wait-time feature also only needed one method in the model. The view just formats the number that getEstimatedWait returns. So if the estimate changes, the view doesn't have to.
4. What did adding your D4 feature reveal about your design, and what would you draw differently?
The wait-time estimate showed that the model was tied to the real clock. Because it read the current time directly, a test would have to actually wait for time to pass. So the tests for the estimate were weak, and the estimate still isn't as accurate as it should be. The party-size change showed a second problem. Waitlist had a separate field for each size-group queue, so adding XLARGE meant editing four places. It also broke three tests that used 7 as their "too big" size. If I started over, I would store the queues in an EnumMap keyed by size group, use Party.MAX_SIZE everywhere instead of typing numbers, and give Restaurant a TimeSource so a test can control the time.
5. Where did MVC feel like overhead, and how did you handle it?
For the model, the overhead was not knowing who would use my methods or how. I wrote the methods to match the spec, but the controller needed return values the spec didn't have, so I changed signatures during integration. We also didn't run all three layers together until the end, and that's when the project failed to compile and we had to split it into packages. Next time I would connect a small version of the model, view and controller early, so changes like the return types show up sooner.
6. How did your approach to using GenAI shift across all three projects?
Project 1: Used AI for aspects I had no knowledge of
Project 2: Relied on AI more as the project was more complicated
Project 3: Utilized AI to create me test cases

