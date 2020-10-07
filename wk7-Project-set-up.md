## Jest + Puppeteer 
*6th Sep, 2020*

JEST is the overall winner, why?
* Jest uses the describe block the syntax I like moreso, writing in a readable language. Selenium is more for a technical developer this is fine for my understanding, however, if I am to show a non-technical team member how to write a script it will be easier with the following syntax:
    * **_describe_**, 'E2E test - login'
    * **_it_**, 'Should Not Login in with invalid credentials'
    * **_expect_**, 'Error message'
* Jest is compatible with PLINK applications
* A developer is currently using Jest for Unit testing with a React application 
* Easy to install with **npm** command
* Visual Regression - snapshot testing
* Jest - coverage: a nicely generated report to show how effective tests cases are

### Setting up my environment 

> This week! Inevitable brain explosions, the joys of learning. 
 
> Thankfully I have a patient mentor, setting a project up in a real life work environment is very different to what I thought.

I initially believed creating a git repo on Github and simply typing **npm install Jest**, followed by any additional requirements to my *package.jsn* would be all I needed to start writing test scripts. 

To get up and running a Bitbucket account issued, followed by a one on one guide through the developemnt flow. Bitbucket complements and manages our git repostories, we can also collaborate on code. In other words, Bitbucket is a private Github for work places. Even though I am a little familliar with github having someone guide me through bitbucket environment, creating a repo and adding specific files to my project is required.

Finishing the day, my project is ready to go with 3 online courses under my belt and an eagerness to start creating tests. 

However, during my Software aplication courses the tests are executed in a controlled environment meaning the example test sites were specifically created for teaching. A little bit different to the application in real life. There are **8 Selectors** used identifying a users actions on a webpage to interact with. Ideally, an element with an Id is best, as an Id should always be unique. 

The issue is sometimes and not uncommon finding an element with no Id or at time's no Class or finding the Class or Css selector share the same name as another element on the page was a little bewildering at first. The unavailable Id selector was a biggy for me, creating a test by simply using a unique identifier would have been a nice quick start for my first test suite. 
It is not the end of the world because you can use one of the 8 selectors to create a test like: 
* Class 
* Name 
* CSS 
* Link Text 
* Partial link text 
* XPath
* Id

After learning how to interact with a few of the other selectors, my first test logging into the application is successful however, logging out was an issue. Hours later I managed to click on the logout from the dropdown by threading my way up the page until the test passed. Not an ideal looking piece of code but it worked. 

### Stand-up
The following morning during Plink Software stand-up, offloading my progress and issues. The dev team's solution is to start adding an Id selector to the code being that this is not a difficult ask or task. Secondly, giving me access to the application to add the required selectors to the code to make this easier for me and future testers. This is an absolute great idea, I am then taken through the process of how this is done. Once again my brain is back into learning and trying to understand the work flow.

Having now a Plink application to add selector tags too requires having a different url. The tests are currently using lets say user@password.com/login url for a username and password login and face@book.com/login url for a Facebook login. To test the added Id selector, checking that it works is tested through add@selector.com/login url if this works I will git push the code change, assign my supervisor to look at the change who will approve the change or not. Until then the permanant change to the code is not made until the supervisor has approved and merged with the master copy. If the code change is approved I can then ideally run the tests on either user@password.com/login and face@book.com/login. 

 Task    | Time 
 ------- | -------
 Architecture Folder Structure | 2hr
 Creating tests | 12hrs
 Plink stand-ups(3) | 1.5hr 
 Supervisor Meetup: Setting Up Project | 3hr
 Git Learning | 1hr
 Jira Ticket | 30mins 
 Trouble Shooting url | 5hrs
 General Tidy | 1hr
 Journal Entry | 1hr  
 **Total Hours** | **27 hours** 


### Next Weeks Plan
- [X] Get Project Environment Setup
- [X] Creating some Test Suites
- [X] Meet with dev Team(stand-up)
- [X] Software Application Testing class

### Last Weeks Plan
- [X] Get project environment setup
- [X] Regression Testing  
- [X] Update the TAH-testing Excel template 
- [X] Software Application Testing class
- [X] Meet with dev team(stand-up)
- [X] Prj701 compulsory meeting