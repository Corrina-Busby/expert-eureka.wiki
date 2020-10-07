## Meetings
*13th Sept, 2020*

This week stand up, we discuss a redirection issue I'm having. To test a new selector not yet added to the master code I run test suites with url localhost://8080  the issue is when loggin in I land on whata://url. Testing the newly implemented selector(tag), added to the code for simpler test script writing staying on localhost://8080 is required. 
Listening to the rest of the Plink team gives me insight to how Plink Software workflows.

### Working with the devs
To address my issue, I tried many different scenarios and logins. I have 3 differnt types of logins and 4 different urls to mix n match to no avail.
The beauty of this issue is that there was no issue last week.
Dev.Jeremy noted that I was getting booted back to whata://url after login.
Some steps we took: 
* placed a redirection address on the login 
* checked if I had accidently changed code
* cleared my cache
* check for Chromium updates
* disable cookies 

It appears Chromium could be the issue, when disabling cookies, it enables on login. 
For now, it has been decided this issue does not stop me from writing tests. Adding Id tags to elements makes writing tests easier to read. I am eager to write tests, therefore, it is suggested we deal with this later. 

> Knowing we tried is great, knowing when to stop and work on something more productive is better. 

### Git education
Dev.Jeremy took me through a git refresher on some of the most commonly used Git commands that can be helpful:
* git stash
* git stash list
* git stash pop
* git diff 

No doubt there were some others :rocket:

### Class
In Software Application Testing class, we are learning about the importance of documentation and how we may be fronted with what tools a business maybe using to document test cases.

Currently at Plink Software the devops use Jira, developed by Atlassian to organize, and track our work. As for myself I use Jira Software to raise issues/bugs, tasks, or features for the dev team to fix the bugs, address tasks so they can deploy releases confidently. 

If the devs have added a new feature or change to the code, a ticket is assigned to my project board, in otherwords a "To do" list. From there I will run the test and state whether the test has passed, if the test has an issue I re-assign the test back to a developer who will follwing specific intructions written by me to reproduce the bug and when fix the ticket will be reassigned back to me for testing. Jira software is set up to notify me via text and email when I am assigned a Jira ticket.
I can also track everyone elses work items, giving everyone transparency of Plink workflow.

In class tutor Ali introduces Azure devops, discovering this is very simillar to what Plink uses. I am asked to give a live demostration walking the class through how I would use Azure devop's. At first, I was alittle apprehensive and went a bit fast for the students to absorb anything I was showing them. The tutor asked me to slow down a lot, from there the demo went well.

On top of utilizing Jira, I maintain all my tests on an Excel spreadsheet. Every Sprint, a copy of the master test sheet is named accordingly. We have this system if this Sprint or release has a new feature the numbering system will go from 1.2.2 to 1.3.2 the middle number changes and if its all about bugs and fixes then 1.2.2 becomes 1.2.3 and so on.
Keeping Jira and Excel connected, Jira tickets are linked to the test and all can be found on the main page.

In class we look into designing our own testing spread sheet. The tutor has provided a vague example template to get us started.

 Task    | Time 
 ------- | -------
 Re-doing Folder Structure | 2hr
 Creating tests / Adding Tags | 12hrs
 Plink stand-ups(3) | 1.5hr 
 Supervisor Meeting | 1hr
 Git Learning | 30mins
 Software Application Testing class | 2hr
 NMIT Supervisor | 1hr
 Chromium Trouble Shooting with Dev | 2hrs
 Chromium Trouble Shooting on my own | 3hrs
 General Tidy | 2hr
 Journal Entry | 1.5hr  
 **Total Hours** | **28 hours** 


### Last Weeks Plan
- [X] Get project environment setup
- [X] Start creating some tests
- [X] Meet with dev team(stand-up)
- [ ] Software Application Testing class - *did not go tooo busy*

### This Weeks Plan
- [X] Folder Structure - again
- [X] Create more Tests
- [X] Meet with dev team(stand-up)
- [X] Software Application Testing class




