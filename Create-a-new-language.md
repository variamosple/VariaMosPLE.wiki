# Requirements
* Learn about custom shapes from MxGraph [here.](https://jgraph.github.io/mxgraph/docs/manual.html)

# To create new lenguage

To begin, you must understand the structure of the language (read about language definition [here](https://github.com/mauroagudeloz/VariaMosPLE/wiki/Language-definition)). 

After that, you must enter VariaMos Web https://variamos.azurewebsites.net.

First click on Setting 

![](https://github.com/mauroagudeloz/variamos_images/blob/main/Create%20Language/CreateLanguage%201.png)

Then click on the button to create a new language.

![](https://github.com/mauroagudeloz/variamos_images/blob/main/Create%20Language/CreateLanguage%202.png)

![](https://github.com/mauroagudeloz/variamos_images/blob/main/Create%20Language/CreateLanguage%203.png)

In the create language form, you will find the following fields:  

* **Name**: In this field, you must enter the name of the language; there is a validation of existing languages; therefore, the name of your language must be unique and different from the previously created languages.

* **Language Type**: In this field, you will have available the choice of Domain, Application, or Adaptation Language; VariaMos currently support these options to generate software product lines.

* **Abstract Syntax**: In this field, the abstract syntax structure of the language must be entered in JSON format. [See abstract syntax definition](https://github.com/mauroagudeloz/VariaMosPLE/wiki/Language-definition#definition-of-abstract-syntax). 

* **Concrete syntax** : In this field, the concrete syntax structure of the language must be entered in JSON format. [See definition of concrete syntax](https://github.com/mauroagudeloz/VariaMosPLE/wiki/Language-definition#definition-of-concrete-syntax).

It should be noted that all fields are mandatory; otherwise, the platform will throw an error indicating the required fields. Likewise, the platform identifies the structure of the abstract and concrete syntax; in case of inconsistencies, the language will not be created successfully.

When all the fields are filled in, click on create.

![](https://github.com/mauroagudeloz/variamos_images/blob/main/Create%20Language/CreateLanguage%204.png)

At the end of the language creation, you will see a notification at the bottom of the page. 

![](https://github.com/mauroagudeloz/variamos_images/blob/main/Create%20Language/CreateLanguage%205.png)

**Note**: If the language creation remains in the "creating language" state, you must check that the definition of the abstract and concrete syntax are correctly defined. 

When creating a language, it will remain in "Pending" status, until the platform administrator changes its status to "Active", until this does not happen, the language will only be available in the development environment. 
