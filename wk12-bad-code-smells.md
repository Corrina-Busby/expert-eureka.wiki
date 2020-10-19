## Progress
*11th Oct, 2020*

Finished working on a suite, for a change the Members section was easier to write scripts for, moreso the Members sections is similar to other sections, therefore a bit of copy pasting from other files made for a lighter workload.
Adding selector tags to elements is another task I have been negleting, had I talked to the dev team earlier I would have been adding the selector tags as I was putting the test scripts together weeks ago. Believing adding the tags would cause my tests not to run until I wait for them to be approved OR under some weird impression not all elements accepted ID selectors had me not wanting to add the selectors, assuming by doing so would slow progress. 
Well I could not have been more wrong thinking this was going to be a simple chore, I made a decision to add the selectors after many weeks. By doing so it appeared not only was it time consuming but very confusing. As code life would have it due to an AngularJs structure, when adding a selector to repeated code the selctor is repeated throughout, therefore all my so called unique identifiers were not unique. 

A few too many hours sunk into trying to figure this issue out to no avail. Thankfully my supervisor slash saviour explained it was an AngularJs thing. To help me move on, Josh quickly googled a solution to my unusual selector issue.

### Miro Boards
Plink software meeting - Wearing different hats, working through many user scenarios discovering what future tech to develop and areas to build and focus on.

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


 Task    | Time 
 ------- | -------
 Tipu Learning | 2hr
 Tidying up | 15hrs
 Plink stand-ups(3) | 1.5hrs 
 Supervisor Meetup | 1hrs 
 Miro Meeting | 2hrs
 Plink Meetings | 2hrs
 Auto-testing | 3
 Journal Entry | 1.5hr  
 **Total Hours** | **28 hours** 



