## Requirements Model
Product Users
| **User** | **Description** | 
| :----: | ------------- | 
| Investigator | An Investigator is person who uses the app to take a picture of a shoe sole and use it in investigations.| 
| Developer | A Developer is a person who can add additional information. Improve the functionality of the app. They can also modify an existing app. A developer too could use the app for free, however, there is no real need for it. An investigator, however, is not a Developer. | 

* * *

## Backlog
|**Label**|  **User Story**   |
|:-----:|:---------:|
| Take Pictures | *As an Investigator I want to be able to take pictures of the shoe print, when there is an investigation happening, to be able gather some information.* |
| Save Analysis | *As an Investigator I would like to be able to save the analysis/data I am shown so that I can have access to it anytime.* |
| Share Analysis | *As an Investigator I would like to be able to share the data between other investigators or departments. So that we could together analyze the data.* |
| Contact Shoe Companies | *As an Investigator after finding out information on what company the shoe was made in, I would like to be able to contact that company and ask them further details.* |
| View Information | *As an Investigator I would like to see the information provided about the shoe print after taking a picture of it. The information would help in solving cases.* |
| Stylizing | *As an Investigator I would want to be given the opportunity to stylize the way I see the information on the site. Change the font size, make things bold, underlined, highlighted. Make it a dark or light mode.* |
| Leave Comments  | *As an Investigator I want to leave a comment under some information, so that could be a way of analyzing. Also, when I share the data other departments would be able to see the comments I make.* |
| Authenticate/Authorize  | *As an Investigator I would like the data to be encrypted and only I or my team would have access to it, that is why authentication would be a way to secure the data. Double authentication would be even better since it is an extra step.* |
| Read Others Comments  | *As an Investigator I would like the opportunity to be able to read others comments, and answer to them or even add to them. That way we could keep the conversation going if we are in different locations.* |
| Make an Account  | *As an Investigator I want to make an account for the department I work in, and everyone in that department could have access to the account. This will make communication, commenting easier.* |
| Be able to be given matches if one option isn't possible  | *As an Investigator I would want to have an option of having close matches, if one perfect match wasn't found. That way it would take away all the other matches that I do not need and make searching simpler, and less time consuming.* |
| Follow the Guide  | *As an Investigator since I would be new to the app, I would like to have a guide on how to use the application. Perhaps a screen or some videos on what to do.* |
| Modify Sources  | *As a Developer I would to be able to modify sources since information from companies is constantly being updated and changed, that way the information is constantly updated.* |
| Encrypt Data Exchange  | *As a Developer it is crucial that the users data to be encrypted. Since the app is going to be used between government workers and investigators I cannot allow any data leaks. This could harm the companies reputation and release information that the public should not have access to. When data is being shared between departments I would not want hackers hands to be on the data.* |
| Code Tests  | *As a Developer to make sure the application is running smoothly, I would have to perform code tests. This will show me what I will have to work on more, or what needs to be improved.* |
| Link Data from Database to the App | *As a Developer the way this application would work is when I will have access to external sources, like Shoe companies, permission from the government to use customers data. Information of different security departments. For the Investigator to be able to use the app it has to provide information, and the way to do it is link the data from the multiple databases to the app.* |
| Edit/ Fix Code Issues| *As a Developer I am able to find and fix issues within the code of the program. That way I can solve issues and it will not mess with the work of the Investigators. Also, it will allow me not to loose any customers or have a negative perspective of the application.* |
| Make Guide for the User | *As a Developer it is my responsibility to teach the user to use the application, and what better way then create a user guide. That way they could see exactly what to do and how to do it.* |
| Make sure User is Verified | *As a Developer I would not want a person or a department pretending to be another department. So, I would have to create a way where a user or a team would prove that they are part of an official organization and prove to be who they are. Making sure the information they provided when making the profile is accurate and trustworthy.* |

* * *

## Use Case Diagram
The following diagram provides a graphical depiction of the Trace App requirement model. The requirements/What the user can do: in this model are represented using the white background. The purple represents the constrains the user might experience during the process of using the application. Lastly, orange is meant to show the risk/security issues we would need to work on.

