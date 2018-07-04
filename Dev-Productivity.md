# Maven Java Tricks

## Download sources and javadocs for a project and its dependencies
- mvn dependency:sources
- mvn dependency:resolve -Dclassifier=javadoc
- mvn clean install dependency:sources
