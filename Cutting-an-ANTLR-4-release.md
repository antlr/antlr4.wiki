# Steps to push out a new release.

* Update wiki
         target descriptions
        https://theantlrguy.atlassian.net/wiki/display/ANTLR4/Runtime+Libraries+and+Code+Generation+Targets
         main page
        https://theantlrguy.atlassian.net/wiki/display/ANTLR4/ANTLR+4+Documentation

* make sure bilder.py is right version before ./bild.py

* edit the repository looking for 4.5 release or whatever and update it

* bump version in RuntimeMetaData, bild.py, pom?

* update build scripts

* create a release candidate tag

* create a pre-release release at github

* update javadoc for runtime *and* tool, copy to gh-pages branch of website-antlr4
cd ~/antlr/sites/website-antlr4/api
jar xvf ~/antlr/code/antlr4/dist/antlr4-4.5-complete-javadoc.jar 

* make jars, copy to download of website-antlr4.

* add to download/index.html and download.html

* Update plug-ins.

* update javadoc for runtime *and* tool, copy to gh-pages branch of website-antlr4
```bash
cd ~/antlr/sites/website-antlr4/api
jar xvf ~/antlr/code/antlr4/dist/antlr4-4.5-complete-javadoc.jar 
```

* make jars, copy to download of website-antlr4.

* add to download/index.html and download.html