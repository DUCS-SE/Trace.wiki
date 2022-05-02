## Requirements

 * * *

### Sprint Backlog

| Label | User Story |
| :----: | ------------- |
| Make an Account | As a _User_ I would like to make an account in order to use the application for my research and investigations. |
| Authenticate User | An a _User_ I would like to make sure my data is not stolen and no one is pretending to be myself. In order to protect my privacy i would need to make sure my account is authenticated. |

* * *

#### Use Case Model

 ![Use-Case-Model](https://raw.githubusercontent.com/DUCS-SE/Trace/main/UseCaseModel.PNG)



#### Actor Details

| Actor | Description |
|---|---|
| Investigator | An investigator is a private investigator, a police force, a forensics scientist, or anyone who uses Trace |

 * * *

## Requirements Analysis
* In sprint 1, we will be handling authenticating users and letting them create an account.

 * * *

#### Object Analysis

![ObjectAnalysis](https://raw.githubusercontent.com/DUCS-SE/Trace/main/obj.PNG)

 * * *

#### Sequence Diagram

![](https://raw.githubusercontent.com/DUCS-SE/Trace/main/sd.PNG)

 * * *

## Design

 * * *

#### Elaboration Class Diagram

![ClassDiagram](https://raw.githubusercontent.com/DUCS-SE/Trace/main/classdiagram.PNG)

 * * *

#### Elaboration Architecture

![Trace - User Diagram (9)](https://user-images.githubusercontent.com/60157378/165154374-eefb49e6-3af9-4c6b-9683-78e420704cdb.jpg)

 * * *

## Testing/Acceptance Planning
#### Testing Plan
| Requirement | Test |
| ------------------ | ---------------------------------------------------- |
| Enter location, state, company | Entering test info and seeing if it is added correctly or not |
| Enter members of organization | Entering test info and seeing if it is added correctly or not |
| Create profile | Attempting to create test accounts, and seeing if they work or not |
| Answer security questions | Attempt to set security questions and see if they are added to the user info in the database. Attempt to login with the security questions and see if it works |
| List members of corp. | Entering test info and seeing if it is added correctly or not |
| Specify title | Entering test info and seeing if it is added correctly or not |
| Choose verification method | Create test accounts, pick methods for them, attempt to use those methods for them, see if it works |
| Entering personal info | Entering test info and seeing if it is added correctly or not |
| Adding new users and sign in existing users | Creating test users, and attempting to login with them |
| Unique user ID | Create test users, and check the database to see if it created a unique user ID for each one |
| Create a password | Entering in test passwords for test users, and seeing if it works |
| Verification email | Create test accounts to see if a verification email is sent |
| Provide security questions | Attempt to login using them and see if the questions are provided and correct |
| Manual changes to database | Attempt to manually add info to see if it works |
| Error warnings | Deliberately cause problems to see if it triggers a warning or not |
| Create database | Create a SQL database and see if it works |
| Write routes | Use Postman to test the routes |
| Encrypt data | Enter test data to see if it is encrypted correctly |
| Screen inputs and queries | Attempt to enter code in a input and see if it is screened out or not |
| Two-factor authentication | Try to log in with a test account to see if the two-factor authentication works or not |

#### Acceptance Plan
* The user can create a new account, and the info is put into a SQL database
* The user can login using their login info from the database
* The user uses two-factor authentication to login.
* The login info in the database is encrypted
 * * *

### Functionality Tested
* The SQL database
* The routes that store and retrieve data
* The users' ability to create an account
* The user's ability to login using the information they entered
* The UI and how easy it is to use
* The security and how easy it is for a hacker to get someone's login info.

 * * *

### Testing Methodology

We will be doing a couple of tests in order to make sure this part of our application is working well. Some of the testing include:
* **Unit Testing** - the purpose is to separate written code in order to test and see if it performs as expected Unit testing is a crucial phase in the development phase because, if done correctly, it may assist uncover early defects in code that would otherwise be hard to find in later stages of analysis.
* **Security Testing** - The goal is to identify and analyze potential security flaws so that threats may be countered and the platform does not stop operating or get exploited.
* **Usability Testing** - It is used to determine how real users browse the web and make adjustments as a result of the findings. It's critical to ensure that our application is simple to use and that tasks can be performed quickly; otherwise, users will abandon our site and visit a competitor's.
* **Performance Testing** - It's purpose is to to locate and eliminate the software application's system failures. See how the system works overall. 

 * * *

