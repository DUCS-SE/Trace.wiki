## Use Case Model

![Trace - User Diagram (7)](https://user-images.githubusercontent.com/60157378/162805978-86581cca-b717-4a4d-a00e-1dcd3a320557.jpg)

We chose Authentication to include Create User. The reasoning behind this is due to how our app expands from the user (private investigator) itself. Our app requires the user to be authenticated logged-in to use the features/services Trace provides. We chose to include Create User with Authentication, because implementing authentication already handles most of the work required to create a user. 

* * *

## Requirements for creating an account
**User** <br>
_**Investigator**_
* Enter Location, State, Company
* Enter the members of the organization 
* Create profile 
* Answer security questions
* List members of the corporation 
* Specify what title each member has (if higher member they can lock their data to be only accessible to them)
* They could choose what way to verify that it is really them (facebook, gmail, hotmail etc...)
* Provide personal information like your date of birth, physical address and phone number.
* There should be an option for a "New User Registration" or "Sign In" Button
* Every User should be given a unique User Id - would be good if it could change every 2-3 months for security purpose
* Create a password for your account

_**Developer**_
* There should be a verification email sent to the users account
* To secure users information security questions must be provided that will identify the user
* There needs to be a way to manually add or remove things from the database incase there is a issue (The users should not be able to do this, developers only)
* An error message should be given if something goes wrong
* A SQL database needs to be created
* Routes need to be written to put things into, and get things out of a database
* The data needs to be encrypted in order to increase security
* All inputs and queries need to be screened in order to prevent the injection of malicious code

* * *

## Abuse Cases
| **Label** | **Abuse Case Story** | 
| :----: | ------------- | 
| Attacked Web Server | Bla Bla| 
| Exploit Development Code | Bla Bla | 
| Logging/Monitoring Failure | Bla Bla | 
| Key Logging | As a _Hacker_, I need to create a program that records what people type, so that I get their passwords, and other personal information | 
| Broken Authentication | Bla Bla | 
| Clone Phishing (website) | As a _Hacker_, I need to create a fake version of a website, so that I get peoples' information for my own use |
| SQL Injection | As a _Hacker_, I need to insert malicious code into the database, so that I can disrupt the app or get the info stored in the database|

 



* * *

## Technology Plan

|**Technology**                             |  **Experience Rating** |
|--------------------------------------------|:--------------------:|
|       **Phone App Technologies**           |                      |
|   iOS                                      |None                  |
|   Android                                  |None                  |
|       **Application & Web Development**    |                      |
|   SQL                                      |Tutorial              |
|   React Native                             |Small Scale           |
|   BootStrap Framework                      |Tutorial              |
|   JavaScript                               |Extensive             |

 * * *

## Risk Analysis

## System Architecture
![The system architecture](https://github.com/DUCS-SE/Trace/blob/main/NewProjectArchitechture.png)
