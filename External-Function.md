# Requirements

* Postman (or any other for using APIs)
* Learn how VariaMos works ([here](https://github.com/mauroagudeloz/VariaMosPLE/wiki/How-it-works))
* Learn how Clean Architecture works ([here](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html))

# To create new external functions

In order to create external functions you must take the following into consider:

1. Create a microservice under the REST standard
   * You can use any programming language.
   * You can use clean architecture. 

1. Identify the id of the language to which you will assign the external function. You can find the language id by following these steps
   * Enter the site https://variamos.azurewebsites.net.
   * First click on Setting
![](https://github.com/mauroagudeloz/variamos_images/blob/main/Create%20ExternalFunction/CreateExtF%201.png)
   * Select language
![](https://github.com/mauroagudeloz/variamos_images/blob/main/Create%20ExternalFunction/CreateExtF%202.png)
   * Click on Update Language
![](https://github.com/mauroagudeloz/variamos_images/blob/main/Create%20ExternalFunction/CreateExtF%203.png)
   * Identify the id of the language 
![](https://github.com/mauroagudeloz/variamos_images/blob/main/Create%20ExternalFunction/CreateExtF%204.png)

1. Use postman and create a new request with the following specification.

   * Assign the `POST` method.
   * Assign this URL `https://variamos-ms-languages.azurewebsites.net/languages/:languageId/externalfunctions`.
   * In parameters, assign the ID of the language you identified in step 2.
   * In body, set the following
      * Allowable values in resulting action: `download` or `showonscreen`
```json
{
    "transactionId": "<id>",
    "data": {
        "name": "<nameOfExternalFunction>",
        "label": "<labelOfExternalFunction>",
        "url": "<URLOfExternalFunction>",
        "header": {},
        "resulting_action": "<ResultingActionOfExternalFunction>",
        "language_id": "<languageId>"
    }
}
```
*By default, the VariaMos core will send in the request the json definition of the project and the id of the selected model. 
 
4. To finish click on send for create new external function.
5. Make sure your microservice is public so that VariaMos can access it. 

**Note**: When adding a new deployment artifact to the VariaMos architecture, register the port used and make sure not to use a port that is already registered.  To view and register the used ports click [here](https://github.com/mauroagudeloz/VariaMosPLE/wiki/Ports-used-in-the-deployment-architecture). 

# To visualize a complete example: 

![](https://github.com/mauroagudeloz/variamos_images/blob/main/Create%20ExternalFunction/CreateExtF%205.png)

![](https://github.com/mauroagudeloz/variamos_images/blob/main/Create%20ExternalFunction/CreateExtF%206.png)

![](https://github.com/mauroagudeloz/variamos_images/blob/main/Create%20ExternalFunction/CreateExtF%207.png)