# Code Coverage

Jacoco is used for generating code coverage reports for the sample code used in this project. This open-source tool creates reports and integrates well with IDEs like the Eclipse IDE. Integration is also available for other IDEs and continuous integration environments. To make the availability globally a plugin is added in the pom.xml file.

## Generating Reports

To generate reports run any Maven command from **mvn test** to **mvn deploy**.

## Analysing Reports

The binary of the reports can be found in /target/jacoco.exec.
The **jacoco:report goal** will generate reports in several formats like HTML and can be available at /target/jacoco-ut/index.html or /target/site/jacoco/index.html depends on the mvn command used.

### Interpreting Colors

* Red: no branches have been exercised during the test phase
* Yellow: the code is partially covered – some branches have not been exercised
* Green: all branches have been exercised during the test

### Metrics

* Lines: the amount of code that has been exercised based on the number of Java byte code instructions called by the tests
* Branches: the percent of exercised branches in the code (if/else and switch statements)
* Cyclomatic complexity: the complexity of code (the number of paths needed to cover all the possible paths in a code through a linear combination)