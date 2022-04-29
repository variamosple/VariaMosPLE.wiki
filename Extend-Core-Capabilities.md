# Requirements

* NodeJS
* Git
* Visual Studio Code (or any other IDE)
* Learn how VariaMos works ([here](https://github.com/mauroagudeloz/VariaMosPLE/wiki/How-it-works))
* Learn how Clean Architecture works ([here](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html))

# To create new capabilities or modify existing ones in the core
 
1. Download the core VariaMosPLE from [this repository.](https://github.com/mauroagudeloz/VariaMosPLE) 
1. Open the VariaMosPLE in your IDE, the default folder name is VARIAMOSPLE-master, you can keep it or change it. 
1. On the path _`<yourPathName>/`_ execute the command `npm install`
1. On the path _`<yourPathName>/`_ execute the command `npm run start`
1. Code the necessary logic in the appropriate folders:
   * The frontend is located at `<yourPathName>/src/UI`
   * The backend is located in `<yourPathName>/src/Domain`
1. Ensure that additional capabilities are created under the clean architecture framework. 
1. To identify when the last modification was made, it is required to change the version that will be displayed in the file _`<yourPathName>/src/Infraestructure/config.json`_, the format of the version is 4.YEAR.MONTH.DAY.HOUR, for example, if you are going to perform a deployment on December 01,2021 at 20:35, you must change the version to 
 4.21.12.01.20. 
1. Execute `commit` and `git push` in the master branch to redeploy the core in the cloud. 

Finally, tests must be performed to ensure that the core is working correctly and that the added code works with its respective configuration. 

**Note**: The solution is implemented under the clean architecture framework. Additional capabilities must be created under this same structure.