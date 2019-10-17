# Visual Recognition (VisRec) JSR #381

## Table Of Contents
* [Overview](#Overview)
* [Prerequisites](#Prerequisites)
  * [Quick Start](#Quick-Start)
* [Build Process](#Build-Process)
  * [Build File Configuration for Maven](#Build-File-Configuration-for-Maven)

# Overview
The VisRec API JSR #381 is a software development standard recognized by the Java Community Process (JCP) that simplifies and standardizes a set of APIs familiar to Java developers for classifying and recognizing objects in images using machine learning.

There are two types of Java developers that may be interested in VisRec JSR #381: application developers interested in creating apps that use the VisRec API, and library developers interested in implementing the VisRec API over a given AI/ML engine.

This document is specifically designed for application developers.  The VisRec examples use well-known “clean” datasets publicly available.  In production ML applications it is important to ensure all data go through a “data cleaning” phase to ensure correctness, consistency, and non-bias.

# Prerequisites
* Java JDK 8+ - https://www.oracle.com/technetwork/java/javase/downloads/index.html
* Git - https://git-scm.com/downloads
* Maven - https://maven.apache.org/install.html

_Note: No GPU is required._

### Quick Start
* `git clone https://github.com/JavaVisRec/jsr381-examples.git`    
* `cd jsr381-examples`   
* `mvn clean install`
* `mvn exec:java -Dexec.mainClass=jsr381.example.ImplementationExample`

# Build Process
The easiest way to build the examples (or your own applications) is to include the necessary dependencies in your Maven POM or Gradle build script for automated building.  The files that satisfy the external dependencies are typically found in popular Java repositories such as Maven Central.  Alternatively, you can manually clone and install the dependencies before proceeding to the examples.

## Build File Configuration for Maven
In your pom.xml file, add the following dependencies to the `<dependencies />` section:

```
…
<dependency>
   <groupId>javax.visrec</groupId>
   <artifactId>visrec-api</artifactId>
   <version>1.0-SNAPSHOT</version>
</dependency>
<dependency>
   <groupId>javax.visrec</groupId>
   <artifactId>visrec-ri</artifactId>
   <version>1.0-SNAPSHOT</version>
</dependency>
… 
```