![Trace - User Diagram (5)](https://user-images.githubusercontent.com/60157378/160931442-56f2e72a-503e-4c4a-b3df-f59d580fca9a.jpg)

* * *

## Technology Plan

|**Technology**                             |  **Experience Rating** |
|--------------------------------------------|:--------------------:|
|       **Phone App Technologies**           |                      |
|   iOS                                      |None                  |
|   Android                                  |None                  |
|       **Application & Web Development**    |                      |
|   SQL                                      |Tutorial              |
|   Electron                                 |Tutorial              |
|   React Native                             |Small Scale           |
|   BootStrap Framework                      |Tutorial              |
|   JavaScript                               |Extensive             |

 * * *

## **Effort Estimation**
|Screen/Report | Complexity | Obj Points | Notes |
| ---- | ------------- | ----------- | --------------- |
| Taking/Uploading a picture of a footprint | Medium | 12 | Needs to access the camera and the gallery
| Searching a database | Difficult | 13 | It needs to access a database that might not exist
| Saving the results | Simple | 11 | It needs to save the results to a file in the memory so they can be viewed later
| Sending the results to others | Medium | 12 | It needs to be able to send a file with the results to other investigators. Requires sending data.
|Partial results | Medium | 12 | Giving the closest match from the database if there is not a 100% one.
| Reading results | Medium | 11 | Displaying data on the screen, collected from the database.
| Contacting the company that made the shoe, or the store that sold it | Medium | 12 |Requires queries and API calls
| Creating a guide | Simple | 10 | Creating a guide for the app
| Creating a login screen | Difficult | 15 | Letting users log in, requires a couple of databases

* * *

## **Effort Calculation**
| PROD | Obj Points | Formula | Result
| ----- | -------| --------- | ------- |
| Low (7) | 108 | (108 - (1-0)/100)/7 | 15.4 PM

* * *

## **Business Goals**
| ID | Business Goal | Description |
| ---- | ------------- | ----------- |
| Bus-Usrs | Reputation | The goal is to build a reputation that allows our customers to use our app with trust
| Bus-Mkt | Increase Networking with our Partners | Working with others to provide a better service, creating a better market for the app
| Bus-Val | Expand Product Services | Having our app do more
| Bus-Usrs | Generating Revenue| We plan to make it free at first to spread out name and then when it get more popularity , it will be converted into a paid Service
| Bus-Val | Using Cheaper Systems | This will allow us to worry less about cost. However, the reputation should be good of the systems we are using

* * *

## **Business Risks**
| ID | Business Risk | Description |
| ---- | ------------- | ----------- |
| Bus-R-1 | Database Breaches | Any possible release of customer data within our databases
| Bus-R-2 | Financial losses | Losses due to economic downturns or even bankruptcy.
| Bus-R-3 | Loss of customers | Loss of any major investing customers. 
| Bus-R-4 | Damage to workspace | Natural disasters, floods, fires, etc. 
| Bus-R-5 | Decrease in market shares | Any decrease in market shares due to new competitors or products that enter the market. 
| Bus-R-6 | Lawsuits | Any lawsuits that could arise from unhappy customers or faulty products.  

* * *

## **Business Risk Ratings**
| ID | Business Risk | Likelihood | Impact | Severity |
| -------| ------------- | ----------- |----------- |----------- |
| Bus-R-1 | Database Breaches |  Likely | There would be a breach in the privacy of the users. This would reduce the confidence people had in using the app. It could also put people in danger. | Major
| Bus-R-2 | Financial losses |  Unlikely | We would lose money. This could result in us going bankrupt. | Minor
| Bus-R-3 | Loss of customers |  Unlikely | Due to lack of trust we could lose customers and that could also happen if we had bad reputation. Perhaps might be complicated to use. | Minor
| Bus-R-4 | Damage to workspace |  Likely |  It would result in a disruption of service and operations. It would also result in a financial loss to fix the damage | Major
| Bus-R-5 | Decrease in market shares |  Possible | Meaning that the competition is intensified, the costs are risen. Which would hurt both the profitability and competitive positions. | Moderate
| Bus-R-6 | Lawsuits |  Rare | Getting sued is damaging to our reputation. It can also come with a substantial financial loss. | Insignificant

* * *

## **Technical Risks and Severity**
| ID | Technical Risk | Likelihood | Bus-Mkt | Bus-Users | Bus-Val |
| ---- | ------------- | ----------- |---|---|---|
| Tech-R-1 | Returning incorrect data| Low |  |  |  |
| Tech-R-2 | Getting hacked| Likely |  |  |  |
| Tech-R-3 | The developers are inexperienced| Very likely |  |  |  |
| Tech-R-4 | The app could be poorly designed or outdated | Moderate |  |  |  |
| Tech-R-5 | Testing is insufficient to cover requirements | High |  |  |  |
| Tech-R-6 | Unreliable Data Storage  | Moderate |  |  |  |
| Tech-R-7 | Poor authentication & authorization | Low |  |  |  |
| Tech-R-8 | Unintended data leakage | Moderate |  |  |  |

* * *

## **Initial Architecture**