# Write-up: Charlie Horgan

**1. What changed from the spec, and why?**
Most changes came from writing the controller. Our model methods originally returned void, but the controller needed to say who was seated or removed. So seatAt and addParty now return the Party, and removeParty returns a boolean. We split the code into model, view and controller packages because Java can't import from the default package. In D4, handleCombine started taking raw text, like handleAdd, so the view never parses input.

**2. What does "separation of concerns" mean to you?**
The model changes when the rules change, and the view changes when the screen does.

**3. Where did keeping the model and view apart pay off?**
All 72 tests run with no window. Combine Tables only added reads to the view. The wait-time display just formats a number from getEstimatedWait, so fixing the estimate won't touch the view.

**4. What did your D4 feature reveal, and what would you redo?**
Adding XLARGE meant editing four places in Waitlist, and it broke three tests that used 7 as their "too big" size. Next time we'd store the queues in an EnumMap, build the table buttons from getTables() instead of a hard-coded 8, and give Restaurant a TimeSource for testable wait times.

**5. Where did MVC feel like overhead?**
The controller mostly passes clicks to the model, and the window and controller need a two-step setup. We kept the controller thin and moved parsing into a static parseWholeNumber method so it could be tested without a window.

**6. How did your GenAI use shift?**
In Project 3, we started by using it for rubric feedback in D1, then had it draft sections in D2 and write code in D3. In D4 we used it to check our work by breaking the code on purpose to confirm the tests caught it. I used it to help write TableTest and SizeGroupTest, and to draft a wait-time display for the window that didn't make it into the final build.
