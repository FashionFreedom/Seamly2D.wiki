Welcome to the Seamly2D wiki!

Create a Pull Request:
1. Read our Contributing.md file from the main repo. Do not make your pull request using your own repo, make a branch in the Seamly2D repo. Follow the naming convention for pull requests.
[CONTRIBUTING.md](https://github.com/FashionFreedom/Seamly2D/blob/develop/CONTRIBUTING.md) 
2. Checkout the develop branch on your local machine. Create a new branch using the naming convention. Make changes to your new branch. Test your code build in Qt. If no build errors, run the app in Qt and exercise your code. If all ok, then push your branch to the Seamly2D build. Select your new branch in the Seamly2D git repo, and select the button to **Create a Pull Request**

Process a Pull Request:
1. Review process of pull request:
* Check if the pull request passed automated testing. 
* * The green check mark appears next to pull requests that passed and ready.
* * The red x shows it failed
* * * Click on the pull request, open the link to the build that failed. Read the error msg, determine why the build failed.
* * * Trigger a new build:
* * * * In 'command line options' under the pull request
* * * * Clone the pull request branch using the github fields 
* * * * Change to the pull request branch with 'git branch'
* * * * 
* Review the source code changes using github. Make comments in the code for the programmer to answer them. The programmer should answer the comments. The programmer can push additional commits to their pull request branch, and the test process will run again, and the test 
* Download the pull request and build in Qt5.9, check for build errors. Run the application locally on your computer, and test if the fix was actually fixed.


2. 



Build info:
Create a Windows build

