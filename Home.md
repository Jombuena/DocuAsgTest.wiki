Testing and BranchGit

TESTING
For testing we are going to deploy in Docker, this Docker it’s only for local testing. In Pre and production we have real instances of the Data Base.

To convert a user story into a unity test.
For example, handling what we were doing those past days, we can see that the app must do an automatic adjustment, we have the explanation in the functional document, and then we can see in the technical details we can find some scenarios described by the user that tells us what that functionality must do for the task to be completed, (on a demand, if the user do any action then an event occurs).
This same functionality is going to be transmitted to the specific use-case. Here in Capgemini we use the Cobigen tool, which helps us to generate the component structure and every services user case. If it’s not going to be very complex you can store all in the global implementation. 
A use case X will do its own functionality, so for testing we are going to call the X service and check that the data is correct over our testing data base. 
Into the testing database we have some scripts with testing inserts, this way we can handle the testing data and execute it waiting the program to behave the same way like the user case description, or at least the app performs as we expected. Essentially we transcribe the user case into code.
USE CASE EXAMPLE
As a <kind of user>, I want <some goal> so that <some reason>
A new user, which I want to log in so that he can navigate through the site.
Here we use two separate databases:
H2 for testing and Postgre for the production.
-	H2  =  You insert the definition of the table that you need, and in your instance you will see that the data base definition is up and online. Then test the code you want to check, this procedure is one for each execution.
-	Postgre = You are going to use this no matter what for the development. Inasmuch we are going to use this you have to create properly your database scripts. This is not good for testing in compilation because you have it in remote and data does not synchronize the tables of our coworkers and the app can complain about this point.
First of all we are going to do our primary tests ALWAYS in local (using H2 remember this). 
Then if no error appears we can merge our branch into develop. Now it’s time to check that develop in local compiles all the tests. If all the tests are correct, let’s push the code. We always keep the develop working and the tests running. 
Remember this, never push to develop any code that is not verified correctly before or that does not compile.
You as a newcomer must create the habit to launch the tests, that’s their main purpose, trying to avoid the push of a new functionality break an old one that we had already tested and pushed.
The testing part it is separated in the Test Plan.
Your coworker in charge of the tests will pick a task and try to prove that the user-case is working as intended. Then the tester will create all the possible scenarios into an Excel with the inputs, outputs, and tests. For example a scenario can have 10 different combinations, then the tester creates all the implementations for each one of the cases. Apart from the AXShare we must have the test plan, this one executed by the testers and the users inside the UAT environment (User Acceptance Testing).
When you consider that you have finished your task, call the tester (if he/she is not occupied testing) and check together if the functionality is working properly or not in your machine.
Remember this, if the tester does not go by your side to execute the tests you cannot merge. 
If everything is ok, proceed to merge and deploy into develop environment and start the testing process there, this way we solve some sort of errors.
Work in our functionality branch -> Test for the OK -> merge to develop -> push the code.
If you are in a team that is implementing so much code, many bugs can appear or the code can overlap with others code. Maybe local testing is excessive, but keep in mind that many functionalities must be well prepared and if you don’t have a global and particular version of what do you have to do with its going to be hard to find some bugs.
In a project with less coworkers maybe you will do tests in another way.
It’s very important to keep testing plugins up-to-date and working, preventing a possible crash or capturing as much errors as possible.
We are going 