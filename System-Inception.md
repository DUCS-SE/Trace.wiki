### Use Case Diagram
The following diagram provides a graphical depiction of the Trace App requirement model. The requirements/What the user can do: in this model are represented using the white background. The purple represents the constrains the user might experience during the process of using the application. Lastly, orange is meant to show the risk/security issues we would need to work on.

![Trace - User Diagram (2)](https://user-images.githubusercontent.com/60157378/159822028-51b1f786-9edb-4e18-bcc9-7bd4ddf9763e.jpg)

## Technology Plan

|Technology                                  |  Experience Rating   |
|--------------------------------------------|:--------------------:|
|**Phone App Technologies**                  |                      |
|   iOS                                      |None                  |
|   Android                                  |Tutorial              |
|   Cordova                                  |Small Scale           |
|   Flutter                                  |None                  |
|   React Native                             |None                  |
|**Map Technologies **                       |                      |
|   Google Maps                              |Tutorial              |
|   Microsoft Bing Maps                      |None                  |
|   OpenLayers                               |None                  |
|   OpenStreetMap                            |None                  |
|**Application & Web Development**           |                      |
|   Java                                     |Extensive             |
|   Swift                                    |None                  |
|   HTML 5                                   |Moderate              |
|   Javascript                               |Moderate              |
|   JQuery Mobile                            |Small Scale           |
|   BootStrap Framework                      |Tutprial              |
|   Iconic Framework                         |None                  |
|**Web Server Scripting**                    |                      |
|   PHP                                      |Small Scale           |
|   Node.js                                  |Small Scale           |

 * * *

### Effort Estimation
|Screen/Report | Complexity | Obj Points | Notes |
| ---- | ------------- | ----------- | --------------- |
| Taking/Uploading a picture of a footprint | Medium | 12 | Needs to access the camera and the gallery
| Searching a database | Difficult | 13 | It needs to access a database that might not exist
| Saving the results | Simple | 11 | It needs to save the results to a file in the memory so they can be viewed later
| Sending the results to others | Medium | 12 | It needs to be able to send a file with the results to other investigators. Requires sending data.
|Partial results | Medium | 12 | Giving the closest match from the database if there is not a 100% one.
| Reading results | Simple | 11 | Displaying data on the screen.
| Contacting the company that made the shoe, or the store that sold it | Medium | 12 |Requires queries and API calls

### Effort Calculation (Probably needs to be changed)
| PROD | Obj Points | Formula | Result
| ----- | -------| --------- | ------- |
| Low (7) | 83 | (83 * (1-0)/100)/7 | .12 PM


### Business Goals
| ID | Business Goal | Description |
| ---- | ------------- | ----------- |
| Bus-Usrs | Reputation | The goal is to build a reputation that allows our customers to use our app with trust
| Bus-Usrs | Increase Networking with our Partners | Info Here
| Bus-Usrs | Expand Product Services | Info Here
| Bus-Usrs | Generating Revenue| We plan to make it free at first to spread out name and then when it get more popularity , it will be converted into a paid Service
| Bus-Usrs | Info Here | Info Here
| Bus-Val | Using Cheaper Systems | This will allow us to worry less about cost. However, the reputation should be good of the systems we are using

### Business Risks
| ID | Business Risk | Description |
| ---- | ------------- | ----------- |
| Bus-R-1 | Database Breaches | Any possible release of customer data within our databases
| Bus-R-2 | Financial losses | Losses due to economic downturns or even bankruptcy.
| Bus-R-3 | Loss of customers | Loss of any major investing customers. 
| Bus-R-4 | Damage to workspace | Natural disasters, floods, fires, etc. 
| Bus-R-5 | Decrease in market shares | Any decrease in market shares due to new competitors or products that enter the market. 
| Bus-R-6 | Lawsuits | Any lawsuits that could arise from unhappy customers or faulty products.  

### Business Risk Ratings
| ID | Business Risk | Likelihood | Impact | Severity |
| -------| ------------- | ----------- |----------- |----------- |
| Bus-R-1 | Info here |  Info Here | Info here | Info Here
| Bus-R-2 | Info here |  Info Here | Info here | Info Here
| Bus-R-3 | Info here |  Info Here | Info here | Info Here
| Bus-R-4 | Info here |  Info Here | Info here | Info Here
| Bus-R-5 | Info here |  Info Here | Info here | Info Here
| Bus-R-6 | Info here |  Info Here | Info here | Info Here

### Technical Risks
| ID | Technical Risk | Likelihood |
| ---- | ------------- | ----------- |
| Tech-R-1 | Returning incorrect data| Info Here
| Tech-R-2 | Getting hacked| Info Here
| Tech-R-3| The developers are inexperienced| Info Here
| Tech-R-4 | Info Here | Info Here
| Tech-R-5 | Info Here | Info Here