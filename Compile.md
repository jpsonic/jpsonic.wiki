## Available compiler versions

Various versions are used in parallel for development verification. Jpsonic has a profile for each version, and you can specify the target version with the compile option described later.
The JDK versions that Jpsonic can use are as follows.

Jpsonic | JDK8(EOL) | JDK11(LTS) | JDK12 | JDK13 | JDK14 | JDK15
-- | -- | -- | -- | -- | -- | --
Before v109.2.0 | available |   |   |   |   |  
v109.2.0, v109.3.0 | available | available |   |   | available |  
v109.4.0 | available | available | available | available | available | available
v110.0.0 | | available | available | available | available | available

## Compile command

Check out with Git and compile with Maven. It is the same as creating a general war-file.


``
mvn clean package
``

The following is an example of performing test skip compilation for embedded Jetty with the java15 compiler.

``
mvn clean package -Dmaven.test.skip=true -Dpmd.skip=true -Prelease15
``
