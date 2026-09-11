# Overview

This page provides information for ShapeChange developers.

* [Installation of the Enterprise Architect JAR](https://github.com/ShapeChange/ShapeChange/wiki/Developer-Documentation#installation-of-the-enterprise-architect-jar)
* [Integrating ShapeChange in Eclipse](https://github.com/ShapeChange/ShapeChange/wiki/Developer-Documentation#integrating-shapechange-in-eclipse)
* [Branching Strategy](https://github.com/ShapeChange/ShapeChange/wiki/Developer-Documentation#branching-strategy)
* [Unit Tests](https://github.com/ShapeChange/ShapeChange/wiki/Developer-Documentation#unit-tests)
* [Technical Documentation How-To](https://github.com/ShapeChange/ShapeChange/wiki/Developer-Documentation#technical-documentation-how-to)

# Installation of the Enterprise Architect JAR

ShapeChange can read UML models from [Sparx Enterprise Architect](http://www.sparxsystems.com) (EA) repositories. In order to do so, EA must be installed on the computer that executes ShapeChange. Note that EA is a 32bit Windows application. Each EA installation comes with an SSJavaCOM.dll, which must be installed correctly (for further details, see [the getting-started section of the technical documentation for ShapeChange](https://shapechange.github.io/ShapeChange/4.0.0/get%20started/Get_Started.html)) in order for ShapeChange to access EA repositories. The file is contained in the directory "{Sparx Systems EA installation folder}/Java API". 
That directory also contains an eaapi.jar, which provides a Java interface to the EA API. The EA API and also the interface from the eaapi.jar can change (though that is relatively rare). Consequently, a ShapeChange release is developed with a particular version of the EA API. The pom.xml specifies this dependency.

For example, the following dependency tells us that ShapeChange depends on the API from EA version 12.0, build 1214 (the current dependency is defined in the [pom.xml of the shapechange-ea module](https://github.com/ShapeChange/ShapeChange/blob/next/shapechange-ea/pom.xml)):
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
* Install a 32bit Java 21 JDK and set it as the default via the eclipse preferences. A 32bit JDK is required to access EA repositories via the EA API.
* In eclipse, open a Java perspective and right-click into the package browser. Then click "Import ...". 
* In the following "Import" dialog, choose "Existing Maven Projects" and click "Next>".
* In the following "Import Maven Projects" dialog, select the local directory into which you have cloned the ShapeChange repository as "Root Directory". The pom.xml should be listed in the "Projects" field and automatically be selected - if not, select it manually. Click "Finish".

Eclipse then imports and builds the project, automatically importing the dependencies and creating the build path.

# Branching Strategy

* `master` represents the current public release branch. Only hotfixes should be applied here. 
* `next` is the main development branch. It contains the content that will be published with the next public release. All feature updates and enhancements for the next version of ShapeChange shall be pushed to this branch. The branch is merged into the `master` branch right before a new release (the release manager is responsible to ensure that all unit tests have passed before merging).
  * NOTE: The `next` branch is also defined in the repository settings as the _default branch_, which is the "base" branch in the repository, against which all pull requests and code commits are automatically made. That is in line with the intent, that the `next` branch is the main development branch. One example where this makes a difference is the behavior of dependabot alerts, where notifications about outdated or insecure dependencies, as well as pull requests with upgrades of these dependencies, are made for the `next` branch.
* Additional feature branches can be created from the `next` branch, to separate the development of new features. When a new feature has been implemented, the feature branch shall be merged into the `next` branch. The feature branch should then be removed.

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

# Line-ending policy

ShapeChange has a line-ending policy defined for the files contained in the git repository, via the [.gitattributes](https://github.com/ShapeChange/ShapeChange/blob/next/.gitattributes) file. The effective git configuration for a local clone of the git repository should adhere to this policy. To avoid any potential conflict, the git config variable `core.autocrlf` should be set to `false`. If this variable is set to `true` on your machine, either globally or locally for the clone of the git repository, then set it to `false` locally by invoking the following commands (in your local clone of the git repository):

```
git config --local core.autocrlf false
git config --local core.safecrlf warn
```

Using `--local` avoids changing behavior for other repositories on the same machine. Because `.gitattributes` sets explicit `eol=` values, this step is mostly belt-and-suspenders for the git repository, but it keeps behavior predictable.


# Technical Documentation How-To

This section provides guidance as well as tips and tricks for maintaining the technical documentation of ShapeChange, which is located in folder `src/docs`. The technical documentation is written in AsciiDoc, and converted to HTML using Asciidoctor (the Asciidoctor Maven Plugin, to be precise).

NOTE: The Asciidoctor homepage provides a [documentation of the AsciiDoc language](https://docs.asciidoctor.org/asciidoc/latest/).

## Creating a new page

Since we do not have template files for the technical documentation (e.g. for a new transformation or target) yet, copy one of the existing pages, remove unwanted content in that copy, and start writing your own page. Do not forget to link it correctly from index.adoc.

## Reviewing page updates

In order to have a better visual representation of the pages you are writing in AsciiDoc, you can use one of the following approaches (there are certainly more ways how you could go about it):

* The eclipse IDE comes with a decent editor for adoc files, which offers an `AsciiDoc Source` view for editing your page, and a `Preview` for quickly reviewing the content of the page. The `Outline` view of eclipse provides a useful representation of the page structure, based upon the sections of the page, which you can use to navigate within the page.
* [AsciiDocFX](https://asciidocfx.com/) is a nice editor for AsciiDoc files, which provides a split screen to edit the AsciiDoc source and view the resulting page in parallel.
* You can invoke the Asciidoctor Maven Plugin to produce the HTML pages from the adoc files. Simply run the maven goal `asciidoctor:process-asciidoc` in the ShapeChange project. The plugin also has an `asciidoctor:auto-refresh` goal, which may come in handy. For more information, visit the [documentation of the Asciidoctor Maven Plugin](https://docs.asciidoctor.org/maven-tools/latest/plugin/introduction/).

## Creating section identifiers

When creating section identifiers, i.e. the `[[some_identifier]]` which can be set in AsciiDoc before a section heading, to be used in cross-references, you can use the section name as identifier, replacing spaces with an underscore.
 

## Creating cross-references

References to other sections within the documentation, either within the same page, or to another page, require the `xref` statement in asciidoc. It is a good practice to include the relative path to the page in which the reference target resides. Here are some examples (more can be found within the actual documentation, simply search there for `xref:`):

* Reference to another page: `xref:get started/Get_Started.adoc[Getting started]`
* Reference to a section within a page: `xref:./Flattener.adoc#rule-trf-cls-flatten-inheritance[rule-trf-cls-flatten-inheritance]`
  * Notice the fragment identifier in the xref-statement. The value is the section identifier assigned to the section that documents rule-trf-cls-flatten-inheritance in the Flattener documentation page.

## Including images

Images are stored within folder `src/docs/asciidoc/images`. An image can for example be included using the following AsciiDoc statement: 

`image::../images/sqlddl-relationship-mapping-with-and-without-associative-tables-enabled1.png[image]`

As we can see, the relative path to the images folder must be added to the image path.


## Generating and Updating GitHub Pages

When a ShapeChange snapshot or release is created, the current documentation will be converted to HTML and added to the release ZIP file (folder `documentation`). That way, a local copy of the documentation that is applicable for a release will be available to the ShapeChange user.

When a release is created, the documentation will be converted to HTML as part of the preparation step, i.e. after transformation but before committing, to ensure that the version number used for the conversion and the following upload to gh-pages is the release version. Speaking of upload to gh-pages: the documentation will be uploaded to a separate folder, whose name is the release version. In addition, the redirect file (index.html at root level of the gh-pages branch) will be updated as well, so that the redirect points to the new release version.

