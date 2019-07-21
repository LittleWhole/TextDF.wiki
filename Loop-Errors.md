Looping through code to fast or too many times can cause errors.

* "You're looping through code too fast." - also known as IllegalLoopSpeedException - results from your loop being faster than 10 ticks.
* "Too many loops." - also known as MultipleLoopException - results from having 2 or more loops.
* "You're repeating through code too fast." - also known as IllegalRepeatSpeedException - results from a repeat not having a wait 5 ticks inside of it.
* "Your repeat is unresponsive." - also known as RepeatOverflowException - results from a repeat NTimes repeating more than 100 times.