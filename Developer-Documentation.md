# Overview

This page provides information for ShapeChange developers.

* [Installation of the Enterprise Architect JAR](https://github.com/ShapeChange/ShapeChange/wiki/Developer-Documentation#installation-of-the-enterprise-architect-jar)
* [Integrating ShapeChange in Eclipse](https://github.com/ShapeChange/ShapeChange/wiki/Developer-Documentation#integrating-shapechange-in-eclipse)
* [Unit Tests](https://github.com/ShapeChange/ShapeChange/wiki/Developer-Documentation#unit-tests)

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

# Unit Tests

Definition and execution of unit tests for ShapeChange is somewhat special, because ShapeChange is not an API but a tool for processing application schemas defined in UML models.

The primary focus of the ShapeChange unit tests is to ensure that some kind of ShapeChange process - transformations, targets, or combinations thereof - works as expected. A unit test therefore typically consists of a ShapeChange configuration that defines this process, the UML model to use as input for the process, and reference files with the expected results. All these files can be found within the directory structure under src/test/resources. The unit test java files are contained in src/test/java - for example XMLSchemaTest.java. Run one or all of these files to execute the unit tests.

Most of the unit tests load UML models from a Sparx Systems Enterprise Architect repository. As outlined in [Integrating ShapeChange in Eclipse](https://github.com/ShapeChange/ShapeChange/wiki/Developer-Documentation#integrating-shapechange-in-eclipse), when loading from - or writing to - an EA repository, the test needs to be run with a 32bit JDK (and a system where EA is installed).

Since ShapeChange v2.9.0, there is a mechanism to improve the performance of unit tests:

All unit tests that do not write to an EA repository are tagged with `@Tag("SCXML")`. Other unit tests have tag `@Tag("EARequired")`. Tag 'SCXML' indicates that the unit test can be run with models in the ShapeChange XML (SCXML) format. This is much faster than running such tests using the original model type (EA repository, in most cases)! The necessary SCXML files (zipped, so having file extension .zip) are stored besides the original model files. The ShapeChange configuration that uses the SCXML based models is stored besides the original ShapeChange configuration, with file name suffix '_runWithSCXML'.

It is recommended that a ShapeChange developer define a unit test using UML models either stored in EA repositories or directly in SCXML. Using EA repositories has the advantage that the model can be inspected and modified easily. The ShapeChange configuration to execute the unit test shall use these models. This configuration is called _original configuration_ in the remainder of this section. The java methods to execute the unit tests shall use the original configuration (see XMLSchemaTest.java for examples).

When a unit test that loads UML models from formats other than SCXML has been developed, or its models and/or configuration has been updated, the developer needs to create/update the SCXML based resources - for both the UML models and the original ShapeChange configuration. To do so, all the developer needs to do is to run the unit test with system variable `updateOrCreateScxmlResources=true` (e.g. within the IDE, by setting the VM parameter of the unit test run configuration to `-DupdateOrCreateScxmlResources=true`). ShapeChange will then create SCXML models from the original models, and create an SCXML based ShapeChange configuration. If any such files already existed in the unit test directory, the files will be replaced by the new files.

By default, SCXML-tagged unit tests will be executed using the SCXML models derived from the original models (unless the original models are already given in SCXML format), and the ShapeChange configuration that is derived from the original configuration, and which uses the SCXML models.

NOTES:
* By setting system variable `runOriginalConfigurations` to `true`, the unit tests will be executed using the original configurations, and the original model files.
* When setting system variable `updateOrCreateScxmlResources=true`, and if the original configuration of an SCXML-tagged unit test does not already solely rely on SCXML as the format of the models that are loaded by the unit test, then:
  * For each original model defined by the configuration, where the model is not already given in SCXML format, ShapeChange will create a ShapeChange configuration to export the original model to SCXML. The new configuration is stored in folder `scxmlTmpDir` (which is created, if necessary; it is also ignored by git). The input section of the original configuration is being kept, because it defines how the model is loaded (with descriptor sources, stereotype aliases, parameters, etc). ShapeChange then executes this export configuration to create the SCXML zip file (which is first produced in the `scxmlTmpDir/export` folder, but then copied to the unit test folder).
  * ShapeChange will also create a ShapeChange configuration that uses only SCXML based models. The new configuration is created beside the original configuration, with name suffix '_runWithSCXML'.
* If the original model or original configuration changed, the SCXML based file(s) will NOT automatically be updated. The developer has to do that (by running the unit test with system variable `updateOrCreateScxmlResources=true`). The developer must commit the new/updated files together with his other changes. Also, in case that the name of the original model or configuration changes, the developer needs to ensure that the names of the corresponding SCXML based resources are also changed, or that he/she removes these resources and then has them generated anew by another run of the unit test (with system variable `updateOrCreateScxmlResources=true`).
* Using SCXML to execute unit tests provides better performance, because it avoids time-consuming loading from the original model file. This is especially true for all models stored in an EA repository. It would also allow execution of unit tests without having enterprise architect installed, and using 64bit Java. These unit tests could thus also be used in continuous integration (e.g. having SCXML-tagged unit tests performed upon each push to the ShapeChange repository).
