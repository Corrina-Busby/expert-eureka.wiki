## Creating tests
*30 Aug, 2020*

This week's task is to write up test suite for a requested registration form for a client. To start, launching the app and quickly running through the form to more easily grasp what we are about to write test cases for helps to get in the frame of mind of what the potential defects and issues I would be required to test. 

Teamed up with one of the developers we work through defining the objective of our tests and the specifications, in order to meet the  requirements of the client. After putting together a set of test cases I then executed all the tests confirming the system works as expected. Recognising a potential *improvement* to reduce clicks for the User, a JIRA ticket is written up. JIRA ticket's are how we report a bug, task, feature or improvement back to the developers to fix. Each JIRA provides information in a concise, clear instructional format for the assigned developer to understand. If the developer is unable to understand what is on the ticket the developer will drop it back to the assignee with a note to clarify the script. When a JIRA is sent back this potentially delays a release.

### Adding another tab to the testing sheet 
Identifying and prioritizing tests based on small changes while still meeting specification is the next task to tackle. To do this, working through each test suite and prioritizing higher level test cases to execute as often as needed between releases makes testing as a tester more effective at finding defects and failures. Of course, full regression testing is carried out prior to a new release.

### Automated software progress 
Last week, I completed a Selenium Webdriver and Javascript Udemy course. This week, I am working through another Udemy course on Automated Software Testing with WebdriverIO using Node.js, JavaScript, Mocha, Jenkins and BrowserStack! 

What I have gained from these courses is learning the basics of automation frameworks and design patterns. How to find, use and interact with elements and selectors. Two different syntax methods one more readable and in my opinion preferable than other. 

### Issues 
Choosing the best suited automated software tool and additions for PLINK products and for me has been a little more complex than antipated. Trialing Selenium Webdriver using Node.js and JavaScript I learned how to handle all kinds of form inputs, the syntax was familiar and not so difficult to pickup. Initially I thought this is it, this is the best automated software tool choice, however, now I am knee deep with WebdriverIO using Mocha I have found the syntax script is easier to read and the code is a lot cleaner in comparison to Selenium Webdriver.

Both automated software tools have been engaging and configuring each not so bad. My issue is wanting to use Mocha JavaScript testing script with Selenium Webdriver. Selenium Webdriver is the better, most popular, compatible with all OS(Operating Systems), all the popular most used languages and you can execute tests on all the main browsers. Mocha javaScript have three basic function calls **describe()**, **it()** and **expect()**making code readability a breeze. Both Selenium Webdriver and MochaJS appear to work well enough together, however, online reviews are suggesting I may have some issues unless configured properly. Not sure I want to walk that path of conflict just yet. Furthermore, it has been brought to my attention **JEST** automated software tool is the tool of choice for me....ugh 

On that note, I have decided to look into JEST, make my comparison and choose the best automated software framework from there. Meet with the PLINK development team to discuss my decision, opened for suggestions or debate. 

### Thoughts
It has taken 4-5 weeks learning basic test automation frameworks to advanced webdriver and webdriverIO concepts and methods with a few tips n tricks along the way. Confirming a software is something I want to make sure is the right choice, however, I do wonder other than time, would it be a nuance to change automated software tools further down the track. The learning from knowing nothing has been insightful and there are plenty of online resources and community help available. Narrowing down the many automated software tools to put under test is the challenge. 

The knowledge gained, has given me a pretty good idea of what automated software tool to lean towards.

 Task    | Time 
 ------- | -------  
 Creating Ngati Rangi Registration Form Test Suite | 2hrs
 Familiarizing with testing Registration Form | 1hr
 Plink stand-ups(3) | 1hr 
 Software Applications Class NMIT | 2hrs
 Supervisor Meeting | 1hr
 Jira Ticket | 30mins
 Updating TAH Testing Template | 2hrs
 Udemy Auto Software Testing with WebdriverIO 2020 | 2hrs
 Udemy Auto Software Testing with Puppeteer 2020 | 8hrs
 Auto Testing | 2hrs
 Login / Logout flow | 4hrs
 Evaluating Trials | 1hrs
 Journal Entry | 1hr  
 **Total Hours** | **27.5 hours** 


### Next Weeks Plan
- [ ] Finish automated software tool course on JEST for Selenium JavaScript 
- [ ] Evaluate and document 
- [ ] Compare my findings and make a choice 
- [ ] Software Application Testing class

