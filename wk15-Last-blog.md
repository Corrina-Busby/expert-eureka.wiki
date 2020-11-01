## Time to deploy
*01st Nov, 2020*

Everything is not yet ready for the e2e tests application to run successfully on the Pipeline. There are a few configurations to work through, the setting up of a replica testing environment for the Jest-Puppeteer testing app to run on is not quite ready. When this environment is ready to go all I will need to do is have my test suites successfully passing in headless mode, and because I am using Git in my project I only need to use the git commands to deploy the TAH test repo up to bitbucket pipeline. After a pull request has been approved from the supervisor I can merge to master. When this pushes up I will check the results of the push, check whether it has passed or failed. Work on the fixing any issues, if there are no problems then success.
To add TAH test code to bitbucket use the git commands:
* git add .
* git commit -m "I am ready to go"
* git push

My project will only maintain a few test suites to start, this means the project on bitbucket will be relatively small and should not be a problem to run. 
And if that works then that would ring success! But, we will not know the outcome for a few days yet.