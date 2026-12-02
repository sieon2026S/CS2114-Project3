# Write-up: Sieon Lee

**1. What changed from the spec, and why?**
The change I noticed most as the controller owner was how "nothing to do" cases are handled. Our test plan said removing a party who isn't on the list, or undoing when nothing was added, would throw an exception. In the final code those methods just return false or null, and the controller shows a message like "Nothing to undo." Those aren't really mistakes, so the controller now only catches exceptions for truly bad input. Another change came from my own first version: my controller files were missing the `.java` extension and `TableTimeApp` had no `main()`, so the project didn't compile when we merged. The spec listed what each class should do, but not how the files fit together. For D4, I also needed a new `handleCombine` method for Combine Tables.

**2. What does "separation of concerns" mean to you after this project?**
To me it now means each part only does its own job. Working on the controller made this clear: its only job is translating. When the host types "four" or "2.5" as a size, the controller catches it before anything reaches the model. It doesn't decide who gets seated, and it doesn't draw anything. It only turns what the host typed into a model call, and the model's answer into a message.

**3. Where did keeping the model and view apart pay off?**
It made the controller much simpler. Because the view redraws itself every time the model changes, the controller never has to tell the view what to update. After seating a party, it just calls `seatAt()` and shows one message, and the waitlist and table colors update on their own. It also meant I could write the controller before the model or view were finished, because I only needed the method names from the spec.

**4. What did adding your D4 feature reveal about your design, and what would you draw differently?**
Adding `handleCombine` showed that number parsing was copied in the controller: it needed the same "is this a whole number?" check as `handleAdd`. We moved it into one method, `parseWholeNumber`, which also made it testable. While testing, we found that `handleAdd` still said sizes must be "1 to 6" after the limit became 8, because I had typed the number into the message. If I started over, I would have the controller's messages use the model's constant (`Party.MAX_SIZE`) instead of hard-coded numbers, and I would draw the parsing step as its own box in the controller from the start.

**5. Where did MVC feel like overhead, and how did you handle it?**
Every controller method follows the same pattern: read the text, call the model, catch the error, show a message. Writing that try/catch again for every button felt repetitive. We handled it by having the model throw exceptions with messages that are already readable, like "Table 5 is already taken," so the controller can show `e.getMessage()` directly instead of writing its own text for every case. Integration also felt like overhead. Since each of us built a separate layer, nobody ran the full app until the end. Next time I would connect a small version of all three layers first.

**6. How did your approach to using GenAI shift across all three projects?**
*Project 1:* My part was fairly simple, so I didn't use it for code. I mainly used it to understand new concepts and get help with the frontend.
*Project 2 (Cave-In):* The project was harder and we had little frontend experience, so I relied on it more to build the UI. I also used it to help write test classes and think of cases we needed to test.
*Project 3:* I used it to help write `HostController` and the Data and State section of our spec. Seeing my first controller fail to compile taught me that I needed to check GenAI's output in the real project, not just read it. For the final presentation and this write-up, I used it to compare our spec with the final code and to draft, then revised the text myself.
