*See also [Deploying ANTLR mvn artifacts](https://github.com/antlr/antlr4/wiki/Deploying-ANTLR-mvn-artifacts).*

Most programmers do not need the information on this page because they will simply download the appropriate jar(s) or use ANTLR through maven (via ANTLR's antlr4-maven-plugin). If you would like to fork the project and fix bugs or tweak the runtime code generation, then you will almost certainly need to build ANTLR itself. There are two components:

 1. the tool that compiles grammars down into parsers and lexers in one of the target languages
 1. the runtime used by those generated parsers and lexers.

As of 4.4, we use a Python script in the main directory called bild.py, which will bootstrap by pulling in the bilder.py library. You don't need to know much about what's inside, but the code is reasonably easy to read.

I will assume that the root directory is `/tmp` for the purposes of explaining how to build ANTLR in this document.

# Get the source

The first step is to get the Java source code from the ANTLR 4 repository at github. You can download the repository from github, but the easiest thing to do is simply clone the repository on your local disk:

```bash
$ cd /tmp
/tmp $ git clone git@github.com:antlr/antlr4.git
Cloning into 'antlr4'...
remote: Counting objects: 43273, done.
remote: Compressing objects: 100% (57/57), done.
remote: Total 43273 (delta 26), reused 0 (delta 0)
Receiving objects: 100% (43273/43273), 18.76 MiB | 1.60 MiB/s, done.
Resolving deltas: 100% (22419/22419), done.
Checking connectivity... done.
```

# Compiling

First, let's make sure everything is clean just out of habit:

```bash
/tmp/antlr4 $ ./bild.py clean
bootstrapping; downloading bilder.py
target clean
bild succeeded
```

Compiling the source code is easy:

```bash
/tmp/antlr4 $ ./bild.py compile
target compile
require parsers
build compile
bild succeeded
```

Take a look in the bild.log file that is always produced if you'd like to see precisely what commands were executed and their output:

```bash
/tmp/antlr4 $ head bild.log
[01/13/15 18:56:16 <module> ./bild.py:39 bilder.py:107] platform=darwin
[01/13/15 18:56:16 <module> ./bild.py:39 bilder.py:108] jdk={'1.6': '/System/Library/Java/JavaVirtualMachines/1.6.0.jdk/Contents/Home', '1.7': '/Library/Java/JavaVirtualMachines/jdk1.7.0_51.jdk/Contents/Home', '1.8': '/Library/Java/JavaVirtualMachines/jdk1.8.0_25.jdk/Contents/Home'}
[01/13/15 18:56:16] require parsers
[01/13/15 18:56:16 require ./bild.py:74 bilder.py:370] require parsers
[01/13/15 18:56:16 antlr3 ./bild.py:67 bilder.py:402] java -cp /Users/parrt/.bild/jars/antlr-3.5.1-complete.jar org.antlr.Tool -o /private/tmp/antlr4/gen3/org/antlr/v4/parse /private/tmp/antlr4/tool/src/org/antlr/v4/parse/GrammarTreeVisitor.g /private/tmp/antlr4/tool/src/org/antlr/v4/parse/BlockSetTransformer.g /private/tmp/antlr4/tool/src/org/antlr/v4/parse/LeftRecursiveRuleWalker.g /private/tmp/antlr4/tool/src/org/antlr/v4/parse/ANTLRLexer.g /private/tmp/antlr4/tool/src/org/antlr/v4/parse/ANTLRParser.g /private/tmp/antlr4/tool/src/org/antlr/v4/parse/ATNBuilder.g /private/tmp/antlr4/tool/src/org/antlr/v4/parse/ActionSplitter.g
[01/13/15 18:56:19 antlr3 ./bild.py:69 bilder.py:402] java -cp /Users/parrt/.bild/jars/antlr-3.5.1-complete.jar org.antlr.Tool -o /private/tmp/antlr4/gen3/org/antlr/v4/codegen -lib /private/tmp/antlr4/gen3/org/antlr/v4/parse /private/tmp/antlr4/tool/src/org/antlr/v4/codegen/SourceGenTriggers.g
[01/13/15 18:56:20 antlr4 ./bild.py:71 bilder.py:423] java -cp /Users/parrt/.bild/jars/antlr-4.4-complete.jar org.antlr.v4.Tool -o /private/tmp/antlr4/gen4/org/antlr/v4/runtime/tree/xpath -package org.antlr.v4.runtime.tree.xpath /private/tmp/antlr4/runtime/Java/src/org/antlr/v4/runtime/tree/xpath/XPathLexer.g4
[01/13/15 18:56:20] build compile
[01/13/15 18:56:20 require ./bild.py:74 bilder.py:378] build compile
[01/13/15 18:56:20 javac ./bild.py:81 bilder.py:452] javac -version
...
```

You will also notice that the build script has pulled in the necessary jars, sort of like maven would:

```bash
$ ls ~/.bild/jars/
ST-4.0.8.jar			antlr-4.5-SNAPSHOT-complete.jar	bild-junit.jar
antlr-3.5.1-complete.jar	antlr-4.5-complete.jar		hamcrest-core-1.3.jar
antlr-3.5.1-runtime.jar		antlr-4.5-rc-1-complete.jar	junit-4.11.jar
antlr-4.4-complete.jar		antlr4-4.5-complete.jar
```

# Making tool and runtime jars

Because the build script expects all targets (the usual case), you must pull all of those target repositories in as well. We have kept them as separate repositories for organizational purposes and not because they are separate projects.

Here are the github repositories for the various targets (Java is contained within the main `antlr4` tool):

* [antlr4-csharp](https://github.com/antlr/antlr4-csharp.git)
* [antlr4-javascript](https://github.com/antlr/antlr4-javascript.git)
* [antlr4-python2](https://github.com/antlr/antlr4-python2.git)
* [antlr4-python3](https://github.com/antlr/antlr4-python3.git)

You can run the following commands:

```bash
cd /tmp
git clone git@github.com:antlr/antlr4-csharp.git
git clone git@github.com:antlr/antlr4-javascript.git
git clone git@github.com:antlr/antlr4-python2.git
git clone git@github.com:com/antlr/antlr4-python3.git
```

Then go back into the `antlr4` where the build script is and try to make a jar to see if everything is working.

```bash
/tmp $ cd antlr4
/tmp/antlr4 $ grep VERSION bild.py | head -2
BOOTSTRAP_VERSION = "4.4"
VERSION = "4.5-SNAPSHOT"
/tmp/antlr4 $ ./bild.py mkjar
target mkjar
require compile
require parsers
build compile
build mkjar_complete
Generated dist/antlr4-4.5-SNAPSHOT-complete.jar
require compile
Generated dist/antlr4-4.5-SNAPSHOT-complete.jar
Generated dist/antlr4-4.5-SNAPSHOT.jar
bild succeeded
/tmp/antlr4 $ ls dist
antlr4-4.5-SNAPSHOT-complete.jar	antlr4-4.5-SNAPSHOT.jar
```

You'll see that it builds the complete jar twice. ANTLR 4.5 has an ANTLR 4 grammar in it which must be built with the previous version because we cannot assume that the current version is available. Once we have built a valid ANTLR 4.5 using, say, 4.4, then we rebuild it using itself.

# Testing tool and targets

In order to perform the tests, make sure that you have all of the targets per the previous section. Then, launched the tests of all targets with:

```bash
./bild.py tests
```

This should peg all of your CPUs as it tries to launch the tests in parallel. Note that we have seen some tests fail when the C# target tests are run in parallel. They work fine in serial always (e.g., from your development environment).

You should see output like

```bash
...
Testing Python3 ...
org.antlr.v4.test.rt.py3.TestCompositeLexers: 2 tests, 0 failures
org.antlr.v4.test.rt.py3.TestSemPredEvalLexer: 7 tests, 0 failures
org.antlr.v4.test.rt.py3.TestParseTrees: 8 tests, 0 failures
org.antlr.v4.test.rt.py3.TestListeners: 7 tests, 0 failures
org.antlr.v4.test.rt.py3.TestLexerErrors: 12 tests, 0 failures
org.antlr.v4.test.rt.py3.TestCompositeParsers: 15 tests, 0 failures
org.antlr.v4.test.rt.py3.TestFullContextParsing: 15 tests, 0 failures
org.antlr.v4.test.rt.py3.TestSets: 23 tests, 0 failures
org.antlr.v4.test.rt.py3.TestParserErrors: 26 tests, 0 failures
org.antlr.v4.test.rt.py3.TestParserExec: 32 tests, 0 failures
org.antlr.v4.test.rt.py3.TestSemPredEvalParser: 26 tests, 0 failures
org.antlr.v4.test.rt.py3.TestLeftRecursion: 95 tests, 0 failures
org.antlr.v4.test.rt.py3.TestLexerExec: 38 tests, 0 failures
Python3 tests complete
Testing JavaScript ...
org.antlr.v4.test.rt.js.node.TestBitSetWordSize: 1 tests, 0 failures
org.antlr.v4.test.rt.js.node.TestCompositeLexers: 2 tests, 0 failures
org.antlr.v4.test.rt.js.node.TestSemPredEvalLexer: 7 tests, 0 failures
org.antlr.v4.test.rt.js.node.TestListeners: 7 tests, 0 failures
org.antlr.v4.test.rt.js.node.TestParseTrees: 8 tests, 0 failures
org.antlr.v4.test.rt.js.node.TestLexerErrors: 12 tests, 0 failures
org.antlr.v4.test.rt.js.node.TestCompositeParsers: 15 tests, 0 failures
org.antlr.v4.test.rt.js.node.TestFullContextParsing: 15 tests, 0 failures
org.antlr.v4.test.rt.js.node.TestSets: 23 tests, 0 failures
org.antlr.v4.test.rt.js.node.TestParserErrors: 26 tests, 0 failures
org.antlr.v4.test.rt.js.node.TestSemPredEvalParser: 26 tests, 0 failures
org.antlr.v4.test.rt.js.node.TestParserExec: 32 tests, 0 failures
org.antlr.v4.test.rt.js.node.TestLexerExec: 38 tests, 0 failures
org.antlr.v4.test.rt.js.node.TestLeftRecursion: 95 tests, 0 failures
JavaScript tests complete
bild succeeded
```

# Building ANTLR in Intellij

I build ANTLR during development in Intellij directly. The necessary project files are included in the repository in directory `.idea` and files:

```bash
$ cd /tmp/antlr4
$ find . -name '*.iml'
./antlr4.iml
./runtime/Java/runtime.iml
./tool/tool.iml
```

# Making ANTLR runtime jar OSGi ready

Without being OSGi compatible, the ANTLR runtime cannot be used within eclipse. That's annoying. To fix this, we have a [pull request](https://github.com/antlr/antlr4/pull/689) that explains what the issue is with OSGi and describes how all we need to do is change the manifest file in the jar.

First, download [bnd](http://www.aqute.biz/Bnd/Bnd) tool and make an alias for convenience:

```bash
alias bnd='java -jar /usr/local/lib/biz.aQute.bnd-3.0.0.jar'
```

Our regular `mkjar` bild target generates the following manifest:

```
Manifest-Version: 1.0
Implementation-Vendor: ANTLR
Implementation-Title: ANTLR 4 Runtime
Implementation-Version: 4.5
Implementation-Vendor-Id: org.antlr
Build-Jdk: 1.6
Built-By: parrt
Created-By: http://www.bildtool.org
```

Interesting. This prints exactly the existing jar manifest looks like:

```bash
$ bnd antlr4-4.5.jar 
[MANIFEST antlr4-4.5]
Build-Jdk                                1.6                                     
Built-By                                 parrt                                   
Created-By                               http://www.bildtool.org                 
Implementation-Title                     ANTLR 4 Runtime                         
Implementation-Vendor                    ANTLR                                   
Implementation-Vendor-Id                 org.antlr                               
Implementation-Version                   4.5                                     
Manifest-Version                         1.0
```

Well that was easy, I ran the following to get the proper jar.

```bash
cd dist
bnd wrap --output antlr4-4.5-osgi.jar antlr4-4.5.jar 
```

The manifest file it generates is:

```
Manifest-Version: 1.0
Bnd-LastModified: 1421371533578
Build-Jdk: 1.6
Built-By: parrt
Bundle-ManifestVersion: 2
Bundle-Name: dist
Bundle-SymbolicName: dist
Bundle-Version: 0
Created-By: 1.7.0_25 (Oracle Corporation)
Export-Package: org.abego.treelayout,org.abego.treelayout.internal.util,
 org.abego.treelayout.internal.util.java.lang,org.abego.treelayout.inter
 nal.util.java.lang.string,org.abego.treelayout.internal.util.java.util,
 org.abego.treelayout.util;uses:="org.abego.treelayout",org.antlr.v4.run
 time;uses:="javax.print,javax.swing,org.antlr.v4.runtime.atn,org.antlr.
 v4.runtime.dfa,org.antlr.v4.runtime.misc,org.antlr.v4.runtime.tree,org.
 antlr.v4.runtime.tree.pattern",org.antlr.v4.runtime.atn;uses:="org.antl
 r.v4.runtime,org.antlr.v4.runtime.dfa,org.antlr.v4.runtime.misc",org.an
 tlr.v4.runtime.dfa;uses:="org.antlr.v4.runtime,org.antlr.v4.runtime.atn
 ",org.antlr.v4.runtime.misc;uses:="javax.annotation.processing,javax.la
 ng.model,javax.lang.model.element,javax.print,javax.swing,org.antlr.v4.
 runtime",org.antlr.v4.runtime.tree;uses:="org.antlr.v4.runtime,org.antl
 r.v4.runtime.misc",org.antlr.v4.runtime.tree.gui;uses:="javax.print,jav
 ax.swing,org.abego.treelayout,org.antlr.v4.runtime.tree",org.antlr.v4.r
 untime.tree.pattern;uses:="org.antlr.v4.runtime,org.antlr.v4.runtime.mi
 sc,org.antlr.v4.runtime.tree",org.antlr.v4.runtime.tree.xpath;uses:="or
 g.antlr.v4.runtime,org.antlr.v4.runtime.atn,org.antlr.v4.runtime.dfa,or
 g.antlr.v4.runtime.tree"
Implementation-Title: ANTLR 4 Runtime
Implementation-Vendor: ANTLR
Implementation-Vendor-Id: org.antlr
Implementation-Version: 4.5
Import-Package: javax.annotation.processing;resolution:=optional,javax.i
 mageio;resolution:=optional,javax.lang.model;resolution:=optional,javax
 .lang.model.element;resolution:=optional,javax.lang.model.type;resoluti
 on:=optional,javax.lang.model.util;resolution:=optional,javax.print;res
 olution:=optional,javax.print.attribute;resolution:=optional,javax.swin
 g;resolution:=optional,javax.swing.border;resolution:=optional,javax.sw
 ing.event;resolution:=optional,javax.swing.filechooser;resolution:=opti
 onal,javax.swing.tree;resolution:=optional,javax.tools;resolution:=opti
 onal
Originally-Created-By: http://www.bildtool.org
Require-Capability: osgi.ee;filter:="(&(osgi.ee=JavaSE)(version=1.6))"
Tool: Bnd-3.0.0.201501151451
```

Use the following to test the updated jar:

```bash
bnd print --verify antlr4-4.5-osgi.jar 
```

Ok, added to mkjar target so happens automatically now. It downloads 2.4 bnd (not 3.0) and wraps.

# Adding a unit test

Because ANTLR supports multiple target languages, the unit tests are broken into two groups: the unit tests that test the tool itself (in `antlr4/tool/test`) and the unit tests that test the parser runtimes. To avoid a lot of cut-and-paste, we generate all runtime tests from a set of templates and a [`Generator`]((https://github.com/antlr/antlr4/blob/master/tool%2Ftest%2Forg%2Fantlr%2Fv4%2Ftest%2Frt%2Fgen%2FGenerator.java).

As each target is in its own repository for organizational purposes, you will have to make sure that you have cloned those repositories as shown above in *Making tool and runtime jars*. Here are the directories that list all of the generated unit tests:

```bash
antlr4/tool/test/org/antlr/v4/test/rt/java
antlr4-python2/tool/test/org/antlr/v4/test/rt/py2
antlr4-python3/tool/test/org/antlr/v4/test/rt/py3
antlr4-csharp/tool/test/org/antlr/v4/test/rt/csharp
antlr4-javascript/tool/test/org/antlr/v4/test/rt/js/chrome
antlr4-javascript/tool/test/org/antlr/v4/test/rt/js/explorer
antlr4-javascript/tool/test/org/antlr/v4/test/rt/js/firefox
antlr4-javascript/tool/test/org/antlr/v4/test/rt/js/node
antlr4-javascript/tool/test/org/antlr/v4/test/rt/js/safari
```

## Generating parse-time tests

`antlr4/tool/test/org/antlr/v4/test/rt/gen/grammars`


## Adding an ANTLR tool unit test

Just go into the appropriate Java test class in dir `antlr4/tool/test/org/antlr/v4/test/tool` an add your unit test.

## Adding a Java runtime unit test

Adding unit test for the runtime requires the following steps:

1. Add a [StringTemplate](http://www.stringtemplate.org) template for your test to the appropriate subdirectories of `antlr4/tool/test/org/antlr/v4/test/rt/gen/grammars` such as file `antlr4/tool/test/org/antlr/v4/test/rt/gen/grammars/ParserErrors/SingleSetInsertionConsumption.st`:
```
grammar <grammarName>;
myset: ('b'|'c') ;
a: 'a' myset 'd' {} ;
```
1. Now, notify the generator of this test. Alter file [tool/test/org/antlr/v4/test/rt/gen/Generator.java](https://github.com/antlr/antlr4/blob/master/tool%2Ftest%2Forg%2Fantlr%2Fv4%2Ftest%2Frt%2Fgen%2FGenerator.java) to add a statement to the appropriate `buildXXX` methods. For example, see the changes to Generator.java in commit [antlr/antlr4/353235c](https://github.com/antlr/antlr4/commit/353235ccf412477b3bd4c728aef1b45203655163). If you add it to directory `ParserErrors`, make sure to add the appropriate statement with input and output pairs etc... to `buildParserErrors()`.
1. Regenerate all of the unit tests, including the new one.
```bash
cd /tmp/antlr4 # jump to root dir of antlr
./bild.py regen_tests
```
For example, regeneration will add a new test method to `TestParserErrors.java` for the unit test example discussed in the section.

## Cross-language actions embedded within grammars

```
System.out.println($set.stop);
```

```
<writeln("$set.stop")>
```

`antlr4/tool/test/org/antlr/v4/test/rt/java/Java.test.stg` and an analogous locations for the other targets.

```
writeln(s) ::= <<System.out.println(<s>);>>
```


## Adding a target X unit test

That works great for the Java target but it does not affect any of the other targets.

# Editing the ANTLR github wiki

If you are a kind soul and would like to fix some of the documentation associated with building and managing handler, such as this page, you can fork antlr/antlr4 at github and then clone from *YOUR_ID*:

```bash
$ cd /tmp
$ git clone git@github.com:YOUR_ID/antlr4.wiki.git
```