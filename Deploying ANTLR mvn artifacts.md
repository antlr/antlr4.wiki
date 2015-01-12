This page explains how to create maven artifacts and deploy them to maven central. It includes information about creating the maven plug-in as well.

[Sonatype doc](http://central.sonatype.org/pages/ossrh-guide.html).

Good god. I needed a huge number of libraries to get the plug-in to compile but it does compile

I needed maven-3.2.5/*, maven-plugin-annotations-3.4, plexus-build-api-0.0.7.jar, plexus-compiler-api-1.5.3.jar

wow.  okay, by typing mvn compile, I was able to get the tool to build after I set to version 4.3 in all of the poms because that is the only version up at sonatype.

```xml
    <modelVersion>4.0.0</modelVersion>
    <groupId>org.antlr</groupId>
    <artifactId>antlr4-master</artifactId>
    <version>4.3</version>
    <packaging>pom</packaging>
```
