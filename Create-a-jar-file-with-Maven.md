# General Steps
* HelloWorld.java --> HelloWorld.class (compiled java program results in .class)
* HelloWorldTest.java --> HelloWorldTest.java
* Run tests
* Create jar

### You just need to go to your project and execute ```maven install``` it will create jar file inside target directory. Make sure packaging type of your project is ```jar```

# Maven Packaging Types in Multi-Modules 
* **Parent Pom** should always have **packaging type** pom
* **Children Poms** can have any **packaging type** such as **pom, jar, and war**
* To release final product of project execute ```maven packaging```

## Example of Releasing Jar and War file
* Suppose we have parent project named as ```Artificial Intelligence``` with packaging  type ```pom```
* It has 3 children: 
* * ```Machine Learning``` with packaging ```jar```
* * ```Deep Learning``` with packaging ```war```
* * ```Big Data``` with packaging ```pom```

* Inside ```Artificial Intelligence``` pom we would use ```modules``` tag to include all three children 
* Inside children pom, we would use ```parent``` tag with ```artifact``` and ```group Id``` to create a relation between parent and children
* To release the final product:
* * We would execute ```mvn packaging``` on parent pom with goal ```packaging``` inside eclipse. This would create ```jar``` file in ```target``` directory of ```Machine Learning``` project and ```war``` file in ```target``` of ```Deep Learning``` project. Since ```Big Data``` has packaging type ```pom``` so no file will be generated in ```target``` directory of ```Big Data```

