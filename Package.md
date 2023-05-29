
## Compile command

Check out with Git and compile with Maven. It is the same as creating a general war-file.

``
mvn clean package
``

The following is an example of performing test skip compilation for embedded Jetty with the java15 compiler.

``
mvn clean package -Dmaven.test.skip=true -Dpmd.skip=true -Prelease11
``

``
mvn clean package -Dmaven.test.skip=true -Dpmd.skip=true -Prelease17
``
