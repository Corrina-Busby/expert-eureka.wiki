## Stand-ups
*23rd Aug, 2020*

In meeting with the PLINK dev team with the suggestion of looking into JEST with Puppeteer automation software tool, turns out, JEST is currently in use on the backend with one of PLINK's React.js applications. My supervisor Josh then runs me through the ins and outs of how PLINK are using the JEST testing framework to help me get started with covering the basics of jest testing, like using the describe blocks and the keywords *it* and *expect*. Then moving into snapshots, snapshots are a key feature for front-end testing for verifying the integrity of objects on an application. We also had a look at Jest's built-in coverage reports, not entirely sure what this means just yet but, say I only test 90% of my code, then bugs in the other 10% will be discovered only in production. I could be wrong with that conclusion, no biggy, this weekend time will be put aside to kick off a Jest project gaining a better feel for potentially a Jest testing software implementation. 

After a thorough walkthrough with dev.Josh I came away with a better understanding of JEST software testing. It was definitely a better learning experience than following an online tutorial.
 
### Seminar & Plink Dev Meeting
This week all students doing project attended a mandatory meeting to present to others what our ideas for project are. These presentations gave everyone insight into what they were preparing and their goals for this semester. The project coordinator Lars explained NMIT's role with project students and expectations. 
Catching up with fellow classmates and dicussing what their intentions are for their projects was insightful and interesting. Knowing what other people's project entailed helps with gauging where I am at. 

Following class I had a Plink meeting discussing what my intentions are for the week and what I have done to date. 

### Jest is Pretty Simple to Setup
Jest is a great alternative to Selenium Webdriver and WebdriverIO, with Google's Puppeteer + Headless Chrome. 
Better yet, Udemy has an Automated Software Testing with Puppeteer course using Jest to get me started. 

Installing Jest is as simple as typing **npm install --save-dev jest**. 

I learned, Headless chrome is when the tests are run without booting up a browser, therefore, the tests are super fast and yet still reliable. In my opinion, tests executed in parallel not sequentially, and runs the slowest tests first to ensure all cores are utilized + headless is in my opinion preferable.

Taking a brief look into snapshot testing for visual regression is something I want to utilize. This is when a snapshot of a page is taken, then on each test run a snapshot will be taken and I can compare it later to check for any UI changes. Hmmm maybe it will fail the test if the comparison between the test image is different to the test image, something to look into.

So far JEST is looking like the bread winner - the syntax is not quite like WebdriverIO but close enough, Visual Regression testing is a nice feature, moreso, Jest being the lucky last trial, the other two frameworks have built in top of the technical learning. This has made Jest a breeze to play with. 

### Compare my findings and make a choice 
**Selenium Webdriver:** is great! Selenium is my first introduction to a software testing tool, selected because the Google rankings rated Selenium as one of the top most used automated software tools. The Selenium Udemy course taught me the foundation on Software Automation, most of my learnings from this course have been carried through to the two other frameworks. The biggest take home would have to be the thorough teaching on the *8 Selectors*, a selector is required to perform test actions like clicking a button. Also available is the Selenium IDE pluggin, this records and plays back a users interactions with the browser and can create a script to use with automated testing. 

However, the syntax Selenium use was a little complex to get my head around. Using keywords *findElement* and *sendKeys* to structure a test in comparison to Jest + Puppeteer's keywords *it* and *expect*. I think by just looking at those two key words the later become a lot more understandable and importantly readable. 

**WebdriverIO:** is even better! WebdriverIO + Mocha Chai basics show me how to use **_Page Objects Model_** and Visual Regression testing (snapshots) with **Percy**. The describe blocks and the keywords *it* and *expect* are also featured with WebdriverIO this is when I discovered I want to use this syntax, the problem being I was unsure which is best for PLINK products or can I use Selenium Webdriver with a library on top to give me a more readble code. 

That was then, since talking with Jeremy(PLINK-CEO), Josh(PLINK-Dev.Supervisor) and Ali(NMIT- IT.Tutor) I ended up looking into JEST + Puppeteer, my third and final framework to put under test.

 Task    | Time 
 ------- | -------  
 Seminar | 2hrs
 Plink stand-ups(3) | 1hr 
 Software Applications Class NMIT | 2hrs
 Supervisor Meeting | 1hr
 Jira Ticket | 30mins
 Specific Testing | 30mins
 Jenkins, Bitbucket, Browserstack | 4hrs
 Auto-testing tool Research | 1.5hr
 ISTQB Certified Tester Foundation Lvl Syllabus | 1hrs
 Udemy Auto Software Testing with WebdriverIO 2020 | 14hrs
 Evaluating Trials | 2hrs
 Journal Entry | 1hr  
 **Total Hours** | **30.5 hours** 

### This Weeks Plan
- [X] Get project environment setup
- [X] Regression Testing  
- [X] Update the TAH-testing Excel template 
- [X] Software Application Testing class
- [X] Meet with dev team(stand-up)
- [X] Prj701 compulsory meeting

### Last Weeks Plan
- [X] Finish automated software tool course on WebdriverIO
- [X] Research JEST for Selenium JavaScript
- [X] Evaluate and document 
- [X] Compare my findings and make a choice 
- [X] Software Application Testing class


