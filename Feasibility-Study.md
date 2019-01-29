# Team AIHPI
_Ron Rounsifer, Dan Schroeder, Eric Schoenborn_

## Overview
When a patient visits a health provider, whether it be from a hospital, urgent care, or a family doctor, the chief concern (CC) is the first statement made to provider, which should describe the health issues/concerns that caused the patient to seek medical attention. From this CC, the working doctor is able to generate a short list of potential reasons behind the illness, which is known as the differential diagnosis (DDx). Out of these reasons, one of them will be the most likely reason for the illness at hand, which is called the favored diagnostic hypothesis (FDH). One heavily used method of FDH generation is by applying a “All-Inclusive History of Present Illness” process. This process is more of problem-solving tool that physicians are able to use to efficiently make the most likely diagnosis of a patient's CC. Once a FDH has been established the doctor can then begin to run calculated tests on the patient while initiating the proper treatment. Of course, it is important that this FDH be correct in order for the patient to begin their recovery process as efficiently as possible. The focus of this capstone project is to provide software that will bundle with the book that Dr. John Sheagren and Dr. Adam Killian are writing for students of medicine about how to quickly, and accurately, generate an AIHPI that will help the patients to receive the best care possible.

## Languages / Frameworks
The frontend development will make heavy use of the framework React and the language JavaScript. As for the backend functionalities of this project we will me making use of the programming language Python. Due to our previous experience with it, the dynamic typing style that it is known for, and the very lively community, it seems like the perfect choice to go about building an application with. Currently, we plan on using Python in tandem with the Django framework to actually build the backend architecture, while using Heroku to host the application. 

## Data Integrity
Because this software is going to be comparing the users inputted information to information that it knows is correct, that data must be stored somewhere. In order to handle this, we will be using MySQL. Due to our prior experience with it, MySQL seems to be the best fit. Not to mention, the data that we will be storing can make use of schemaless database, which is exactly what MySQL is. Since we plan to incorporate the ability for users to login and an earn trophies for the scores that they achieve on their reports, our database currently takes this form:

﻿![ER-Diagram](https://github.com/iJEEBUS/AIHPI/blob/master/report-imgs/ERDiagram.png)

Trophies(TrophyTitle, Description, Topic)

Topic(Description, Difficulty, Year Level)

Problem(CaseID, Case, Solution)

Users(Key, Username, Password)

## Division of Labor
Due to our previous experiences, Eric has developed the knowledge necessary to develop the front-end of the application, while Ron and Dan (both having more experience in backend) will be handling the backend specific problems that are sure to arise. Although all of our experience levels differ, we  are expecting to be able to help one another when needed. Also, due to both our classes and our own personal projects, we are all familiar with the GitHub platform. Because of this, we will be using GitHub as our primary version control software.

## Work Policies
Due to conflicting work/class schedules, which provides us with limited time to meet, most of our work will be completed on our own time, with an actual meetup at least once a week. Of course, we will be in daily contact with each other in order to keep each other updated on our progress or any potential issues we have discovered.

For each issue/task that we wish to complete, we will generate a new branch. For these tasks that are being worked on, they will be moved to the “In Progress” pipeline in ZenHub. Once the task is done being implemented, a pull request will be submitted for review by existing developers on Wimage, and the task will be moved to “Review/QA” in ZenHub. When the code review has been completed on the branch and the branch has been merged to master, then the task in ZenHub will be moved to “Done”. When a tasks reaches the “Done” pipeline, it should never be moved again.

## Development 
Development for both the front and backend will take place on our local machines. Since this is going to be a web based game (the game is ran on a server), the architectures of the computers should not be of a concern when testing this software. Since the files can be hosted on a local server, each of our computers will be able to run the software for debugging and building purposes. As for our development environments we plan on making use of PyCharm, Sublime Text, and Vim. 

## Non-trivial Requirements
In order to compare the final report that a medical student generates to an “ideal report”, is not going to be as simple as it seems. In order to do this, we are planning on converting the both the “ideal” final report the report that the user submits into vectors. From here we are able to calculate their cosine similarity. Granted, this approach will not be perfect, it will allow use to begin seeing how to further modify our strategy for document comparison.

## Test Plans
Currently, Dr. Sheagren teaches a weekly workshop regarding the All-Inclusive Health and Present Illness reports to third year medical students at the MSU Secchia Center in Grand Rapids, MI. Once a functional prototype has been created we will be able to test the software, not only by ourselves, but with the actual students that this software is being created for.

## Deliverables and Milestones
#### Sprint 1
  * Obtain sample data and familiarize ourselves with the process
  * Research Django and Heroku
  * Initialize / get familiar with code base
  * Basic user interface

#### Sprint 2
  * Upload cases into database
  * Rework user interface
  * Pull data from database