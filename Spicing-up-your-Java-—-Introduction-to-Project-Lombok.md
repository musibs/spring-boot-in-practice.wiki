# Overview

Java is no doubt one of the most dominating programming languages of all time. However, it is often criticized for its verbose nature. For example, in the classic JavaBeans style, we manually need to add /generate no-arg/all-args constructors and getter, setters, toString for our properties. Though most modern IDEs provide an automated way to generate these boilerplate codes from the properties, it is still a manual activity.

In this article, we will shed some light on project Lombok. It is a Java library that automatically plugs into the editor and to the build tools to generate these boilerplate codes for us with the help of annotations.

# Setting Up
## Download
Browse to https://projectlombok.org/download and download the Lombok jar.

## Configure Lombok in Eclipse and Spring Tool Suite
Once downloaded, double click on lombok.jar. This will open up the following window:-
Img 1

Initially, it will try to scan the IDEs and automatically list down the IDEs as shown below:-
Img2 

In case if does not list down, click Specify location option and select your IDE and click Install/Update:-
Img 3

Post-installation, we should be viewing the following screen:-
Img 4

## Configure Lombok in Intellij IDEA
Lombok uses the Java annotation processing tool (APT) to process the annotations. However, in IDEA annotation processing is not enabled by default and requires to be configured.
Create a new maven project in IDEA and do the following:-
1. Browse to Settings > Build, Execution, Deployment > Compiler > Annotation Processors and select your project
2. Do the following:-
* Check Enable annotation processing box
* Select Obtain processors from the project classpath
3. Click Plugins and select Marketplace and search lombok
Img
Click Lombok. And then click Install and then click Restart IDE. This will install the Lombok plugin in IDEA.

## Maven project set up
Now that we have installed Lombok, we need to add lombok.jar in our classpath. We will use Lombok maven dependency in our maven project. In case you want to continue with a traditional Java project, add lombok.jar in the classpath. In this article, we will use Maven.
Create a new maven project and add the following dependency:-

```xml
<dependency>
<groupId>org.projectlombok</groupId>
<artifactId>lombok</artifactId>
<version>1.18.10</version>
<scope>provided</scope>
</dependency>
```
