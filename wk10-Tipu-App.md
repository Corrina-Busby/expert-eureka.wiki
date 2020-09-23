### Software testing 
Working on automating the Benefits section this week. For some relief, many of the test scripts are similar to the Events section. All throughout there has been issues with either login, selector issues, exporting, architecture, naming, intergration, commits, you name it I no doubt smacked into it. Fortuanately for me I have two patient and knowledgeble mentors. At times I have spent too many hours trying to solve a problem due to overthinking or doing things the hard way, come the following day I will walk into mahi, sit down give one more bash before asking one of the devs for any suggestions. Most of the time a dev will help resolve a problem I am stuck on within 10-20mins or take me over the basics giving me enough information to carry on with my work. 

Latest issue, adding selectors to Te Ao Hunga application after holding off this task for 2-3 weeks. Setting up access to Te Ao Hunga, bitbucket and walking me through the devops process was at the time more complex than anticipated. Once set-up, adding to the code is not so difficult. For me to perform an automated action it is neccessary to use one of the 8 selectors preferably the ID selector, the ID is unique, in my opinion the best one to use. Currently, the issue for a non-technical tester writing tests are the lack of ID selectors within the elements. Many selectors implemented in the test code suites are lengthy, unsightly and unreadible. To solve this issue, I will add an ID selector followed by 1 or 2 word identifier thus, making the code pages less noisy and more readible. 

During my training we added an ID selector to the code, followed, by a 'pull request' which when approved will be added to the test code an automated tester will write test scripts for. During training, exchanging a css selector for an ID selector is simply ID=submit for clicking a submit button. However, a lot of code is repeated for example there can be 4 date fields the only difference is the value i.e. start-date, end-date and birth-date otherwise, the same code. My issue is when I add an ID selector the ID replicated throughout all the date field elements rendering them not unique. The test will always match and use the first selector on the page failing the test everytime. After spending significant time on trying to work round it, dev.Josh help resolve the issue. The test code is Angular.js therefore, to add an ID to the elements required a slight different angle for repeated or re-used code. 

The code difference: ID=submit to ng-attr-id={{col.col}} - never occured to me adding an ID to Angularjs the syntax would be this different. Thanks to Josh, I can now carry on with adding the ID selectors to the elements.

### Progress
Still feeling abit rushed and time is running out, I have quite a bit to work through and there are many actions I have yet to learn how to perform. For now it is best I work through some of the easier tests to get them out of the way and become more intuitive with the practice of writing scripts before I tackle the more complex tests for example, exporting, hover, attachments tests and working through the geneology whakapapa tree. 

### Stand-up
Daily we have a meeting about 10-11am and we say what we have done and what we plan to do. Generally speaking the plan for the day almost always is never completed. To my realisation, either biting off more than I can chew or unforseen bumps in the process. Best to not put a time limit on tasks to keep any stresses at bay. 

## Next Weeks Plan
- [ ] Finish writing up test scripts for Benefits section
- [ ] Regression Testing  
- [ ] Work through the Tipu App tests 
- [ ] Give Tipu app and Portal a good going over
- [ ] Meet with dev team(stand-up)
- [ ] Prj701 compulsory meeting

## Last Weeks Plan
- [X] Finish writing up test scripts for Events section
- [X] Start adding selectors to Te Ao Hunga code
- [X] Meetings with mahi 
- [ ] Exporting documents for test 
- [X] Regression testing and writing up any Jiras





