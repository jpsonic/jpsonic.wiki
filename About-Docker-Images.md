

### Available tags

JPsonic's tagging rules are similar to those of major products. It will provide the latest tags, semantic version tags, etc.

Tag | description
-- | --
latest | This is the latest transitive version. 
1xx.xx.xx | Semantic version tags. Subsonic and its close relatives, Libresonic, used single-digit major version. Airsonic has 2 digits and Jpsonic has 3 digits.
ea | This is for developers. Will be used for testing unpublished features.


There are two groups of tags. Some have fixed image hashes for tags, while others are transitive.

 - **FIXED** : Specify all versions. &lt;major&gt;/&lt;minor&gt;/&lt;patch&gt;(1xx.xx.xx)
 - **TRANSITIVE** : latest, or &lt;major&gt;(1xx), or &lt;major&gt;/&lt;minor&gt;(1xx.xx), or ea

**If Watchtower is running and Jpsonic's tag is one of TRANSITIVE, automatic updates are enabled.**

e.g.

 - If you do not want to use automatic updates, please specify the tag as a **major/minor/patch** full version.
 - If you want to always use the latest version, please use **latest**. It works like an installed smartphone app will be updated without you having to do anything.
 - If you do not want to switch major versions automatically, specify the major number (xxx) you want to use. Basically, it will be updated automatically, but if there is an update that has some kind of impact, you will need to check and switch the version semi-manually.
 - If you want to receive only patches, specify major/minor (xxx.xx). If you only want security patches and fixes, use this method. However, if a new minor version has already been released subsequently, no patch updates will be performed after that.

___


### Tag variants

It is also possible to use the enhanced image for technical verification or comparison purposes.

 - At Jpsonic, all upstream images use <a href="https://hub.docker.com/_/eclipse-temurin">eclipse-temurin</a> .
 - Basically, Alpine is provided, but you can also use UBI9 Image by adding "ubi9" to the end.
   - When comparing UBI9, Ubuntu and Alpine, Alpine is the lightest. UBI9, Ubuntu comes with gclib and Alpine uses musl.
 - JRE is used in [1xx.xx] and [latest], JDK is used in [ea].
   - JRE is more lightweight.
   - **[ea] image exports a JMX port(3333)**. If you need journaling and memory profiling features etc, use [ea].
 - After v112.2.8, the suffix "-jammy-v7" is required only for arm/v7. This is because upstream Temurin does not yet provide arm/v7 Java21 environment.


The image tag matrix looks like this:

<table>
<tr>
<th>TAG</th>
<th>JAVA</th>
<th>OS:ARCH (eclipse-temurin)</th>
</tr>
<tr>
<td>[1xx.x.x, latest]</td>
<td>26-jre</td>
<td class="s3" dir="ltr" rowspan="2">Alpine:amd64, arm64/v8</td>
</tr>
<tr>
<td>ea</td>
<td>26-jdk</td>
</tr>
<tr>
<td>[1xx.x.x, latest]-ubi9</td>
<td>24-jre</td>
<td class="s3" dir="ltr" rowspan="2">Red Hat 9: amd64</td>
</tr>
<tr>
<td>ea-ubi9</td>
<td>24-jdk</td>
</tr>
<tr>
<td>[1xx.x.x, latest]-jammy</td>
<td>26-jre</td>
<td class="s3" dir="ltr" rowspan="2">Ubuntu: amd64, arm64/v8</td>
</tr>
<tr>
<td>ea-jammy</td>
<td>26-jdk</td>
</table>


**⚠️ End of ARMv7 Support**

Starting with **Version 115.0**, Jpsonic is officially raising its minimum requirement to **Java 21**. Consequently, support for Java 17 has reached its End-of-Life (EOL). This is an irreversible transition, necessitated by the major libraries in our ecosystem moving their baselines forward. To embrace the future of the Java ecosystem, we must move with it.

Along with the sunsetting of Java 17, we are also discontinuing Docker support for **ARMv7**. To put it simply: the ARMv7 architecture is now too legacy to reliably handle the demands of Java 21.

