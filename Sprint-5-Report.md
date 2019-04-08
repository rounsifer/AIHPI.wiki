# Sprint 5 Report
## Ron, Eric, Daniel


## Introduction
When a patient visits a health provider, whether it be from a hospital, urgent care, or a family doctor, the chief concern (CC) is the first statement made to provider, which should describe the health issues/concerns that caused the patient to seek medical attention. From this CC, the working doctor is able to generate a short list of potential reasons behind the illness, which is known as the differential diagnosis (DDx). Out of these reasons, one of them will be the most likely reason for the illness at hand, which is called the favored diagnostic hypothesis (FDH). One heavily used method of FDH generation is by applying a “All-Inclusive History of Present Illness” process. This process is more of problem-solving tool that physicians are able to use to efficiently make the most likely diagnosis of a patient's CC. Once a FDH has been established the doctor can then begin to run calculated tests on the patient while initiating the proper treatment. Of course, it is important that this FDH be correct in order for the patient to begin their recovery process as efficiently as possible. The focus of this capstone project is to provide software that will bundle with the book that Dr. John Sheagren and Dr. Adam Killian are writing for students of medicine about how to quickly, and accurately, generate an AIHPI that will help the patients to receive the best care possible. In this report we describe our intended goals for Sprint 5, our progress report, Problems that arose and our goals for sprint 6.

## Intended Progress
#### Handle user submissions
Ideally all user input would be properly taken in and properly used. We also wanted our application to properly respond and show the proper response if a response was needed.

#### User Authentication
Since our application is intended to be a web server we need to implement a form of User Authentication to make sure that each person does there work on there own account.  To go about doing this we planned on using the built in Django.

#### Connect Back end to new UI
Instead of our application using reprogrammed mock data, we will actually have our backend called by our frontend.

#### Finish DB Model
Prior to this sprint we had most of our database initialized properly.  We still have to add another table for the topic-problem relationship, as well as add our on delete statements.  Also we have to re add test data to the database for testing purposes.

#### Collect Test Cases
Prior to this we still lacked a lot of actual data for our database of problems.  We planned to contact our sponsor Dr. Sheagren and obtain some more data for our application. 

## Progress Reflection
#### Handle user submissions
Finished with full fidelity, allowing users to both input data and be graded on submissions. Could use some better styling.

#### User Authentication
The users can now log in properly, and there email and will be stored, as well as encryption of password and proper checking of password when attempting to login to our website. 

#### Connect Back end to new UI
Our back end and front have properly been connected, so we can pull data from our database rather than show predetermined data from the front end side of things.

#### Finish DB Model
Database has the full set of tables and all the appropriate attributes for each table.  The on delete statements have been tested and still have some issues from time to time.  Also unions have have been created to allow for multiple column primary keys for many to many relationship tables.

#### Collect Test Cases
Test cases collected and front end able to display patient data. At first the test cases we obtained were in pdf format, since then we have been incontact with Dr. Sheagren and changed to receiving word documents for ease of reading and modifying the data.

## Problems encountered
#### Front End
Scoring was a bit of a challenge in react. I was told that I should not use while/for loops, and to only use const when making variables in state or props. However, the only solution I was able to make scoring work broke these rules. The health form template was just difficult to organize with how nested everything was but once I got my brackets in order, everything worked out.

#### Backend
An issue with the database is the on delete set null command not properly working with the admin tool used for testing.  When swapping admin tools it did end up working, so the original admin tool used has some form of built in issue. As for user authentication we did have a communication issue where an auto created field was produced through django while being set up, causing a little bit of a set back.

## Burn down Chart
On ZenHub we have our burndown chart for Sprint 5 completed.  For the first time we finally have a somewhat decent burndown chart from fully utilizing ZenHub.  We still need to work on breaking up our task into smaller chunks so that we will have a smoother and less rigid burndown chart.  But this is a step in the right direction.  

## Looking ahead to Sprint 6
#### Front End
adjust scoring code to fit react style guide (if necessary). Improve app CSS and add animation. Add time penalty to scoring.

#### Back End
Proper Scoring comparing the users answer to the given answer using cosine similarities fully implemented.  More data from Dr. Sheagren loaded into our database.  