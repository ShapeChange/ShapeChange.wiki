# Overview

This page provides information for ShapeChange developers.

# Installation of the Enterprise Architect JAR

ShapeChange can read UML models from [Sparx Enterprise Architect](http://www.sparxsystems.com) (EA) repositories. In order to do so, EA must be installed on the computer that executes ShapeChange. Note that EA is a 32bit Windows application. Each EA installation comes with an SSJavaCOM.dll, which must be installed correctly (for further details, see http://shapechange.net/get-started/) in order for ShapeChange to access EA repositories. The file is contained in the directory "{Sparx Systems EA installation folder}/Java API". 
That directory also contains an eaapi.jar, which provides a Java interface to the EA API. The EA API and also the interface from the eaapi.jar can change (though that is relatively rare). Consequently, a ShapeChange release is developed with a particular version of the EA API. The pom.xml specifies this dependency.

For example, the following dependency tells us that ShapeChange depends on the API from EA version 12.0, build 1214:
```
  <dependency>
    <groupId>org.sparx</groupId>
    <artifactId>eaapi</artifactId>
    <version>12.0.1214</version>
  </dependency>
```

A ShapeChange release contains a particular version of the eaapi.jar file. For developing ShapeChange, however, the .jar must be installed in the local maven repository because it is not available in a public repository.

To install the eaapi.jar in your local maven repository, follow these steps:
* Open the console and switch to "{Sparx Systems EA installation folder}/Java API"
* Execute: mvn install:install-file -Dfile=eaapi.jar -DgroupId=org.sparx -DartifactId=eaapi -Dversion=12.0.1214 -Dpackaging=jar

NOTE: the "-Dversion" parameter must have the same value as the "version" element of the dependency from the pom.xml (see above). Your EA installation should match the required version. However, as the EA API does not change often, the eaapi.jar from a different EA version may also work. You can validate your setup by executing the unit tests.

# Integrating ShapeChange in Eclipse

To incorporate ShapeChange in eclipse to get coding, you can follow these steps:

* Clone the repository
* Install a 32bit Java 8 JDK and set it as the default via the eclipse preferences.
  * A 32bit JDK is required to access EA repositories via the EA API.
  * A Java 8 JDK is required for development because at least one ShapeChange target depends on Java 8, and thus the execution of the Unit Tests for this target depends on Java 8 as well. 
* In eclipse, open a Java perspective and right-click into the package browser. Then click "Import ...". 
* In the following "Import" dialog, choose "Existing Maven Projects" and click "Next>".
* In the following "Import Maven Projects" dialog, select the local directory into which you have cloned the ShapeChange repository as "Root Directory". The pom.xml should be listed in the "Projects" field and automatically be selected - if not, select it manually. Click "Finish".

Eclipse then imports and builds the project, automatically importing the dependencies and creating the build path.