####⚠️ The **UBI9** image continues to use **Java 24**.  

At the time of v115.0.0 release, Java 25 or higher is not yet available for UBI9-based images. In addition, newer UBI-based images target more recent CPU instruction sets, which are not commonly supported on personal NAS-class hardware. (UBI10 uses glibc built for x86-64-v3, which is not supported on common NAS devices.) This decision prioritizes runtime compatibility and deployment stability over strict version uniformity. Once Java 26 becomes available for UBI9 without additional hardware constraints, the UBI image can be upgraded accordingly.


___

### How to use ea (Early Access)

Please note that Early Access Images are images for developers, unlike numbered versions. Destructive development methods are rarely used in Jpsonic, but in some cases the data specifications may differ from the master branch (if necessary, of course). If you're not confident that you understand what's going on, you might want to create a backup of your regular data directory and use the copied directory.

#### Purpose of use

When creating an app that runs on a virtual machine, it is difficult to know its memory and CPU usage using OS commands. Usually dedicated Profiler tools are used. In the case of Java,  [VisualVM](https://visualvm.github.io/) is probably the most famous free software.

To use this kind of software, you need JDK, not JRE, and a dedicated connection port. (We don't want to mix these with regular products. That's why a dedicated "ea" image has been created!)

![image](https://github.com/jpsonic/jpsonic/assets/27724847/26363867-52bd-408f-a26d-2064c67ecf06)

#### JMX setup

[production.synology.yml](https://raw.githubusercontent.com/jpsonic/jpsonic/master/install/docker/production.synology.yml) includes a JMX connection example as a comment. Please refer to this and rewrite Java Option. Please note that it is configured to allow **easy remote connection** to the NAS in your network. Of course, don't expose that port to the WAN. When going via WAN, it is a good idea to change SSL and authenticate to stronger ones.


```
     #JAVA_OPTS: >
     #  -Xms512m
     #  -Xmx512m
     #  -XX:+UseG1GC
     #  -XX:MaxGCPauseMillis=500
     #  -Dcom.sun.management.jmxremote=true
     #  -Dcom.sun.management.jmxremote.port=3333
     #  -Dcom.sun.management.jmxremote.rmi.port=3333
     #  -Dcom.sun.management.jmxremote.local.only=false
     #  -Dcom.sun.management.jmxremote.ssl=false
     #  -Dcom.sun.management.jmxremote.authenticate=false
     #  -Djava.rmi.server.hostname=SynologyNAS
```

When using VisualVM, do the following.

 - Download VisualVM from the [VisualVM site](https://visualvm.github.io/) and unzip it
 - Rewrite `visualvm_jdkhome` in `[unziped]/etc/visualvm.conf`. e.g. `visualvm_jdkhome="C:\Java\jdk-21"`
 - Start with `[unziped]/bin/visualvm.exe`
   - If it does not start, the cache may be corrupted. Delete `[user dir]/AppData/Local/VisualVM` and `[user dir]/AppData/Roaming/VisualVM`

![image](https://github.com/jpsonic/jpsonic/assets/27724847/9f38ccd0-b36f-43dc-ae22-167eb269f677)

![image](https://github.com/jpsonic/jpsonic/assets/27724847/9b79f163-92e2-439f-933d-4af48c215edd)

Yeah!

![image](https://github.com/jpsonic/jpsonic/assets/27724847/84cc4f86-3f27-4b5e-81a4-4bd8fefe67e7)

Select `Add JMX Connection`

![image](https://github.com/jpsonic/jpsonic/assets/27724847/f0bee32e-4046-4db2-9236-0a25a86f9652)

Let's specify the port.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/add3a084-fcd0-4294-8ee9-2714e4f36d7e)

You will see jpsonic.war. Double-clicking this will display the first tab, allowing you to perform various analyses.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/e66574d4-47cd-4b39-b3b4-1c4afc5b29ab)
