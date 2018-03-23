##### Table of Contents
- [Overview](#overview)
- [Console (very easy)](#console-very-easy)
- [Eclipse](#eclipse)
  * [Eclipse Preparations](#eclipse-preparations)
  * [Eclipse Configuration](#eclipse-configuration)
  * [Adding source code to Eclipse](#adding-source-code-to-eclipse)
  * [Maven in Eclipse (easy)](#maven-in-eclipse-easy)
  * [Eclipse PDE build system (not so easy)](#eclipse-pde-build-system-not-so-easy)
    + [Eclipse Target Platform](#eclipse-target-platform)
    + [Eclipse Exporting Product](#eclipse-exporting-product)
  * [Run Program from Eclipse](#run-program-from-eclipse)
    + [Common errors](#common-errors)
  * [Run Tests from Eclipse](#run-tests-from-eclipse)
    + [Run all Tests from Eclipse](#run-all-tests-from-eclipse)
    + [Run one Test from Eclipse](#run-one-test-from-eclipse)
- [RSSOwlnix Project Structure](#rssowlnix-project-structure)
- [Build Addons](#build-addons)
- [Build Translations](#build-translations)

# Overview

for the console build you can just download maven and compile from console and use whatever ide you like.

or you can use eclipse to run it directly from eclipse and also build using eclipse PDE system (graphical) but also using maven (m2e) which is already integrated as a plugin in eclipse-ee.

we skip running all tests for now as some fail because they need to be improved to work without external websites (which changed) and a failure would stop the build process.

1. download latest jdk 8 like from here: http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
1. download source code from https://github.com/Xyrio/RSSOwlnix either using git or as zip. 
1. if you intend to use eclipse make sure you have another dirtyable parent folder for the eclipse workspace like: C:\rssowlnixprj\RSSOwlnix\README.md

1. note: macos binaries seem to have the wrong folder/file structure, look at how 2.2.1 is packaged or the bundle_b for later releases as to how the folder/file structure should be. ( https://github.com/Xyrio/RSSOwlnix/issues/4 )


# Console (very easy)

build from console using maven then run standalone

1. download maven binaries: https://maven.apache.org/download.cgi
1. add maven's bin folder to your path or use absolute path to mvn
1. you must set JAVA_HOME environment variable to point to your JDK root folder like C:\Program Files\Java\jdk1.8.0_161
1. open console in RSSOwlnix root folder
1. compile with: mvn clean verify -Dmaven.test.skip=true
1. you can build only for certain operating systems if you edit releng\configuration\pom.xml environments
1. binaries can be found inside releng\product\target\products
1. p2 repository for updating is at releng\product\target\repsitory


# Eclipse

in eclipse you have 2 ways to build, using maven or with eclipse's PDE build system.

## Eclipse Preparations

1. download latest Eclipse IDE for Java EE Developers: https://www.eclipse.org/downloads/eclipse-packages/
1. start eclipse and use C:\rssowlnixprj\ as your workspace folder.


## Eclipse Configuration

menu: Window | Preferences | Java | Installed JREs

1. remove the entry (jre...)
1. click add...
1. Standard VM
1. set JRE home to like: C:\Program Files\Java\jdk1.8.0_161
1. check jdk
1. Apply and Close


## Adding source code to Eclipse

1. menu: File | Import... | General | Existing Project Into Workspace...
1. directory: C:\rssowlnixprj\RSSOwlnix\
1. check Search for nested projects
1. finish with all checked


## Maven in Eclipse (easy)

1. first time setup: in file tree on the left open RSSOwlnix folder and right click pom.xml then Run As/Maven build...
1. Goals: clean verify -Dmaven.test.skip=true
1. Apply then Run
1. to build again click the downward triangle right of the biggest green play icon then RSSOwlnix.
1. you can build only for certain operating systems if you edit releng\configuration\pom.xml environments
1. binaries can be found inside releng\product\target\products
1. p2 repository is at releng\product\target\repsitory


## Eclipse PDE build system (not so easy)


### Eclipse Target Platform

1. open releng\target_platform\target_platform.target (every time you show the target_platform like this it will do a refresh of the view, showing you the selected dependencies)
1. at top right, click to set as active target platform (only visible if not aktive platform)
1. click reload target platform (or changes to the dependencies will not be available sometimes. they are cached somewhere)
1. close the target platform window


### Eclipse Exporting Product

1. open releng\product_manual_export\rssowlnix.product
1. at top right click on the icon for "Export an Eclipse Product"
1. Root directory: RSSOwlnix
1. Synchronize before exporting: off
1. Directory: <folder-path>
1. Generate p2 repository: on (repository cannot be used to update RSSOwlnix itself when exported like this but is needed for RSSOwlnix to be built correct)
1. Export for multiple platforms: check this for an aditional step (Next button enables) ...
1. Allow for binary cycles in target platform: on
1. click Finish (or Next if you enabled export for multiple platforms)
1. note: a exported version like this is not updateable, you have to export again. addons and translations can be installed.


## Run Program from Eclipse

note: p2 updating does not work when started like this.

1. menu: Window | Show Window | Other | General | Problems : open \
    - you can ignore the following kind of errors when launching:
      + ignorable errors: if they are in org.rssowl.lib.httpclient.p2 (Resource column)
      + ignorable error: The value for attribute 'name' is not externalized. (in org.rssowl.ui\plugin.xml)
1. right click org.rssowl.ui\Launch RSSOwl.launch | Run As | Launch RSSOwl
1. "Errors Exist in Required Project" if only ignorable errors click Proceed
1. "Do you really want to clear log file?" Clear unless you want to keep error messages from a previous launch.

### Common errors
- Cannot locate JRE definition: "jdk1.8.0_151". Launch aborted. (or some other version) \
  * fast way: double click "Launch RSSOwl.launch" to open it as text. search for the wrong JRE definition and replace it with the right one (that you configured before, see Configuring Eclipse) like jdk1.8.0_161
  * slow way: menu: Run | Run Configuration... then select Eclipse Application | Launch RSSOwl on tab Main select for Runtime JRE the JDK you want to use.

## Run Tests from Eclipse

1. menu: Help | Install New Software... 
1. choose the url that is for updates like: http://download.eclipse.org/eclipse/updates/4.7
1. install plugin in eclipse "Eclipse Test Framework" to be able to run tests direclty from eclipse


### Run all Tests from Eclipse

1. close any running RSSOwl or RSSOwlnix instance, event outside of eclipse or some tests may not work.
1. right click the test file "Launch RSSOwl Tests.launch" Run As | Launch RSSOwl Tests


### Run one Test from Eclipse

1. note: for some tests to run you may have to close any running RSSOwl or RSSOwlnix instance, event outside of eclipse.
1. find the test you want to run in org.rssowl.core.tests\src
1. right click the test file: Run As | JUnit Plug-in Test


# RSSOwlnix Project Structure

- feature: eclipse feature project, used to collect everything into one, makes updating easier. project doesnt contain code.
- plugin: eclipse plugins are the projects with code or ressources.
- org.rssowl.lib.* are plugin projects to make normal jars usable within eclipse rcp (osgi compatible).

|Folder                                   | Description
|---                                      |---
|bundles                                  | eclipse plugins (maven)
|features                                 | eclipse features (maven)
|org.rssowl.core                          | core code with some dependencies on eclipse
|org.rssowl.core.tests                    | core tests with dependencies on eclipse
|org.rssowl.docs                          | old docs, plans and overviews. some may still be useful.
|org.rssowl.feature                       | collects stuff from this project
|org.rssowl.feature.dependencies          | collects external dependencies
|org.rssowl.feature.dependencies.updater  | collects external dependencies for the updater
|org.rssowl.feature.eclipse               | collects stuff for installing as a plugin into eclipse official program (not tried yet after 2.2.1)
|org.rssowl.feature.tests                 | collects stuff for tests
|org.rssowl.lib.db4o                      | lib for the object database named db4o
|org.rssowl.lib.httpclient                | lib for http* connections
|org.rssowl.lib.httpclient.p2             | helper project to easyly download http jars from maven repository and make them osgi compatible. they are then moved over to the other httpclient project.
|org.rssowl.lib.jdom                      | lib for understanding xml files
|org.rssowl.lib.lucene                    | lib for searching
|org.rssowl.ui                            | gui code for the program
|releng                                   | release engeneering (maven)
|releng/configuration                     | configuration, has list of target operating systems to build for (maven)
|releng/product                           | product file (maven)
|releng/product_manual_export             | product file for manual exporting the (eclipse way)
|releng/target_platform                   | defines which external dependencies to download (eclipse way) (used by maven tycho)
|releng/update                            | generates a repository for program updates (maven)
|RSSOwlnix                                | root (maven)


# Build Addons

1. TODO


# Build Translations

1. TODO
