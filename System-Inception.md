## Requirements Model
Product Users
| **User** | **Description** | 
| ---- | ------------- | 
| Investigator | An Investigator is person who uses the app to take a picture of a shoe sole and use it in investigations.| 
| Developer | A Developer is a person who can add additional information. Improve the functionality of the app. They can also modify an existing app. A developer too could use the app for free, however, there is no real need for it. An investigator, however, is not a Developer. | 

* * *

## Backlog
|**Label**                                  |  **User Story**   |
|----------------|:--------------------:|
| Take Pictures | *As an Investigator* |
| Save Data | *As an Investigator* |
| Share Data | *As an Investigator* |
| Contact shoe companies | *As an Investigator* |
| View information | *As an Investigator* |
| Stylizing | *As an Investigator* |
| Modify sources  | *As a Developer* |

## Use Case Diagram
The following diagram provides a graphical depiction of the Trace App requirement model. The requirements/What the user can do: in this model are represented using the white background. The purple represents the constrains the user might experience during the process of using the application. Lastly, orange is meant to show the risk/security issues we would need to work on.

![Trace - User Diagram (2)](https://user-images.githubusercontent.com/60157378/159822028-51b1f786-9edb-4e18-bcc9-7bd4ddf9763e.jpg)

## Technology Plan

|Technology                                  |  Experience Rating   |
|--------------------------------------------|:--------------------:|
|**Phone App Technologies**                  |                      |
|   iOS                                      |None                  |
|   Android                                  |None                  |
|**Application & Web Development**           |                      |
|   SQL                                      |Tutorial              |
|   Electron                                 |Tutorial              |
|   React Native                             |Small Scale           |
|   BootStrap Framework                      |Tutorial              |
|   JavaScript                               |Extensive             |

 * * *

## Effort Estimation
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

## Effort Calculation 
| PROD | Obj Points | Formula | Result
| ----- | -------| --------- | ------- |
| Low (7) | 108 | (108 - (1-0)/100)/7 | 15.4 PM

* * *

## Business Goals
| ID | Business Goal | Description |
| ---- | ------------- | ----------- |
| Bus-Usrs | Reputation | The goal is to build a reputation that allows our customers to use our app with trust
| Bus-Usrs | Increase Networking with our Partners | Working with others to provide a better service
| Bus-Usrs | Expand Product Services | Having our app do more
| Bus-Usrs | Generating Revenue| We plan to make it free at first to spread out name and then when it get more popularity , it will be converted into a paid Service
| Bus-Val | Using Cheaper Systems | This will allow us to worry less about cost. However, the reputation should be good of the systems we are using

* * *

## Business Risks
| ID | Business Risk | Description |
| ---- | ------------- | ----------- |
| Bus-R-1 | Database Breaches | Any possible release of customer data within our databases
| Bus-R-2 | Financial losses | Losses due to economic downturns or even bankruptcy.
| Bus-R-3 | Loss of customers | Loss of any major investing customers. 
| Bus-R-4 | Damage to workspace | Natural disasters, floods, fires, etc. 
| Bus-R-5 | Decrease in market shares | Any decrease in market shares due to new competitors or products that enter the market. 
| Bus-R-6 | Lawsuits | Any lawsuits that could arise from unhappy customers or faulty products.  

* * *

## Business Risk Ratings
| ID | Business Risk | Likelihood | Impact | Severity |
| -------| ------------- | ----------- |----------- |----------- |
| Bus-R-1 | Database Breaches |  Likely | There would be a breach in the privacy of the users. This would reduce the confidence people had in using the app. It could also put people in danger. | Major
| Bus-R-2 | Financial losses |  Unlikely | We would lose money. This could result in us going bankrupt. | Minor
| Bus-R-3 | Loss of customers |  Unlikely | Due to lack of trust we could lose customers and that could also happen if we had bad reputation. Perhaps might be complicated to use. | Minor
| Bus-R-4 | Damage to workspace |  Likely |  It would result in a disruption of service and operations. It would also result in a financial loss to fix the damage | Major
| Bus-R-5 | Decrease in market shares |  Possible | Meaning that the competition is intensified, the costs are risen. Which would hurt both the profitability and competitive positions. | Moderate
| Bus-R-6 | Lawsuits |  Rare | Getting sued is damaging to our reputation. It can also come with a substantial financial loss. | Insignificant

* * *

## Technical Risks
| ID | Technical Risk | Likelihood |
| ---- | ------------- | ----------- |
| Tech-R-1 | Returning incorrect data| Low
| Tech-R-2 | Getting hacked| Likely
| Tech-R-3 | The developers are inexperienced| Very likely
| Tech-R-4 | The app could be poorly designed or outdated | Moderate
| Tech-R-5 | Testing is insufficient to cover requirements | High
| Tech-R-6 | Unreliable Data Storage  | Moderate
| Tech-R-7 | Poor authentication & authorization | Low
| Tech-R-8 | Unintended data leakage | Moderate

* * *

## Technical Risk Severity
| ID          |  Technical Risk       | Bus-MKt | Bus-Users | Bus-Val |
|------------------------------------|---------|-----------|-------- |
|   Tech-R-1 | None                  |  TODO   |  TODO     |   TODO  
|   Tech-R-2 | None                  |  TODO   |  TODO     |   TODO  
|   Tech-R-3 | Tutorial              |  TODO   |  TODO     |   TODO  
|   Tech-R-3 | Tutorial              |  TODO   |  TODO     |   TODO  
|   Tech-R-5 | Small Scale           |  TODO   |  TODO     |   TODO  
|   Tech-R-6 | Tutorial              |  TODO   |  TODO     |   TODO  
|   Tech-R-7 | Extensive             |  TODO   |  TODO     |   TODO  
| Tech-R-8   |                       |  TODO   |  TODO     |   TODO  
* * *
## Initial Architecture