### Software testing 
*27th Sept, 2020*

Working on automating the Benefits section this week. For some relief, many of the test scripts are similar to the Events section. All throughout there have been issues with login, selector issues, exporting, architecture, naming standards, intergration, commits, you name it I no doubt smacked into it. Fortunately for me I have two patient and knowledgeble mentors who offer to be my bounce board when in need. 

For instances, spending many hours to solve a problem due to overthinking or doing things the hard way. Come the following day before giving the issue one more bash I ask one of the devs for any suggestions. Most of the time a dev will help resolve a problem I am stuck on within 10-20mins or take me over the basics giving me enough information to carry on with my work. Working in a team is invaluable allowing me to witness how other devs go about tackling an issue and opening me up to other possibilities I had not thought of.   

### Latest Issue 

There are 8 selectors the most preferable the ID selector, the ID is unique, readible in comparison to the other selectors and in my opinion the best one to use. The issue for tester writing tests are the lack of ID selectors within the elements. Many selectors implemented in the test code suites are lengthy, unsightly and unreadible. To solve this issue, adding an ID selector followed by 1 or 2 word identifier makes the code pages less noisy and more readible for the user to work with when neccessary. 

### Adding Selectors to Te Ao Hunga Application

Setting up access to Te Ao Hunga, bitbucket and walking me through the devops process was at the time more complex than anticipated. Once set-up, adding to the code is not so difficult.

During my training we added an ID selector to the code, followed, by a pull request. When the pull request has been approved the changes on the aplication will be added to the test code. In future an automated tester can write cleaner test scripts without having search out lengthier selectors. 

Exchanging a css/xpath selector for an ID selector is simply adding ID=<name> to the element. However, a lot of code is repeated for example there can be 3 date fields the only difference is the value i.e. start-date, end-date and birth-date, the same code is re-used. Adding an ID selector replicated throughout all repeated date field elements rendering them not unique, failing the test everytime. The test will always match and use the first selector on the page. After spending significant time on how to work round this issue, dev.Josh help resolve the issue. The test code is Angular.js therefore, to add an ID to the elements required a slight different angle for repeated or re-used code. 

The code difference: ID=submit if code is repeated use: ng-attr-id={{col.col}} - never occured to me adding an ID to Angular.js the syntax would be this different. Thanks to Josh, I can now carry on with adding the ID selectors to the elements.

### Progress
Events and Benefits sections have mostly all there test suites completed, now working on the Members landing page. For now it is best to work through some of the easier tests to get them out of the way and become more intuitive with the practice of writing scripts before I tackle the more complex tests for example, exporting, hover, attachments tests and working through the geneology whakapapa tree. Each section has learning obstacles, even though Members, Events and the Benefits sections are similar. Methods will execute nicely in one section and not so in another. For instance, using the same syntax for a click button from one page on another fails for no logical reason.

### Stand-up
Daily we have a meeting about 10-11am and we say what we have done and what we plan to do. Generally speaking my proposed plan for the day is almost always never completed. Best to not put a short time frame on tasks when there are many variables to consider. 

 Task    | Time 
 ------- | -------
 Eliminating Bad Code Smells | 4hr
 Working on Test Suites | 16hrs
 Plink stand-ups(3) | 1.5hr 
 Supervisor Meetup | 2hr
 Plink Meetings | 3hr
 Journal Entry | 1.5hr  
 **Total Hours** | **28 hours** 

### This Weeks Plan
- [ ] Finish writing up test scripts for Benefits section
- [ ] Regression Testing  
- [ ] Work through the Tipu App tests 
- [ ] Give Tipu app and Portal a good going over
- [ ] Meet with dev team(stand-up)
- [ ] Prj701 compulsory meeting

### Last Weeks Plan
- [X] Finish writing up test scripts for Events section
- [X] Start adding selectors to Te Ao Hunga code
- [X] Meetings with mahi 
- [ ] Exporting documents for test 
- [X] Regression testing and writing up any Jiras





