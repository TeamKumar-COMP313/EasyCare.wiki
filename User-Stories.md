##App Name - Easy Care

####User Story 1-Main Page
#####User Story:
User must be able to view the main page
#####Description:
In the main page the user finds two buttons login and register.On clicking the button the user will be redirected to their respected pages.
#####Task:
Adding button for register - 1 point 

Adding button for Login - 1 point
#####Dependency:
Not depended on any user story
#####Estimation
Estimation is 2 points


####User Story 2-Register
#####User Story:
User must be able to Register in the application.

#####Description:
In this page the user has to fill different fields such as signing up as Nurse or patient,name,user name,password and finally conform password.At the button of the page there will be a register button.

#####Task:
Designing UI-1 point 

Creating a method to validate user entered information - 2 points

Creating a method for adding user entered information into database - 3 points 

#####Dependency:
Depends on user story 1

#####Estimation:
Estimation is 6 points


####User Story 3-Patient Home
#####User Story:
The user must be able to view patient home page.
#####Description:
Here user login's as a  patient and can view multiple buttons such as Send Emergency Alerts,Watch Media,Insert Daily Information,Send Current Location.

#####Tasks:

Adding a button and naming it Send Emergency Alert and redirecting to its activity - 1 point

Adding a button and naming it Watch Media and redirecting to its activity - 1 point

Adding a button and naming it Insert daily Information and redirecting to its activity - 1 point

Adding a button and naming it Send Current Location and redirecting to its activity - 1 point

#####Dependency:
Depends on User Story 1

#####Estimation:
Estimation is 4 points. 


####User Story 4-Patient Checklist
#####User Story:
Patient must be able to view Checklist page
#####Description:
In this page the patient can fill his daily status of his health such as Temperature,Heart Rate,Blood Pressure,Repository Rate buy selecting either of High,Medium,Low radio buttons and a button on the bottom of the page where he will be able to send this information to Nurse.

#####Tasks:
Designing UI - 1 point

Creating a Patient Checklist table in the database - 2 points

Creating a method for adding Patient's entered information into database- 3 points

Creating a method to advice on selected buttons - 3 points

#####Dependency:
Depended on User Story 3

#####Estimation:
Estimation is 4 points.

####User Story 5- Login Page
#####User Story:
User must be able to login as a patient or a nurse
#####Dependency: 
This is the page where the user can either login as Patient or Nurse.The page consists of User Login, Password and Login button.

#####Tasks:
Designing UI - 1 point

Creating a Login table in the database - 2 points

Creating a method to validate if the ID exists in the database - 3 points

Redirecting the user to its specific activity page when validation is satisfied - 2 point

#####Dependency:
Depended on User Story 1 

#####Estimation:
Estimation is about 6 points.

####User Story 6- Nurse Home
#####User Story:
The user must be able to view Nurse home.
#####Dependency:
In this page the nurse can choose between three buttons Add new patient record, Previous records, Send Motivational message.

#####Tasks:
Adding a button and naming it Add patient record and redirecting to its activity - 1 point

Adding a button and naming it Previous Records and redirecting to its activity- 1 point

Adding a button and naming it Send Motivational Message and redirecting to its activity - 1 point

#####Dependency:
Depended on User Story 5

#####Estimation:
Estimation is about 3 points.

####User Story 7 - Patient Add Info
#####User Story:
As a nurse i must be able to add all the patient information
#####Description:
In this page the nurse can add a patients information like Temperature,Heart Rate, Blood Pressure, Respiratory rate and two buttons, one button to store all the data in the database and other button to send all that information via email.

#####Tasks:
Creating UI - 1 point

Creating a Add Patient Info table into database - 2 points

Creating to fetch all user entered information - 2 points

Creating a method to save all the user information into database - 3 points

#####Dependency:
Depended on user story 6

#####Estimation:
Estimation is about 8 points.

####User Story 8- Previous records
#####User Story:
As a nurse i must be able to view all the previous data which i entered.
#####Description:
This is the page where the nurse who entered the data in will be able to see all the records of their entered patients information.
#####Tasks:
Creating UI of the page - 1 point

Creating a table in the database for previous records - 2 points

Creating a method to fetch all the data entered - 2  points

Creating a method to save all the information in the database- 3 points

#####Dependency:
This user story  is depended on user story 7

#####Estimation:
Estimation is about 8 points 

####User Story 9: Patient add info
#####User Story:
As a patient i can be able to enter daily information and send that information via SMS.
#####Description:
This is the page where patient can be able to write all his daily information such as heart rate, respiratory rate, BP etc. and can be able to send the information all the information via SMS to anyone.

#####Tasks:
Creating UI for the page - 1 point

Creating a table in the database for previous records - 2 points

Creating a method to save all the information in the database- 3 points

Creating a method to send all the enter information via SMS - 2 points

#####Dependency:
This user story is depended on 3

#####Estimation:
Estimation is about 8 points.

####User Story 10 - Watch Media
#####User Story:
As a patient I must be able to able to watch media.
#####Description:
In this page the patient will have media such as video which he will be able to watch.

#####Tasks:

Creating a UI for watch media page -1 point

Creating a table in the database to store media - 2 points

Creating a method to watch the stored media - 3 points

#####Estimation:
Estimation is about 6 points.

#####Dependency:
It is dependent on user story 3.


####User Story 11 - Emergency Alert 
#####User Story:
As a patient i must be able to send Emergency Alerts.
#####Description:
In this page the patient can send SMS alerts to any contact from his phone.

#####Tasks:

Creating a UI for Emergency Alerts page -1 point

Creating a method to access contacts in phone - 2 points

Creating a method to send that alert to that contact - 2 points

#####Estimation:
Estimation is about 5 points.

#####Dependency:
It is dependent on user story 3

