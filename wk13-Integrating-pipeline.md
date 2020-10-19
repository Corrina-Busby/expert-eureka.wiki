## Integration
*18th Oct, 2020*

Apart of this weeks task is to get existing tests all running in headless mode, parrallely.
Chrome has a testing browser named Chromium, Chromium opens up and you can view your automatically run test scripts. Chromium allows the tester to view the test script in the browser, this is great for debugging. However, when running test scripts the test cases all need to be run in headless mode. Headless mode is when Chromium browser is not spun up and the test scripts run without the tester being able to view them. Running in headless mode the test cases are executed very fast.
### Issues
Executing a single test suite NOT in headless Chromium browser(meaning the browser will open), a test suite will pass successfully without any issues. However, run the same passing test suite in headless mode the test suite will have test cases failing. Re-running the test suite only throws up more uncertainty the test suite fails but with different test cases failing. If you are fortunate the test suite may just randomly pass for no particular reason. You would think that the same test suite that passes in Chromium browser should pass in headless chromium. Furthermore! after many hours of trying out different methods to get the test suite to pass in headless chromium. The project is pushed up to bitbucket, you guess it! the test suite that passes in Chromium browser and headless Chromium with fail on the pipeline on bitbucket.

For the tests to beable to go live on the application under test, the tests need to initially pass. However, as the day morphs into 4 days it has surfaced, test scripts written by myself are not all as tightly coded as one would have thought. Re-visiting code has been interesting, there are a few tests that have been removed and I can view the learning curve from when the project build commenced.

On the flip side, there have been some testing times this week trouble shooting failed scripts, all the different variables tried and tested, re-writing test scripts and trying to get many in this case three test suites to run parallely and pass consequetively without fail.

### Meetings
First meeting led by Project co-ordinator Lars touched on what to expect in the coming weeks. Highlighting, report writing which makes up 50% of the paper. Poster evening is coming up, we are required to turn up early and only put on your poster what we feel comfortable talking about. Every project student then did an informal presentation of there projects. 

Following Prj701 meeting, 6 of us had a group meeting with our NMIT supervisor orchestrated by Ali, Ali is concerned about our report writing and wants to make sure we have started. Ali suggested some ideas for content for our report, reminding us we are required to have between 10-15k words. Then covered formating/writing tips.

This week we have come back from break with the feeling of pressure from all angles of life. This week has started of a bit suffocating and time is running short. 

This week I will keep with working on existing tests to pass on bitbucket pipeline and spend a day on report writing.









