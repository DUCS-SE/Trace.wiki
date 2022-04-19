## Backlog
| **Label** | **User Story** | 
| :----: | ------------- |
| Create an Account | As an _Investigator_ I would like to make an account on the application, so that I may use it. To be able to do that, I would have to enter information such as: what company am I working for, what state I am in, what department I am in, what city is the place  located in, my name, details about what position I have. This will allow me to do other things like taking a picture, gaining information etc. | 
| Authenticate Myself | As an _Investigator_ I would want to make sure the program knows who am I, so that someone else doesn't steal my identity, or the information that i am presented with. My application would need to have some sort of authentication and it could: Password-based authentication. Multi-factor authentication. Certificate-based authentication. Biometric authentication. Token-based authentication. | 

* * *

## Use Case Model

![Trace - User Diagram (7)](https://user-images.githubusercontent.com/60157378/162805978-86581cca-b717-4a4d-a00e-1dcd3a320557.jpg)

We chose Creating the User and Authentication because we believe that those two Use Cases are the first that the user will interact with. First, what the User will have to do is create an account, which has its own steps within itself. In order to prove that they are an actual user and belong to the company they mentioned, and aren't lying about their authority - this is where the authentication part comes in. 

After Calculating how much we prioritize the hardness of creating these two we have come up with: <br>

* Authentication has 21 points
* Creating the User is 5 points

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
* Implement two-factor authentication

* * *

## Actor Details
| **Actor** | **Description** | 
| :----: | ------------- | 
| Investigator | An _Investigator_ is a person who uses the application to take pictures of the shoe sole print during an investigation in their case, to be able to find out more information about what type of material the shoe was made from, what year, what company, who sold it. All, in order to find out who is a suspect or who was present during the whole scene in the case. |
| Developer | A _Developer_ is a person who creates this project and makes a picture become a reality and in the future hopefully helping thousands of cases. A person, who links all the data to the user who uses it. Who fixes bugs and find out how to constantly improve the application. |
* * *

## Abuse Cases
| **Label** | **Abuse Case Story** | 
| :----: | ------------- | 
| Attacked Web Server | As a _Hacker_, my job would be to break the web server. I could do that by using different methods like: Social Engineering, Spoofing, Phishing, using  trojan horse or a virus or keystroke logging. | 
| Exploit Development Code | As a _Hacker_, I would need to monitor the application very closely in order to find software vulnerability or a security flaw, in order to exploit development code. | 
| Logging/Monitoring Failure | As a _Hacker_, I could get very lucky if the developer doesn't monitor their systems good enough to find any suspicious activity. Then I can exploit the system. Also, auditable events, such as logins, failed logins, and high-value transactions are not logged. | 
| Key Logging | As a _Hacker_, I need to create a program that records what people type, so that I get their passwords, and other personal information | 
| Broken Authentication | As a _Hacker_, I would need to get access of the apps code and mess around with the implemented authentication and session management functions. I would need to aim to take over one or more accounts. Giving myself the same privileges as the attacked user. | 
| Clone Phishing (website) | As a _Hacker_, I need to create a fake version of a website, so that I get peoples' information for my own use |
| SQL Injection | As a _Hacker_, I need to insert malicious code into the database, so that I can disrupt the app or get the info stored in the database|

 
## Abuse Case Diagram
![Trace - Abuse Diagram (7)](https://github.com/DUCS-SE/Trace/blob/main/AbuseCaseDiagram.png)


* * *

## Technology Plan

|**Technology**                             |  **Experience Rating** |
|--------------------------------------------|:--------------------:|
|   SQL                                      |Tutorial              |
|   React Native                             |Small Scale           |
|   BootStrap Framework                      |Tutorial              |
|   JavaScript                               |Extensive             |

 * * *

## Risk Analysis
| Risk | Description | Likelihood | Severity |  Mitigation
| -------| -------------| ---------- | ----------- | -------------|
| Attacked Web Server | An attack on the web server to disrupt the app | Very Likely | Severe | Pay extra attention to security
| Exploit Development Code | Exploiting code put in for development, and not removed before release. This compromises security | Not Likely |Severe | Making sure to remove development code before release
| Logging/Monitoring Failure | Not paying enough attention to security, leaving the system open to a attack | Likely| Severe | Pay attention and monitor the system
| Keylogging | Malware that records what a user types in to give a hacker the user's information | Likely | Moderate | Use two-factor authentication
| Broken Authentication | Gaining a user's login information and using it to take over the account  | Very Likely  | Moderate | Use two-factor authentication 
| Clone Phishing (website) | Creating a fake copy of a website so that a hacker can gain someone's information  | Likely | Moderate | Advise the users to be careful
| SQL Injection | Inserting malicious code into the database using SQL queries |  Likely | Severe | Screening inputs

 * * *

## System Architecture
![The system architecture](https://github.com/DUCS-SE/Trace/blob/main/NewProjectArchitechture.png)
