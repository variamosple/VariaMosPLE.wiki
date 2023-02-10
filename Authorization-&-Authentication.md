VariaMos uses the Google Auth service to authenticate and authorize users inside the platform, after Google authenticates a new user, this user gets registered into the VariaMos database and their user permissions are sent to the browser, these permissions are stored into the session storage for future use.

Once the application has all the permissions together with the user information, VariaMos can use it to validate which views certain users have access to.

![image](https://user-images.githubusercontent.com/698147/217992309-f21680f2-d226-4410-a59a-a61ac0459c3f.png)

## Sign Up API

Verb | POST
-- | --
URL | `/signup/`
Payload | ```{ email: 'email@email.com', name: 'John Smith' } ```
Response | ```{ user: { id: 1, name: 'John Smith' }, permissions: [ { id: 1, name: 'Settings' } ] }```

### Local Storage Management
Item | Description | Content
-- | -- | --
currentUserProfile | This item contains all the user information gathered from the Google authentication | ```{"googleId":"113994333450415707380","imageUrl":"https://lh3.googleusercontent.com/a/AEdFTp4GAuXNcCRAOZ_3vJN4MECdgxpgb0WSW4jr2PDg_A=s96-c","email":"john.smith@starmedia.com","name":"John Smith","givenName":"John","familyName":"Smith"}```
userPermissions | This item will store the user information together with the user permissions from the Database | ```{“userId”: 3, “permission”: [{"id": 1,"name": "Create languages"},{"id": 2,"name": "Aprobe languages"},{"id": 3,"name": "Create product lines"}]}```
