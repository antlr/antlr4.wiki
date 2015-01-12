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

this seems to create jars but I'm not sure where.

```bash
mvn package -Dmaven.test.skip=true
```

it looks like a created 4.3 jars when in fact they wanted to use the 4.3 from maven central. hmm...

```
maniac:;33mmaster:~/antlr/code/antlr4 $ -name '*.jar'|grep antlr4
./antlr4-maven-plugin/target/antlr4-maven-plugin-4.3.jar
./dist/antlr4-4.5-complete.jar
./dist/antlr4-4.5.jar
./out/Annotations/antlr4-annotations-4.3-sources.jar
./runtime/Java/target/antlr4-runtime-4.3.jar
./runtime/JavaAnnotations/target/antlr4-annotations-4.3.jar
./tool/target/antlr4-4.3.jar
```

ok, mvn install works.  it looks like it creates the appropriate 4.5 jars now that I'm using the correct versions in pom.xml. I have created branch freshen-maven.