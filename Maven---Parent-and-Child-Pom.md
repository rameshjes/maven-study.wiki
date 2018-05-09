* **Parent POM(or super POM)** is mainly used for structuring the project to **avoid redundancies or duplicate configurations** using inheritance between pom files. 
* This helps for easy maintenance in long term.

***
**Note**: **If any dependency or property is configured in both parent and child POMs with different values then the child POM value will take the priority.**
***

# Parent POM Contents
* Parent POM is declared with packaging **pom**. It is **not meant to be distributed** because it is only referenced from other projects. 
* Parent POM can be contain everything and all things can be inherited into child pom files e.g:
* * Common data such as Developer's names, SCM address, distribution management
* * Contants such as version numbers of softwares
* * Common dependencies - Instead of have same dependencies in children, we can just specify in the pom file of parent
* * Properties - Such as plugins, declarations, executions and IDS
* * Configurations and Resources

# Parent and Child POM Example
* In order to match a parent POM, Maven uses two rules:
* * There is a pom file in project's root directory or in given relative path
* * Reference from child POM file contains the same coordinates as stated in the parent POM file

* In parent pom file, we need to specify **childrentag**:
```
<modules>
<module>../children1_project_name</module>
<module>../children2_project_name</module>
</modules>
```
* In child pom file, we need to specify **parent tag**:
```
<parent>
<groupId>parent_groupId</groupId>
<artifactId>parent_artifactId</artifactId>
<version>0.0.1-SNAPSHOT</version>
<relativePath>../parent_project_name/pom.xml</relativePath>
</parent>
```