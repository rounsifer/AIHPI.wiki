# Team AIHPI
_Ron Rounsifer, Dan Schroeder, Eric Schoenborn_

## Overview
When a patient visits a health provider, whether it be from a hospital, urgent care, or a family doctor, the chief concern (CC) is the first statement made to provider, which should describe the health issues/concerns that caused the patient to seek medical attention. From this CC, the working doctor is able to generate a short list of potential reasons behind the illness, which is known as the differential diagnosis (DDx). Out of these reasons, one of them will be the most likely reason for the illness at hand, which is called the favored diagnostic hypothesis (FDH). One heavily used method of FDH generation is by applying a “All-Inclusive History of Present Illness” process. This process is more of problem-solving tool that physicians are able to use to efficiently make the most likely diagnosis of a patient's CC. Once a FDH has been established the doctor can then begin to run calculated tests on the patient while initiating the proper treatment. Of course, it is important that this FDH be correct in order for the patient to begin their recovery process as efficiently as possible. The focus of this capstone project is to provide software that will bundle with the book that Dr. John Sheagren and Dr. Adam Killian are writing for students of medicine about how to quickly, and accurately, generate an AIHPI that will help the patients to receive the best care possible.
In this report we describe our intended goals for Sprint 1, our progress report, Problems that arose and our goals looking forward.
 
## Intended Progress

#### Obtain sample data / familiarize ourselves with the process
Our Goal with this task was to fully immerse ourselves with the AIPHI process and to obtain more test cases so we can see everything that needs to go into creating the ideal report.  Prior to Sprint 1, on January 23rd, our team went to a seminar that Dr. John Sheagren hosted at the MSU Secchia Center in Grand Rapids, MI.  This Workshop had 6 juniors in the medical program take real cases and mock up their ideal AIPHI report, and receive feedback from Dr. Sheagren.  Along with seeing the reports given in person we would also receive additional test cases from Dr. Sheagren to individually review.

#### Research Django and Heroku
Our goal here was worded bad under out issues.  Prior to Sprint 1 we did research and decided to use Django and Heroku to aid in our application creation.  This goal was to have us familiarize ourselves with the two libraries.  This would involve us making mock programs and in the end creating our mock back end that we will be further developing upon as our application grows.  

#### Initialize / get familiar with the code base
This goal overlapped with both the goal of Researching Django and Heroku as well as creating a Basic user interface.  This goal was to make sure we had a good start on our application and we would be fully commutative while writing our baseline for the code and keeping us all on the same page.

#### Basic User Interface
Our goal was to have a the basic User Interface created for our program.  This would include creating the template for the application including log in settings, basic game layout, end of game pop-up.


## Progress Report

#### Obtain sample data / familiarize ourselves with the process
This Objective went relatively smoothly.  With meeting with Dr. Sheagren and attending the workshop he put on, we have all familiarize ourselves with the AIPHI report process.  Even though we’re computer science majors and the medical terms that were used, attending this workshop helped us understand what every report should have along with what distinguishes a good report layout from a bad layout.  We also have reviewed the sample cases we initially received and our currently in the process of obtaining more cases for us to use.  Overall this went very well and obtaining sample data will persist throughout the semester.

#### Research Django and Heroku
Both Ron and Daniel being the primary focus of the backend worked on better understanding how to actually use Django and Heroku.  With Ron taking the lead he developed the baseline for our application to come and Daniel kept up with the code being developed and understands what's currently written and where we're going next.  We have also found a playlist on youtube that helped us get our baseline and will be helping us as we move forward.

https://www.youtube.com/playlist?list=PLillGF-RfqbbRA-CIUxlxkUpbq0IFkX60  

#### Initialize / get familiar with the code base
For this goal, we all do have a general idea of where we would like to take our application.  Unfortunately our communication throughout the last two weeks has lacked quite a bit, but at the end of the Sprint we are all familiar with what we will each individually be working on and how we will be progressing with the project from here.


#### Basic User Interface
Eric was able to mock up the login settings and game play template pages created. Did not get the end game pop up but added css template that was not planned. Over all Eric completed around 80% of what was planned, and then a little extra in some other areas that were no planned for Sprint 1.


## Problems That Arose

#### Communication 
Even though we all work from our own locations and electronically, with the loss of a week of school we did lose a lot of time due to communication.  This has to deal with us all not making the move to contact one another during this time off and was even seen going into our feasibility presentation.  Looking forward we do have class with one another Monday through Friday which helps us communicate on a daily basis and with us losing the week of school, this shouldn’t happen again. This also caused for a lot of delay in our code development for this sprint.

#### Front end problems and solutions
Only two problems that I got hung up on was sending state and function to child component. Found the solution on stack overflow. And still have not learned how to make a pop up that disables rest of app. Plan to push that to sprint 2.

#### ZenHub
Going into Sprint 1 we should of had the issues set up properly, as well as properly move the issues across the give stages.  This issue came from not giving tasks an estimate which prevented our burn down charts from being created.  This issue as well as us not using ZenHub's built in time management of moving the issues to inprogress, backlog, Review Q/A, and Done.  If we used these features accordingly this Sprint we would of completed the issues throughout the week.  Issue Obtain sample data / familiarize ourselves with the process would of been completed around 2/1,  Research Django and Heroku would of been completed on 2/7, and the last two issues would of been completed on 2/10.  Now that we how to use ZenHub, we should have better burn down charts for future sprints.  


## Looking Forward 

#### Further Development on the User Interface
We intend to create an end of game pop up that disables rest of app. Add to state game play values and controls. Create a game life span that gives the user a representation of progress. Add game play timer. Continue filling out css for app.

#### Starting to Link the Backend to the Front End
With there being a basic backend and front end currently created we intend to start forming connections between both the front and back end.  

#### Continued Collection of Test Cases
We intend to continue to receive test cases from our sponsor throughout this sprint and to continue increasing our knowledge on the AIPHI report creation process.

#### Creation of the Database
Prior to the feasibility report we created a base Database Schema, we intend to get the database actually developed.
