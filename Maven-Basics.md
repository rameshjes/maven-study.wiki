* Standard tool to used for building and management any java-based project. 
* Before Maven, **Ant** project management tool was used
* To overcome the problems of **Ant** such as developers has to take care of project dependencies manually. If anything gets wrong with the dependencies, then developers has to spend more time in fixing those bugs. 
* Therefore, to make task more easier for the users, Maven was introduced
* It is a software project management and comprehension tool
* It help users to handle the dependencies, build, reporting and documentation of the project
* Help users to get complete status of the project development within short passage of time

### Normal Flow of Creating Jar Files
* Suppose if we want to use project files of one project into another. For this, we need to create **jar** file
* Let's suppose we want to create jar file of project as **calculator.jar**
* * App.java >> App.class (compiled version of App.java)
* * TestApp.java >> TestApp.class (compiled version of TestApp.java)
* * Run the unit test (to ensure every function/class is tested properly)
* * Combine all class files to to a jar
* These steps takes more time, as developer has to care about the dependencies of the projects. 
* Therefore, **Ants** scripts cannot reduce work of developers.

### Convention over Configuration Defaults in Maven
Maven used **Convention** over **Configuration**, this means developers do not have to create build processes themselves. 
Furthermore, developers do not have to mention complete details of the project, as Maven has default options for the project based on standard. 
* When maven project is created, following default structure of directories is created:
* * src/main/java
* * src/test/java
* * pom.xml
* Whenever maven command is executed, first pom.xml is executed.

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
* All POMs inherit from a parent or default (despite explicitly defined or not). This base POM is known as the Super POM, and contains values inherited by default.
* Maven use the effective POM (configuration from super pom plus project configuration) to execute relevant goal. It helps developers to specify minimum configuration detail in his/her pom.xml. Although configurations can be overridden easily.
* Whenever pom.xml is created, it inherits the some dependencies from the xml file called **super POM**
* We can check the total number of dependencies in **Effective POM** tab
* Super POM contains more dependencies and more lines of code as compare to current POM, as current POM file inherits most of the dependencies from the super POM

### Maven Build Cycle
It defines all the sequences of steps that are executed in any maven project.

* validate
* compile
* test
* package
* verify
* install 
* deploy

* All these commands are executed in cycle, for suppose, if we execute **install** then all previous commands such as validate, compile, test, package, and verify are executed

### Commands for Maven Build Cycle

* To compile maven project(src/main/java) : **mvn compile** on command line, and **compile** on eclipse
* To compile test maven project (src/test/java) : **mvn test-compile** on command line, and **test-compile** on eclipse
* Above two commands, creates **target** directory
* To remove the **target directory**,  command **mvn clean** is used
* To run the junit test, command **mvn test** is used. But before you have to compile src/main and src/test

### Maven Multi-module Project

* 
 
# Sources/References
* https://maven.apache.org/guides/mini/guide-maven-evangelism.html
* https://maven.apache.org/guides/introduction/introduction-to-the-pom.html
* https://www.tutorialspoint.com/maven/maven_pom.htm