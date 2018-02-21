How to Setup Eclipse IDE for Development
========================================
The java-libstorj library is implemented in both Java and C++ code. This page explains how to setup an IDE to develop, debug and test both the Java and C++ code.

The below instructions assume working on the Linux operating system.

Installation
------------
1. Download and install the _Eclipse IDE for Java Developers_ package from the [Eclipse download page](https://www.eclipse.org/downloads/eclipse-packages/). This basic package provides important tooling like the Java development tools, Git integration and Gradle build integration.
1. We have to add the C++ development tools to be able to work with the C++ code too:
   1. Start the Eclipse IDE
   1. Open _Help > Install New Software..._
   1. Select the update site of the Simultaneous Release Train, e.g. _Oxygen_
   1. Select the _C/C++ Development Tools_ feature and click the _Next_ button
   1. Review the list of features selected for installation and click the _Next_ button
   1. Accept the license and click the _Finish_ button
   1. Wait for the installation to complete and restart the IDE

Import the source code
----------------------
1. Clone the Git repository:
   1. Switch to the Git perspective
   1. Click on _Clone a Git repository_ in the _Git Repositories_ view
   1. Enter the URI: https://github.com/Storj/java-libstorj.git
   1. Click the _Next_ button
   1. Select the branches to clone (usually leave the defaults) and click the _Next_ button
   1. Choose the destination on the local file system and click the _Finish_ button
   1. Wait for the source code download and the repository to appear in the _Git Repositories_ view
2. Import the project:
   1. Right-click on the _java-libstorj_ repository and select _Import Projects..._ from the context menu
   1. Click the _Finish_ button
   1. Switch to the Java perspective. The _java-libstorj_ project will appear in the _Package Explorer_ view
3. Configure Gradle:
   1. Right-click on the _java-libstorj_ project and select _Configure > Add Gradle Nature_ from the context menu
   1. The project structure will refresh and all compilation errors will disappear
4. Convert to C++ project:
   1. Right-click on the _java-libstorj_ project and select _New > Other..._ from the context menu
   1. Select _C/C++ > Convert to a C/C++ Project (Adds C/C++ Nature)_ and click the _Next_ button
   1. Select _Shared Library_ under _Project type_
   1. CLick the _Finish_ button
   1. Confirm switching to the C/C++ perspective
   1. The _storj-java.cpp_ file should appear as a C/C++ source file with no compilation errors