* Maven repository contains all the jars, libraries, plugins, and other project specific artifacts, that maven uses to support the developers
* There are three types of repositories that maven uses:
* * Local
* * Remote
* * Central
### Local Repository
* It is repository in user's local machine, it is created when user executes any maven command
* Maven automatically downloads the dependencies in local machine that are required for the project
### Central Repository
* This is repository provided by the Maven community
* Most of the dependencies are fetched to the local machine from the central repository
### Remote Repository
* This repository is used, when maven is unable to find dependencies in the central repository also
* Whenever maven is unable to find dependencies in the central repo, it gives error and it provides concept of Remote Repository, which is developer's own custom repository containing required libraries or other project jars.