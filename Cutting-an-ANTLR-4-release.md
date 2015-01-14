# Cutting Release Candidate

* create a release candidate tag 4.x-rc-1.

* create a pre-release release at github; [Example 4.5-rc-1](https://github.com/antlr/antlr4/releases/tag/4.5-rc-1)

* make sure bilder.py is right version before ./bild.py

## Bump version to 4.x

Edit the repository looking for 4.5 or whatever and update it. The version will be 4.5 but when copying the jars to the website below you will rename them to be a release candidate. Bump version in:

 * antlr4-maven-plugin/pom.xml
 * bild.py
 * runtime/Java/pom.xml
 * runtime/Java/src/org/antlr/v4/runtime/RuntimeMetaData.java
 * tool/pom.xml

Commit to repository.

## Make jars

make jars, copy to download of website-antlr4.

```bash
cd ~/antlr/code/antlr4
git pull origin master
git pull upstream master
./bild.py mkjar
cd ~/antlr/sites/website-antlr4/download
cp  ~/antlr/code/antlr4/dist/antlr4-4.5-complete.jar antlr-4.5-rc-1-complete.jar
cp  ~/antlr/code/antlr4/dist/antlr4-4.5.jar antlr-runtime-4.5-rc-1.jar
```

Add link to download/index.html.

## Make JavaScript, C# artifacts

*Eric, can you explain the mechanism here?*

Add links to the artifacts from download/index.html and download.html

## Update javadoc for runtime and tool

```bash
cd ~/antlr/code/antlr4
./bild.py mkdoc
cd ~/antlr/sites/website-antlr4/api
git checkout gh-pages
git pull origin gh-pages
jar xvf ~/antlr/code/antlr4/dist/antlr4-4.5-complete-javadoc.jar
jar xvf ~/antlr/code/antlr4/dist/antlr4-4.5-javadoc.jar
git commit -a -m 'freshen api doc'
git push origin gh-pages
```

## Maven Deploy

See [Deploying ANTLR mvn artifacts](https://github.com/antlr/antlr4/wiki/Deploying-ANTLR-mvn-artifacts).


## Update doc

* Update [wiki target descriptions](https://theantlrguy.atlassian.net/wiki/display/ANTLR4/Runtime+Libraries+and+Code+Generation+Targets)

* Update [Doc main page](https://theantlrguy.atlassian.net/wiki/display/ANTLR4/ANTLR+4+Documentation) and the [getting started](https://theantlrguy.atlassian.net/wiki/display/ANTLR4/Getting+Started+with+ANTLR+v4) page to use the latest version.

* add note about the prerelease to download.html (note).

# Cutting New Release

* create a release tag 4.x

* create a pre-release release at github; [Example 4.5-rc-1](https://github.com/antlr/antlr4/releases/tag/4.5-rc-1)

* make sure bilder.py is right version before ./bild.py

## Bump version to 4.x

Edit the repository looking for 4.5 or whatever and update it; bump version in:
 * antlr4-maven-plugin/pom.xml
 * bild.py
 * runtime/Java/pom.xml
 * runtime/Java/src/org/antlr/v4/runtime/RuntimeMetaData.java
 * tool/pom.xml
that version could be 4.5 but when creating the jars below you will use a copy of the build script to set the version to a release candidate.

* update bild.py script if necessary for things other than the version. deploy snapshot versus release for maven?

## Make jars

make jars, copy to download of website-antlr4.

```bash
cd ~/antlr/code/antlr4
git pull origin master
git pull upstream master
./bild.py mkjar
cd ~/antlr/sites/website-antlr4/download
cp  ~/antlr/code/antlr4/dist/antlr4-4.5-complete.jar antlr-4.5-complete.jar 
cp  ~/antlr/code/antlr4/dist/antlr4-4.5.jar antlr-runtime-4.5.jar
```
## Make JavaScript, C# artifacts

*Eric, can you explain the mechanism here?*

Add links to the artifacts from download/index.html and download.html

## Update javadoc for runtime and tool

```bash
cd ~/antlr/sites/website-antlr4/api
git checkout gh-pages
git pull origin gh-pages
jar xvf ~/antlr/code/antlr4/dist/antlr4-4.5-complete-javadoc.jar
jar xvf ~/antlr/code/antlr4/dist/antlr4-4.5-javadoc.jar
git commit -a -m 'freshen api doc'
git push origin gh-pages
```

## Update doc

* Update [wiki target descriptions](https://theantlrguy.atlassian.net/wiki/display/ANTLR4/Runtime+Libraries+and+Code+Generation+Targets)

* Update [Doc main page](https://theantlrguy.atlassian.net/wiki/display/ANTLR4/ANTLR+4+Documentation) and the [getting started](https://theantlrguy.atlassian.net/wiki/display/ANTLR4/Getting+Started+with+ANTLR+v4) page to use the latest version.

* add to download/index.html and download.html

## Update Intellij plug-in

## Maven Deploy

See [Deploying ANTLR mvn artifacts](https://github.com/antlr/antlr4/wiki/Deploying-ANTLR-mvn-artifacts).

