for the console build you can just download maven and compile from console and use whatever ide you like.

or you can use eclipse to run it directly from eclipse and also build using eclipse PDE system (graphical) but also using maven (m2e) which is already integrated as a plugin in eclipse-ee.

we skip running all tests for now as some fail because they need to be improved to work without external websites (which changed) and a failure would stop the build process.

1. download latest jdk 8 like from here: http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
1. download source code from https://github.com/Xyrio/RSSOwlnix either using git or as zip. 
1. if you intend to use eclipse make sure you have another dirtyable parent folder for the eclipse workspace like: C:\rssowlnixprj\RSSOwlnix\README.md

1. note: macos binaries seem to have the wrong folder/file structure, look at how 2.2.1 is packaged or the bundle_b for later releases as to how the folder/file structure should be. ( https://github.com/Xyrio/RSSOwlnix/issues/4 )


# (optional) do this if you want to use eclipse

1. download latest Eclipse IDE for Java EE Developers: https://www.eclipse.org/downloads/eclipse-packages/
1. start eclipse and use C:\rssowlnixprj\ as your workspace folder.


## (optional) install plugins in eclipse for additional functionality

from Help/Install new Software... choose the url that is for updates like: http://download.eclipse.org/eclipse/updates/4.7

1. (optional) install plugin in eclipse "Eclipse PDE Plug-in" to be able to run directly from eclipse for testing purposes (file: Launch RSSOwl.launch )
1. (optional) install plugin in eclipse "Eclipse Test Framework" to be able to run tests direclty from eclipse


# Console (very easy)

build from console using maven then run standalone

1. download maven binaries: https://maven.apache.org/download.cgi
1. add maven's bin folder to your path or use absolute path to mvn
1. you must set JAVA_HOME environment variable to point to your JDK root folder like C:\Program Files\Java\jdk1.8.0_161
1. open console in RSSOwlnix root folder
1. compile with: mvn clean verify -Dmaven.test.skip=true
1. you can build only for certain operating systems if you edit RSSOwlnix\releng\configuration\pom.xml environments
1. binaries can be found inside RSSOwlnix\releng\product\target\products
1. p2 repository for updating is at RSSOwlnix\releng\product\target\repsitory


# Eclipse

in eclipse you have 2 ways to build, using maven or with eclipse's PDE build system.


## Configuring Eclipse

menu: Window/Preferences/Java/Installed JREs

1. remove the entry (jre...)
1. click add...
1. Standard VM
1. set JRE home to like: C:\Program Files\Java\jdk1.8.0_161
1. check jdk
1. Apply and Close


## Adding source code to eclipse

1. File/Import.../General/Existing Project Into Workspace...
1. directory: C:\rssowlnixprj\RSSOwlnix\
1. check Search for nested projects
1. finish with all checked


## Maven (m2e) (easy)

1. first time setup: in file tree on the left open RSSOwlnix folder and right click pom.xml then Run As/Maven build...
1. Goals: clean verify -Dmaven.test.skip=true
1. Apply then Run
1. to build again click the downward triangle right of the biggest green play icon then RSSOwlnix.
1. you can build only for certain operating systems if you edit RSSOwlnix\releng\configuration\pom.xml environments
1. binaries can be found inside RSSOwlnix\releng\product\target\products
1. p2 repository is at RSSOwlnix\releng\product\target\repsitory


## Eclipse PDE build system (not so easy)


### Target Platform

1. open RSSOwlnix\releng\target_platform\target_platform.target (every time you show the target_platform like this it will do a refresh of the view, showing you the selected dependencies)
1. at top right, click to set as active target platform (only visible if not aktive platform)
1. click reload target platform (or changes to the dependencies will not be available sometimes. they are cached somewhere)
1. close the target platform window


### Exporting Product

1. open RSSOwlnix\releng\product_manual_export\rssowlnix.product
1. at top right click on the icon for "Export an Eclipse Product"
1. Root directory: RSSOwlnix
1. Synchronize before exporting: off
1. Directory: <folder-path>
1. Generate p2 repository: on (repository cannot be used to update RSSOwlnix itself when exported like this but is needed for RSSOwlnix to be built correct)
1. Export for multiple platforms: check this for an aditional step (Next button enables) ...
1. Allow for binary cycles in target platform: on
1. click Finish (or Next if you enabled export for multiple platforms)
1. note: a exported version like this is not updateable, you have to export again. addons and translations can be installed.


## Run from Eclipse

1. TODO


## Run a Test from Eclipse

1. TODO
