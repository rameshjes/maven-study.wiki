* Standard tool to used for building and management any java-based project. 
* Before Maven, **Ant** project management tool was used
* To overcome the problems of **Ant** and make task more easier for the users, Maven was introduced
* It is a software project management and comprehension tool
* It help users to handle the dependencies, build, reporting and documentation of the project
* Help users to get complete status of the project development within short passage of time
## Goal/Objectives of Maven
* Makes build process easier
* Provides uniform build system(Allows building of project using POM and a set of plugins shared by all projects using Maven)
* Provides quality project information(Quality information such as Unit test reports, dependency list, mailing lists, cross referenced sources)
* Provides guidelines for best practices development(best practices development: Keeps test source code in a separate, but parallel source tree. Uses test case naming conventions to locate and execute test. It also aims to assist in project workflow such as release mgmt. and isue tracking)
* Allows transparent migration to new features(provides easier way for Maven clients to update their installations)

## Project Object Model(POM)
* It is fundamental unit of work in Maven
* XML file that contains information about the project and configuration details used by Maven to build the project
* Normally, it is presented in the base directory of the project as **pom.xml**
* It contains default values of three directories for most of the projects
* * **Target**
* * **Source Directory** that is src/main/java
* * **Test source direcory** that is src/test/java

### What information is needed to create POM
* **Group Id** : Id of **project group**, It is unique among an organization or a project. Example: com.company.bank has all bank related projects
* **Artifact Id** : Id of **project**, It is generally name of the project. For example, consumer-banking. Along with the group id, it defines the exact location of the artifact within the repository
* **version** : It is version of the project. 
### What can be specified in POM file?
* Project dependencies
* Plugins or goals that can be executed
* Build profiles
* Description
* Developers
* Mailing lists and so on

### Super POM 
* It is Maven's default POM
* 

# Sources/References
* https://maven.apache.org/guides/mini/guide-maven-evangelism.html
* https://maven.apache.org/guides/introduction/introduction-to-the-pom.html
