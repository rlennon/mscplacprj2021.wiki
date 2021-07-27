# Generating Java Docs

The Maven Javadoc Plugin generates Javadocs using the Javadoc tool.

## Generating Javadocs As Part Of Project Reports

The Javadoc Plugin has been added in the **<reporting>** section of your pom file and Javadocs can be generated as part of the site generation.
To execute: **mvn site**
The Javadocs will be generated and included in the generated site. A link to the Javadocs will be added to the Project Reports menu.

## Generating Standalone Javadocs
The Javadoc Plugin has been added in the **<build>** section of your pom file and Javadocs can be generated as part of the site generation.
To execute: **mvn javadoc:javadoc**
NB: Other Maven commands to generate Standalone Javadocs can be found [here](https://maven.apache.org/plugins/maven-javadoc-plugin/usage.html).

 