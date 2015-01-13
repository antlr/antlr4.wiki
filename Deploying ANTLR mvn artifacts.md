This page explains how to create maven artifacts and deploy them to maven central. It includes information about creating the maven plug-in as well.

First, here is where I was [granted permission to push](https://issues.sonatype.org/browse/OSSRH-4789).

[Sonatype doc](http://central.sonatype.org/pages/ossrh-guide.html).

# Install locally

To test that I can submit a jar without having to build using maven, I did an install. First

```bash
$ ./bild.py clean
$ ./bild.py mkjar
$ ./bild.py mksrc
$ ./bild.py mkdoc
$ ./bild.py install
```

which copies everything over to the usual maven cache area.  We get this:

```bash
$ tree /Users/parrt/.m2/repository/org/antlr/antlr4*
/Users/parrt/.m2/repository/org/antlr/antlr4
├── 4.5-SNAPSHOT
│   ├── _remote.repositories
│   ├── antlr4-4.5-SNAPSHOT-javadoc.jar
│   ├── antlr4-4.5-SNAPSHOT-javadoc.jar.md5
│   ├── antlr4-4.5-SNAPSHOT-javadoc.jar.sha1
│   ├── antlr4-4.5-SNAPSHOT-sources.jar
│   ├── antlr4-4.5-SNAPSHOT-sources.jar.md5
│   ├── antlr4-4.5-SNAPSHOT-sources.jar.sha1
│   ├── antlr4-4.5-SNAPSHOT.jar
│   ├── antlr4-4.5-SNAPSHOT.jar.md5
│   ├── antlr4-4.5-SNAPSHOT.jar.sha1
│   ├── antlr4-4.5-SNAPSHOT.pom
│   ├── antlr4-4.5-SNAPSHOT.pom.md5
│   ├── antlr4-4.5-SNAPSHOT.pom.sha1
│   ├── maven-metadata-local.xml
│   ├── maven-metadata-local.xml.md5
│   └── maven-metadata-local.xml.sha1
├── maven-metadata-local.xml
├── maven-metadata-local.xml.md5
└── maven-metadata-local.xml.sha1
/Users/parrt/.m2/repository/org/antlr/antlr4-runtime
├── 4.5-SNAPSHOT
│   ├── _remote.repositories
│   ├── antlr4-runtime-4.5-SNAPSHOT-javadoc.jar
│   ├── antlr4-runtime-4.5-SNAPSHOT-javadoc.jar.md5
│   ├── antlr4-runtime-4.5-SNAPSHOT-javadoc.jar.sha1
│   ├── antlr4-runtime-4.5-SNAPSHOT-sources.jar
│   ├── antlr4-runtime-4.5-SNAPSHOT-sources.jar.md5
│   ├── antlr4-runtime-4.5-SNAPSHOT-sources.jar.sha1
│   ├── antlr4-runtime-4.5-SNAPSHOT.jar
│   ├── antlr4-runtime-4.5-SNAPSHOT.jar.md5
│   ├── antlr4-runtime-4.5-SNAPSHOT.jar.sha1
│   ├── antlr4-runtime-4.5-SNAPSHOT.pom
│   ├── antlr4-runtime-4.5-SNAPSHOT.pom.md5
│   ├── antlr4-runtime-4.5-SNAPSHOT.pom.sha1
│   ├── maven-metadata-local.xml
│   ├── maven-metadata-local.xml.md5
│   └── maven-metadata-local.xml.sha1
├── maven-metadata-local.xml
├── maven-metadata-local.xml.md5
└── maven-metadata-local.xml.sha1
```

Looks fine and so now we have to get it up to maven central.

# Deploy snapshot

## Remove old snapshots

Go to [sonatype view repos](https://oss.sonatype.org/#view-repositories) and put `https://oss.sonatype.org/content/repositories/snapshots` into the search box to find the repository. click on the repository that comes up and then type `org/antlr/antlr4...` into the search box in the pane below. It should show you all of the artifacts and then you can right-click and delete stuff.

## Deploying jars built from bild.py

TODO:

- [x] copy dev stuff from root pom to tool and runtime poms
- [ ] remove antlr4/pom.xml
- [ ] notify poeople we don't use annotations and no jar

Any version with -SNAPSHOT in it is not a stable release. 

First we need to set up authentication in `~/.m2/settings.xml`.  It should minimally have the following:

```bash
$ vi settings.xml
<settings>
  <servers>
    <server>
      <id>ossrh</id> <!-- this is the repository id you must use for the deploy -->
      <username>parrt</username>
      <password>####</password>
    </server>
  </servers>
</settings>
```

```bash
# must correspond to <id>ossrh</id> in settings.xml
$ mvn deploy:deploy-file -Durl=https://oss.sonatype.org/content/repositories/snapshots \
                       -DrepositoryId=ossrh \
                       -Dfile=/Users/parrt/antlr/code/antlr4/dist/antlr4-4.5-SNAPSHOT-complete.jar \
                       -Dsources=/Users/parrt/antlr/code/antlr4/dist/antlr4-4.5-SNAPSHOT-complete-javadoc.jar \
                       -Djavadoc=/Users/parrt/antlr/code/antlr4/dist/antlr4-4.5-SNAPSHOT-complete-sources.jar \
                       -DgroupId=org.antlr \
                       -DartifactId=antlr4 \
                       -Dversion=4.5-SNAPSHOT \
                       -Dpackaging=jar \
                       -DpomFile=/Users/parrt/antlr/code/antlr4/tool/pom.xml \
                       -DuniqueVersion=true \
                       -DgeneratePom=false
...
Uploaded: https://oss.sonatype.org/content/repositories/snapshots/org/antlr/antlr4-master/4.5-SNAPSHOT/antlr4-master-4.5-20150113.015645-2.jar (1892 KB at 1740.6 KB/sec)
```

Holy crap! It worked! Do it for the runtime now:

```bash
$ mvn deploy:deploy-file -Durl=https://oss.sonatype.org/content/repositories/snapshots \
                       -DrepositoryId=ossrh \
                       -Dfile=/Users/parrt/antlr/code/antlr4/dist/antlr4-4.5-SNAPSHOT.jar \
                       -Dsources=/Users/parrt/antlr/code/antlr4/dist/antlr4-4.5-SNAPSHOT-javadoc.jar \
                       -Djavadoc=/Users/parrt/antlr/code/antlr4/dist/antlr4-4.5-SNAPSHOT-sources.jar \
                       -DgroupId=org.antlr \
                       -DartifactId=antlr4-runtime \
                       -Dversion=4.5-SNAPSHOT \
                       -DpomFile=/Users/parrt/antlr/code/antlr4/runtime/Java/pom.xml \
                       -DuniqueVersion=true \
                       -Dpackaging=jar \
                       -DgeneratePom=false
...
Uploaded: https://oss.sonatype.org/content/repositories/snapshots/org/antlr/antlr4-runtime/4.5-SNAPSHOT/antlr4-runtime-4.5-20150113.015947-1.jar (372 KB at 357.5 KB/sec)
...
```

Wow. It sticks stuff here:

```
https://oss.sonatype.org/content/repositories/snapshots/org/antlr/antlr4-master/4.5-SNAPSHOT/
https://oss.sonatype.org/content/repositories/snapshots/org/antlr/antlr4-runtime/4.5-SNAPSHOT/
```

I'm trying this now:

```bash
$ mvn -Dmaven.install.skip=true \
      -Dmaven.test.skip=true \
      -Dmaven.compile.skip=true \
      -Dmaven.package.skip=true \
      -DrepositoryId=ossrh \
      -Durl=https://oss.sonatype.org/content/repositories/snapshots deploy
```

but I get that authorization problem again even after I set the repository ID:

```bash
Failed to transfer file: https://oss.sonatype.org/content/repositories/snapshots/org/antlr/antlr4-master/4.5-SNAPSHOT/antlr4-master-4.5-20150113.045849-3.pom. Return code is: 401, ReasonPhrase:Unauthorized.
```



# Manual (non bild.py) install to .m2

Ok, so I will stick with the dist dir.

```bash
$ rm -rf ~/.m2/repository/org/antlr/antlr4*
$ cd /tmp
$ mvn install:install-file \
 -Dfile=/Users/parrt/antlr/code/antlr4/dist/antlr4-4.5-SNAPSHOT-complete.jar \
 -Dversion=4.5-SNAPSHOT \
 -DgeneratePom=true \
 -DgroupId=org.antlr \
 -DartifactId=antlr4-master \
 -Dpackaging=jar
[INFO] Scanning for projects...
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Build Order:
[INFO] 
[INFO] ANTLR 4
[INFO] ANTLR 4 Runtime Annotations
[INFO] ANTLR 4 Runtime
[INFO] ANTLR 4 Tool
[INFO] ANTLR 4 Maven plugin
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building ANTLR 4 4.5-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] --- maven-install-plugin:2.3.1:install-file (default-cli) @ antlr4-master ---
[INFO] Installing /Users/parrt/antlr/code/antlr4/dist/antlr4-4.5-SNAPSHOT-complete.jar to /Users/parrt/.m2/repository/org/antlr/antlr4-master/4.5-SNAPSHOT/antlr4-master-4.5-SNAPSHOT.jar
[INFO] Installing /var/folders/kg/rssn5crj5630ncbrjfgw8w_80000gn/T/mvninstall1942532678594453416.pom to /Users/parrt/.m2/repository/org/antlr/antlr4-master/4.5-SNAPSHOT/antlr4-master-4.5-SNAPSHOT.pom
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Summary:
[INFO] 
[INFO] ANTLR 4 ........................................... SUCCESS [0.219s]
[INFO] ANTLR 4 Runtime Annotations ....................... SKIPPED
[INFO] ANTLR 4 Runtime ................................... SKIPPED
[INFO] ANTLR 4 Tool ...................................... SKIPPED
[INFO] ANTLR 4 Maven plugin .............................. SKIPPED
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 0.959s
[INFO] Finished at: Mon Jan 12 20:15:31 PST 2015
[INFO] Final Memory: 7M/20M
[INFO] ------------------------------------------------------------------------
$ 
```

That seems to work and without using a pom file. (I jumped up to the `tmp` dir notice).  Ok, now for the runtime:

```bash
$ mvn install:install-file \
 -Dfile=/Users/parrt/antlr/code/antlr4/dist/antlr4-4.5-SNAPSHOT.jar \
 -Dversion=4.5-SNAPSHOT \
 -DgeneratePom=true \
 -DgroupId=org.antlr \
 -DartifactId=antlr4-runtime \
 -Dpackaging=jar
[INFO] Scanning for projects...
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Build Order:
[INFO] 
[INFO] ANTLR 4
[INFO] ANTLR 4 Runtime Annotations
[INFO] ANTLR 4 Runtime
[INFO] ANTLR 4 Tool
[INFO] ANTLR 4 Maven plugin
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building ANTLR 4 4.5-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] --- maven-install-plugin:2.3.1:install-file (default-cli) @ antlr4-master ---
[INFO] Installing /Users/parrt/antlr/code/antlr4/dist/antlr4-4.5-SNAPSHOT.jar to /Users/parrt/.m2/repository/org/antlr/antlr4-runtime/4.5-SNAPSHOT/antlr4-runtime-4.5-SNAPSHOT.jar
[INFO] Installing /var/folders/kg/rssn5crj5630ncbrjfgw8w_80000gn/T/mvninstall8348667768605639723.pom to /Users/parrt/.m2/repository/org/antlr/antlr4-runtime/4.5-SNAPSHOT/antlr4-runtime-4.5-SNAPSHOT.pom
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Summary:
[INFO] 
[INFO] ANTLR 4 ........................................... SUCCESS [0.230s]
[INFO] ANTLR 4 Runtime Annotations ....................... SKIPPED
[INFO] ANTLR 4 Runtime ................................... SKIPPED
[INFO] ANTLR 4 Tool ...................................... SKIPPED
[INFO] ANTLR 4 Maven plugin .............................. SKIPPED
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 0.980s
[INFO] Finished at: Mon Jan 12 20:17:12 PST 2015
[INFO] Final Memory: 7M/20M
[INFO] ------------------------------------------------------------------------
```

# Old crap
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

Ok, during development you set the version to 4.5-SNAPSHOT and you can keep deploying that all you want to get the latest and greatest to people out on the web. change it to 4.5 when you want to do a full release. Here are the pom.xml files to change:

```bash
$ find . -name pom.xml
./antlr4-maven-plugin/pom.xml
./pom.xml
./runtime/Java/pom.xml
./runtime/JavaAnnotations/pom.xml
./tool/pom.xml
```

E.g., `version>4.5-SNAPSHOT</version>`

The other thing to keep in mind is that ANTLR needs to build itself in the previous version. at this time only 4.3 is at maven central and so it's easiest just to manually specify that. Look for dependencies like this:


```xml
        <dependency>
            <groupId>org.antlr</groupId>
            <artifactId>antlr4-runtime</artifactId>
            <version>4.3</version>
            <scope>compile</scope>
        </dependency>
        <dependency>
            <groupId>org.antlr</groupId>
            <artifactId>antlr4-annotations</artifactId>
            <version>4.3</version>
            <scope>compile</scope>
        </dependency>
```

$ mvn install -Dmaven.test.skip=true