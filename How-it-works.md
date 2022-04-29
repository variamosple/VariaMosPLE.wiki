
## Architectural drivers

The following is a description of the quality attributes with their respective order of priority and the reason why they were chosen. It should be clarified that the architectural drivers are selected to satisfy and promote compliance with the scope, business context, constraints and specifications of the system.

![ArchitecturalDrivers](https://github.com/mauroagudeloz/variamos_images/blob/main/Architecture/Architectural%20drivers.png)

## Technological Stack

![Technological Stack](https://github.com/mauroagudeloz/variamos_images/blob/main/Architecture/Technological%20Stack.png)

## Technical architecture
The technical architecture is composed of:

![Cloud Architecture](https://github.com/mauroagudeloz/variamos_images/blob/main/Architecture/Architectural%20Cloud.png)

The entire VariaMos infrastructure is deployed in Azure, app service resources such as web server and azure data base for postgresql are used for information persistence.

### Clean Architecture
Each component is built with clean architecture principles, incorporating the following structure: 

![Clean architecture](https://github.com/mauroagudeloz/variamos_images/blob/main/Architecture/Microservices%20CA.png)

### Continuous integration and deployment strategy
The integration and continuous deployment strategy is based on the github tool, action workflows are used to synchronize with dockerhub and Azure to immediately execute the deployment when committing to the master branch.

### Data base model
The data model is composed of a table for the languages, a table for the external functions, a set of tables for the RBAC model management and a set of tables for the management of the user projects. 

![Data base model](https://github.com/mauroagudeloz/variamos_images/blob/main/Architecture/DBModel.png)

## Architecture extension points

### External function 

* **Database**: VariaMos has a database that stores the structure of the languages that are incorporated by each member of the community, this structure has an autonomous interpretation from the frontend that allows extensibility in a fast and agile way.  
microservices 
* **External functions**: Each language has the ability to establish standard communications with any API, created in any language, as long as it is a REST type communication through http/s. You can create external functions [here.](https://github.com/mauroagudeloz/VariaMosPLE/wiki/External-Function)


## Functional features

### Transactional workflow  

The following is an illustration of the transactional flow of some of the VariaMos functionalities. 

![](https://github.com/mauroagudeloz/VariaMosPLE/blob/master/src/Addons/images/ProposedSolution.png)

### Definition of the project tree

In VariaMos the creation of several product lines is enabled, which in turn includes domain and application engineering, within each application engineering the creation of N applications is allowed and in turn, within each application N adaptations. 

![LPS](https://github.com/mauroagudeloz/variamos_images/blob/main/Architecture/LPS.Project.png)
