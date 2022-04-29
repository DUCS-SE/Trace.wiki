## Requirements
Updated to account for Application Startup
 * * *

![Trace - User Diagram (9)](https://user-images.githubusercontent.com/60157378/165154374-eefb49e6-3af9-4c6b-9683-78e420704cdb.jpg)

### Sprint Backlog

| Label | User Story |
| :----: | ------------- |
| Make an Account | As a _User_ I would like to make an account in order to use the application for my research and investigations. |
| Authenticate User | An a _User_ I would like to make sure my data is not stolen and no one is pretending to be myself. In order to protect my privacy i would need to make sure my account is authenticated. |

* * *

### Use Case Model

![Trace - User Diagram (10)](https://user-images.githubusercontent.com/60157378/165157632-8b46346b-bd05-407d-ac53-15971953eede.jpg)

* * *

#### Actor Details

| Actor | Description |
|---|---|
| Investigator | An investigator is a private investigator, a police force, a forensics scientist, or anyone who uses Trace. Someone who will use it to solve cases in their projects. |

 * * *

### Sequence Diagram
![SequenceDiagram](https://raw.githubusercontent.com/DUCS-SE/Trace/main/sd.PNG)
 * * *

### Design

 * * *

#### Class Design (Static Structural Design)

 * * *

#### User Interface Design

![Gif of App 2](https://user-images.githubusercontent.com/60157378/166001584-352e80de-08a2-4c91-b083-e15a9544c26c.gif)

* First Page of the Application

![App1](https://user-images.githubusercontent.com/60157378/165828716-633ecd1a-7588-4104-8784-84a72bb998e4.JPG)

* Second page after you press _Sign In_

![App2](https://user-images.githubusercontent.com/60157378/165828739-2cd6b5d3-3117-4ac9-bb89-0ea9250d015f.JPG)

* Third Page if you pressed _Sign In_ 

![APP5](https://user-images.githubusercontent.com/60157378/166000105-76c1eba6-d696-4997-a625-cdd32d2ea849.JPG)

* Forth Page if you pressed _Not a Member_

![App3](https://user-images.githubusercontent.com/60157378/165828757-de4d004d-bc2f-4d69-ac17-57529012cf2f.JPG)

* Fifth Page when you pressed _Fill up This Form_

![App4](https://user-images.githubusercontent.com/60157378/165828767-83651d07-1193-41b6-9ec3-02f90e5c42b7.JPG)

 * * *

#### Data Design
| **Field** | **Type** | 
| ------- | -------- |
| FirstName | varchar(20) 
| LastName | varchar(20) 
| DateOfBirth | date 
| Address | varchar(100) 
| Password | varchar(25) 
| PlaceOfEmployment | varchar(100)
| Email | varchar(100)
| PhoneNum | integer(15)
| MaritalStatus | varchar(15)
| CriminalRecord | bool 
| Gender | varchar(20)
| EducationLevel | varchar(50)






 * * *

#### Component and Deployment Design (Decomposition)

![Trace - User Diagram](https://user-images.githubusercontent.com/60157378/166004214-28eae032-161e-4a92-865d-26fdc42a491f.jpg)

 * * *
