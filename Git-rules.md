There are two main branches, **_development_** and **_master_**. Guidelines are described below to specify each part in more details.
* **_Master branch_**
  * Only fully functional versions should be on the master branch. A pull request is made to the master branch from the development branch. 
  * Minor code moving and updates of documents unrelated to the code can be pushed directly to the master.
* **_Development branch_**
  * The development takes place on this branch. Every time a new feature, fix or other is being worked on a branch is created based from the development branch. When development is completed on these branches a pull request is made to the development branch.
* **_Feat branches_**
  * When ever working on a new feature a branch should be checked out from the development branch with the name feat/nameOfNewFeature. 
* **_Fix branches_**
  * When ever working on a fix a branch should be checked out from the development branch with the name fix/nameOfFixing. 
* **_Commits_**
  * Commits should be made when ever a change has been made, it should be as small as possible.
* **_Commit messages_**
  * Commit messages are important. And all commit messages have to describe every thing that was changed. They should have a descriptive title and a text describing what was changed.
* **_Pull requests_**
  * Pull requests should be reviewed by another developer before merging the branch. 