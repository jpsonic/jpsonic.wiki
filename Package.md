
Some information will be  indicated for those wishing to compile from source code. Of course, general knowledge of Java is required.



## Compile command

Check out with Git and compile with Maven. It is the same as creating a general war-file.

``
mvn clean package
``

The following is an example of performing test skip compilation for embedded Jetty or Tomcat.

``
mvn clean package -Dmaven.test.skip=true -Dpmd.skip=true -Ptomcat-embed -Prelease17
``

``
mvn clean package -Dmaven.test.skip=true -Dpmd.skip=true -Pjetty-embed -Prelease17
``

``
mvn clean package -Dmaven.test.skip=true -Dpmd.skip=true -Ptomcat-embed -Prelease21
``

``
mvn clean package -Dmaven.test.skip=true -Dpmd.skip=true -Pjetty-embed -Prelease21
``

Deliverables (war) can be deployed to both Tomcat and Jetty. The Tomcat/Jetty flag will specify which one to use for the embedded application server for Standalone.

## Some example verification commands (v114.1.1)

This is an auxiliary command often used during development.

### Run a CVE check

It can be executed with the following command.

``
mvn dependency-check:check
``

Download speed will be faster if NVD Api Key is used.

``
-DnvdApiKey=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX
``

This is running weekly against the master branch. However, similar verification is done in the hodfix or develop branch, so in most cases the error will be resolved before it occurs in master. So this is not a guarantee, but based on our experience, all CVE errors are fixed in some way within a week. You may get a CVE error when you check it out, but it's probably a time lag within that period.

Exclusions for these checks are listed in [cve-suppressed.xml](https://github.com/tesshucom/jpsonic/blob/master/cve-suppressed.xml)

### Check if Maven Plugins used for development are up to date

Basically, the latest one will be used. However, this is not necessarily an absolute condition. When evaluated over a very long period of time, there were rare cases where the latest version was avoided due to bugs or other reasons.

``
mvn versions:display-plugin-updates
``
### Check if dependent libraries are up to date compared to Maven Central

Basically, the latest one will be used. However, this is not necessarily an absolute condition. When a library is updated depends on its content and impact.

``
mvn versions:display-property-updates
``

A good rule of thumb is that you will most likely try to release as soon as possible if there is known security probrems. This may be provided immediately as a hotfix, or if it significantly impacts functionality, plans may be interrupted and the major version may be incremented. On the other hand, even if a new dependency provides exciting new functionality, the release timing may be slightly delayed if it affects data structures or requires careful testing. Everything is calculated backwards from the degree of impact on the product.

### Docker file?

Currently, Docker Hub's Docker Scout and Snyk are being used, but details have not been made public. (I think the same level of verification is possible with user tools such as Docker Desktop.)

Jpsonic's Alpine Image has achieved No vulnerabilities in v114.1.0. Although this is not a guarantee, it is believed that the quality will remain at or near this level in the future. Starting with v114.1.1, the freshness management strategy has become more extensive, and we are now conscious of whether Project's dependent libraries and Maven Plugins are the latest among the publicly available ones.


## Other information

Github Actions settings exist in [workflows](https://github.com/jpsonic/jpsonic/tree/master/.github/workflows). More specific usage examples can be found here.






