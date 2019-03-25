About starting jetty

Currently, Jetonic of embedded Jetty version is distributed.

### Use of built-in Jetty version

There is no difference in handling after deployment in the built-in Jetty version and embedded Tomcat version.

The file name at the time of downloading is changed for convenience of distribution.

Please fix the file name after downloading when incorporating in the environment so far.

It can be used alone as a standalone or can be incorporated in Docker.

### It's an evaluation version!

Since the built-in Jetty version is an evaluation version, a warning is displayed at startup.

![jetty-log](https://tesshu.com/wp/wp-content/uploads/2019/02/jetty-start.svg)

### When you want to compile

In environments where Maven and JDK 1.8 can be used, compiling is also possible easily.

After cloning jpsonic's source with git, go to the top directory of jpsonic and enter the following command.

	mvn clean package -Dmaven.test.skip=true

In this case, a built-in Tomcat version war is generated in `jpsonic-main/target`.

If you want to compile the built-in Jetty version, add the option as follows.

	mvn clean package -Dmaven.test.skip=true -Pjetty-embed

`-Dmaven.test.skip=true` is a test skipping option.

### Assembled Jetty Cloth Background

Tomcat adopted by Airsonic is the de facto standard for Java engineers.

Many engineers are accustomed to Tomcat, so it is a suitable choice as open source.

On the other hand, Airsonic also considers deployment to Jetty for developers.

However, it is not for users.
Currently, for developers to evaluate profits.

Officially dealing with a large number of containers is painful and the structure becomes complicated.
It is definitely not a top priority in Airsonic.

Jpsonic treats it as one of interest / concern.
