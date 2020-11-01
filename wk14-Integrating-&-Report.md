## This week

*18th Oct, 2020*

The following will discuss how the last 2 weeks have spanned out and what I am currently working on. 

### Report Writing
Time management is a something that requires work! The constant effort to keep on top of the list of things to do, yet left feeling behind on all tasks is somewhat edgy and overwhelming. 
Learning how to find a flow with report structure has been a bit of a thinker. The project co-ordinator Lars has given the class resources to reflect off and some really good tips for report writing. The Library help has been great and definitely worth the time if help with academic writing is required. The library helper does not read your report or grade your writing in anyway or form, they offer help with APA referencing, paraphasing and sentence leaders. However, writing the report is proving to be a struggle.

### Meetings
Morning stand-ups with Plink are invaluable and have helped me progress throughout my workplacement experience. It is not uncommon for me start Stand-up with all my struggles with automated testing, only for the dev team to take the edge off an issue at hand with a few solutions not thought of by me or the supervisor an I will peer-code through a stopper encountered.

### Tests Pass and Fail
For e2e tests to run on the Pipeline and run against Plink applications, there are a few enviroments all test suites are required to successfully pass. The tests must pass in:
* non-headless mode - It is standard to start in non-headless mode when creating and debugging test cases
* headless mode - is the next step, to run the test suites without the browser 
* On the pipeline - to run tests on the pipeline the tests suites MUST pass in headless mode

**Non-headless mode:**

* run test-suite 1 singularly = pass
* run test suite 2 singularly = pass
* run test suite 3 singularly = pass
* run both test suite 1 & 2 parallel = fail
* re-run without any changes = different testcases fail within the test suites
* get both test suites 1 & 2 passing = pass
* run the 3rd test suite with the successfully passing 1 & 2 test suites = fail
* get all 3 test suites running parallel successfully

**Headless mode:**

* run successful passing non-headless test suites 1 & 2 in Headless mode = fail
* get test suites 1 & 2 successfully passing in Headless mode = pass
* add the 3rd test suite = fail

and so on and so on .... it would appear hacky and flaky. However, this scenario is the current battle.

**Pipeline**

When the test suites are running headless and parallel they are pushed up to the pipeline where they will be used live against Plink Te-Ao-hunga application. However! the software has different ideas. As you may have guessed the test-suites would fail on the Pipeline. This is a configuration adjustment, the Senior Dev is currently working on the environment and recreating a virtual testing application, a few authentication and security tasks for e2e tests to run on the pipeline. 

### Thoughts
Coming closer to the end of Project has been an awesome learning experience, the Plink software crew are all friendly, approachable, supportive, encouraging and I have learned a lot from my time in a real work life situation. As for the degree, it will be great to get through the next few weeks lol. 

### TODO
- [] Report to write
- [] Blogs to dropbox 
- [] Tests to successfully pass
- [] Immplement snapshot-images for testing 
- [] Regression testing 

