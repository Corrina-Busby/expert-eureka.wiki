## Smelly code?
Finishing a few test suites I push them up and start on a related task - adding selector tages to elements. Thinking this was going to be a simple chore I could not have been more wrong.

### Duplicated Code
The sin of programming I had repeated myself all over the place, the code was a bit of a mess, some of the code had been written differently with the same outcome. Many files maintained the same code methods.
Since then I have extracted common code and placed into separate file/module.

> Don't repeat myself

### Not the best Method Names
I had super long method names, method names that did not convey anything useful to other developers reading. Naming the test script *tenant* and the related test page *iwi* in hindsight they should have reflect each other. With bad method names it took me twice as long to understand the code.

### Comments
Helpful comments to a point. Some of the files had too many comments this is also a result of bad naming.
Too many comments made for unnecessary noise in the code and difficult to read what was actual code.
Adding the selectors the origin task significantly reduces noisy code making for better readability.

> Write self-documenting test scripts
> Less commenting 

Removing the comments and placing in better naming of functions helped make the code less cringy to read

### Thoughts
After spending hours throughout the week tidying up the code it will be my responsibilty to fight bad code to improve the quality of my coding.






