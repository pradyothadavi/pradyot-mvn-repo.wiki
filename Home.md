Ever faced crisis figuring out how to build a project with so many varied jar dependencies? If you've been in that situation, this page is for you to read on! 

Maven came into our lives and eased out many things for us. The maven repository itself is a collection of such varied artifacts helping us resolve all our jar-incompatibility issues with a simple and smart use of the pom.xml file. 

**What's a repository?**                       

A repository could be viewed as a container that is used to hold build artifacts and varying types of dependencies.

**And why's it called Maven?**

Maven is a Yiddish word which means accumulator of knowledge. It was originally started as an attempt to simplify the build processes in the Jakarta Turbine project. 

**What do I get out of Maven?**

The entire process of build is simplified by maintaining the local cache of related dependencies in the system. Through the artifact information specified in the Project Object Model(pom), maven facilitates a quick and smooth build saving us the time and bandwidth on each build over a period of time.

**What's POM?**

POM is more like an instructor that helps you easily navigate and complete your tasks efficiently. A Project Object Model or POM is the fundamental unit of work in Maven. Maven, first looks into this file present in the current directory, to check for various artifacts. It gets the needed configuration information, then executes the goal. Some of the configuration that can be specified in the POM are the project dependencies, the plugins or goals that can be executed, the build profiles, the project version, description, developers, mailing lists and so on.

**What's pradyot-mvn-repo?**

This repository is a minified version of the maven repository!(That's where the page gets its name from!)
The artifacts generated here are unique and can save you from writing many lines of code! pradyot-mvn-repo is an internal repository that is many ways similar to the maven central repository. By installing all the artifacts to the local cache, it saves us time and network to hit the repository each time we need to use the dependency.

**How do such repositories work in solving dependency issues?**

Maven is designed to periodically check for SNAPSHOT updates in the repository. If there are updates in the repository, Maven takes a few additional milliseconds to build the project by updating the local cache to the latest SNAPSHOT version. 

**Source** : http://maven.apache.org