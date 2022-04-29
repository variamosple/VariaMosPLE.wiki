The restrictions are grouped in a microservice called variamos_ms_restrictions. 

To create new restrictions or modify existing ones
 
1. Download the microservice variamos_ms_restrictions from [this repository.](https://github.com/mauroagudeloz/variamos_ms_restrictions) 
1. Standardize in JSON format the constraint definition and configuration. 
1. Create an endpoint with the name of the restriction in the following folder _`variamos_ms_restrictions/src/EntryPoints/restrictionEntryPoints.ts`_
1. Create a method to process the restriction in the following folder _`variamos_ms_restrictions/src/Domain/Restriction/restrictionUseCases.ts`_ 
1. Code the logic required to process the constraint in the method created in step 4.  
1. Redeploy the microservice to the cloud.

Finally, tests must be performed to ensure that the microservice is working correctly and that the added code works with its respective configuration. 

**Note**: You can see an example of how to do this by reviewing the code created for the unique name restriction. 