# Steps to push out a new release.

* Update [wiki target descriptions](https://theantlrguy.atlassian.net/wiki/display/ANTLR4/Runtime+Libraries+and+Code+Generation+Targets)

* Update [Doc main page](https://theantlrguy.atlassian.net/wiki/display/ANTLR4/ANTLR+4+Documentation) and the [getting started](https://theantlrguy.atlassian.net/wiki/display/ANTLR4/Getting+Started+with+ANTLR+v4) page to use the latest version.

* make sure bilder.py is right version before ./bild.py

* edit the repository looking for 4.5 release or whatever and update it

* bump version in RuntimeMetaData, bild.py, pom?

* update build scripts

* create a release candidate tag 4.x-rc-1 and then 4.x when ready for full release. 

* create a pre-release release at github; [Example 4.5-rc-1](https://github.com/antlr/antlr4/releases/tag/4.5-rc-1)

* make jars, copy to download of website-antlr4.

* add to download/index.html and download.html

* Update Intellij plug-in.

* update javadoc for runtime *and* tool, copy to gh-pages branch of website-antlr4
```bash
git checkout gh-pages
cd ~/antlr/sites/website-antlr4/api
jar xvf ~/antlr/code/antlr4/dist/antlr4-4.5-complete-javadoc.jar 
jar xvf ~/antlr/code/antlr4/dist/antlr4-4.5-javadoc.jar 
git commit -a -m 'freshen api doc'
git push origin gh-pages
```

* make jars, copy to download of website-antlr4.
```bash
cd ~/antlr/code/antlr4
./bild.py mkjar
cd ~/antlr/sites/website-antlr4/download
cp  ~/antlr/code/antlr4/dist/antlr4-4.5-complete.jar antlr-4.5-rc-1-complete.jar 
cp  ~/antlr/code/antlr4/dist/antlr4-4.5.jar antlr-runtime-4.5-rc-1.jar
```

* add to download/index.html and download.html