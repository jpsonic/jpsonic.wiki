
# Overview

This document explains how to run Jpsonic and how to configure automatic updates. The goal is to install the latest Jpsonic on a PC, NAS, VPS, etc. environment and reach the login screen.

There are several ways to deploy Jpsonic in a production environment. Each method requires slightly different prerequisite knowledge, so the learning curve may be different. If possible, basic knowledge of Linux and Docker is preferred. In the case of Sylology NAS, Copy&Paste will probably do the trick.

Install methods / Know of ... | Linux commands | Java App Server | Docker
-- | -- | -- | --
Standalone | Required |   |  
With App Server | Required | Required |  
With Docker | Required |   | Required
With DSM Task Scheduler | If possible |   | If possible

Each has pros and cons.

Installation method | Pros | Cons
-- | -- | --
Standalone | This is known as the most popular and basic method. You'll find many similar examples of Sonic Server on the web. The deployment size is the smallest. If you have used Subsonic or Airsonic, your reach will be faster. | The procedure depends on the platform. For example, on platforms where FFmpeg binaries are not easily available, FFmpeg must be compiled.
With Appserver | Deployment is easy if you already have Tomcat or Jetty running. You can override Jpsonic's Thread and Database pooling settings. | Management of the app server itself is required. Know of Java is preferred.
With Docker | If you are familiar with Linux, this method is the easiest. Can be used in a wide range of environments regardless of Linux distribution. Tuning using kernel parameters is provided as standard, and the environment reproducibility is high. It's also easy to set up an automatic update schedule. | Elementary know of using Docker is required. Also, compared to Jpsonic's war file, its Docker image download size is slightly larger.
With DSM Task Scheduler | If you know the Synology NAS tools, you can operate Docker without using the console at all. Depending on the user, entry barriers may be lower. | Only available on Synology NAS. If you're not using DSM, you'll probably need a tool that allows you to kick a shell without using Terminal.


# Standalone

It is possible to divert the [Airsonic Documentation](https://airsonic.github.io/docs/). There are many different methods, and users who choose this installation method often have a certain level of knowledge. Therefore, detailed explanation will be omitted here. Unlike Airsonic, the shortest command for Jpsonic would be:

`java -Xms512m -Xmx512m -XX:MaxGCPauseMillis=500 -jar jpsonic.war`

This is because modern JVM specifications are different from the Airsonic era. See [Requirements](https://github.com/jpsonic/jpsonic/wiki/Requirements-%E2%80%90-Memory-configuration) for further information.


There are also people who have introduced examples on various distributions. Thank you!

Distribution | 😍Thanks!😂 | Links
-- | -- | --
TrueNAS | ryoh | [zenn.dev](https://zenn.dev/ryoh/articles/6bf3a6add0f024)
CentOS7 | centossrv.com | [centossrv.com](https://centossrv.com/jpsonic.shtml)
CentOS8 | cameserver.com | [cameserver.com](https://www.cameserver.com/centos/jpsonic%e3%82%a4%e3%83%b3%e3%82%b9%e3%83%88%e3%83%bc%e3%83%ab/)
CentOS8 | @qyen | [qiita.com](https://qiita.com/qyen/items/bc53bd7e7597f8caa343)
AlmaLinux8,AlmaLinux9 | centossrv.com | [centossrv.com](https://centossrv.com/almalinux/jpsonic.shtml)

# With App Server


There are many different methods, and users who choose this installation method often have a certain level of knowledge. Therefore, detailed explanation will be omitted here.

If you start Jpsonic as Standalone, the embedded Jetty will be used as App Server(Same as Subsonic, but latest). When deploying jpsonic.war to App Server, both Tomcat and Jetty can be used. See [System Requirements](https://github.com/jpsonic/jpsonic/wiki/Requirements-%E2%80%90-Memory-configuration#system-requirements) for further information.

If you want to use JNDI, you will choose this installation method. If you research on the web regarding JNDI connectivity for Subsonic/Airsonic, the information may be outdated. Jpsonic provides Resource Settings Helper to assist with JNDI settings. It is best to refer to the settings page after logging in.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/b0b8b835-fd8e-4777-add2-d243de972d90)


# Docker

Now, here's the main topic. Standalone or App Server installation procedures are still useful, and depending on the platform, they are a compact deployment step. For this reason, I am deeply grateful to those who publish procedures based on specific cases.

On the other hand, in typical streaming server issues&bug reports, some percentage of these are always related to installation-related issues. Note that many of these can be encapsulated in container-based virtual environments such as Docker. Container virtualization technology hides installation complexity well and can cover most of the issues you need to consider when installing. And it's easy to handle.


## Preparing for installation with Docker

There are some things you need to prepare in advance when installing Jpsonic using Docker. No worries. It's similar to many other media servers.

 - **Create 4 Directories.** Directory to save jpsonic data, Music, Podcasts, Playlists.
 - **Please create a user account to run Jpsonic.** This user must have read and write permissions to the four directories listed above.
 - **Please check your Timezone.**

Please note that sample strings similar to the following are used in the installation instructions:

Items | Sample
-- | --
Directory to save jpsonic data | /volume1/docker/jpsonic-data
Directory of Music | /volume1/Music
Directory of Podcasts | /volume1/Podcasts
Directory of Playlists | /volume1/Playlists
User | jpsonic
Timezone | Asia/Tokyo

Synology DSM-like path names are used in Sample, but there are no special rules for path names. All of these should be tailored to your environment. 

For Synology DSM, you will be doing these on the Browser.

<details>
<summary>Setup preparation using DSM</summary>



The steps shown in this document have been tested on Synology DSM. But, the Docker Compose steps are the same for common Linux. The only point to note is the directory structure(and the hostname), and it can be used as an introductory material without any discomfort.

This section will guide you through the preparations for setup using DiskStation Manager (DSM).

## Install Docker

Install Docker from `Package Center`. It's as easy as clicking. The package name used to be Docker, but since DSM7.2 it is Container Manager.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/eeedd4a0-0efe-476f-a247-9a98d7d5a612)

## Create a shared directory

`File station` can create shared directory.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/426df45f-a598-496d-80a5-99fc4f1f181f)

Create jpsonic-data, Music, Podcasts, Playlists, etc.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/c9f3e19f-1cf1-4aa8-8da5-bbe8550c2b87)

## Create new account to run

It is well known that running Tomcat requires the Tomcat user for secure operation. Jpsonic is exactly the same. User can be created in `Control Panel > User & Group`. In this example, a user named jpsonic has been created.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/6c81ce97-90fc-4545-b255-998964f8007b)

Click Edit and you will be able to change the permissions of the shared directory. 

![image](https://github.com/jpsonic/jpsonic/assets/27724847/a4fad2b9-9a19-42b2-a127-934a02aa9851)

📝By setting appropriate permissions, you can easily share from Windows, etc. You will be able to easily import ripped music data.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/fddbca4f-0f5a-4938-b3c7-ee44e71c4e62)

Note that permission settings can also be done from `File Station`. jpsonic-data is the directory where Jpsonic settings and databases are stored. It wouldn't make much sense to expose it to other users

![image](https://github.com/jpsonic/jpsonic/assets/27724847/e3467e2c-5ad4-44a9-9ab5-3acb6e0a8e28)

</details>

Also, in the case of Synology DSM, if you work mainly on the console, it may be more convenient to create a user for Docker. A note specific to DSM is that by default DSM is configured to run Docker with root privileges. If you don't want to use root user every time you use Docker, we recommend creating an administrative group like this:

<details>
<summary>📝Allow specific users to use Docker commands</summary>

What you do is the same as common Linux, but the commands used will be specific to Synology's OS.

Add group.

```
sudo synogroup --add docker

$ Password:
Group Name: [docker]
Group Type: [AUTH_LOCAL]
Group ID:   [65537]
Group Members:
```

Add YourUserName to Group.

```
sudo synogroup --memberadd docker YourUserName

$ Group Name: [docker]
Group Type: [AUTH_LOCAL]
Group ID:   [65537]
Group Members:
0:[YourUserName]
```

Change docker.sock permissions.

```
sudo chown root:docker /var/run/docker.sock
ll /var/run/docker.sock

$ srw-rw---- 1 root docker 0 Apr 30 12:13 /var/run/docker.sock
```

Reconnect, and restart Docker.

```
sudo synopkgctl stop Docker
sudo synopkgctl start Docker
```

</details>


## With docker-compose

This section will guide you through how to configure Jpsonic container with `docker-compose`. For users who do not want to use the console, see [With DSM Task Scheduler(docker run)](https://github.com/jpsonic/jpsonic/wiki/Installation#with-dsm-task-schedulerdocker-run).

Please check the uid and gid of the user who will run Jpsonic in advance. 

```
$ id jpsonic
uid=1027(jpsonic) gid=100(users) groups=100(users)
```

### Get production.synology.yml

We provide a [production.synology.yml](https://raw.githubusercontent.com/jpsonic/jpsonic/master/install/docker/production.synology.yml) that assumes a standard Synology DS220+ configuration. Diversion to general Linux is possible. Get it and edit it.

```
wget https://raw.githubusercontent.com/jpsonic/jpsonic/master/install/docker/production.synology.yml
vi production.synology.yml
```
 - Please change the volume paths of the four directories created in advance.
 - Please enter the uid/gid of the user you created in advance.
 - Please rewrite Timezone.
 - Please enter the Port used for HTTP/UPnP in JPSONIC_PORT/UPNP_PORT.
 - It is possible to adjust the memory used according to the number of songs. See [Memory Requirements](https://github.com/jpsonic/jpsonic/wiki/Requirements-%E2%80%90-Memory-configuration#memory-requirements).

### Run docker-compose

After rewriting the settings, just run the following command.

```docker-compose -f production.synology.yml up -d```

After startup, production.synology.yml is not needed, so there is no problem in deleting it. However, if you want to delete the container and recreate it, or if you plan to move it to another environment, it is a good idea to back production.synology.yml up. This file will also be useful if you want to create an integrated environment with an HTTP server or external database.

## With DSM Task Scheduler(docker run)

Let's create a User-defined-script.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/9b05eaa3-742c-4ded-95f3-fdbe341676fe)

Name it as you like. If a user  to run Docker has been created, it is best to use that user. See [Preparing for installation with Docker](https://github.com/jpsonic/jpsonic/wiki/Installation#preparing-for-installation-with-docker). Otherwise, using the root user is your only option. In this case, we may need to send you a warning and confirmation email. Jpsonic reads and writes files with the specified user privileges, so there is no big problem in using the root user for creating container.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/45301b31-33d6-49a0-86de-a8a43744fcdd)

Since it is not something that is executed regularly, there is no problem in specifying it on the same day.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/9db5b5fc-e2f5-4c81-a47d-da31e4163510)

Write the spell in the Run command text area.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/05def81b-b4fe-4a30-9e3d-747ea6519381)

#### Run command

The spell written here is the docker command itself. (For Synology NAS, using this eliminates the need for SSH console configuration.)

```
docker run -d \
   --name jpsonic \
   --net=host \
   --hostname=SynologyNAS \
   --pid=host \
   --label=com.centurylinklabs.watchtower.enable=true \
   -v <Path to jpsonic Data directory>:/jpsonic/data \
   -v <Path to jpsonic Music directory>:/jpsonic/music \
   -v <Path to jpsonic Podcasts directory>:/jpsonic/podcasts \
   -v <Path to jpsonic Playlists directory>:/jpsonic/playlists \
   --memory=<Docker max memory> \
   --memory-swappiness=1 \
   -e JAVA_OPTS='-Xms<Java max memory> -Xmx<Java max memory> -XX:+UseG1GC -XX:MaxGCPauseMillis=500' \
   -e JPSONIC_PORT=<Port number used for HTTP> \
   -e UPNP_PORT=<Port number used for UPnP> \
   -e USER_ID=$(id -u <User for running Jpsonic>) \
   -e GROUP_ID=$(id -g <User for running Jpsonic>) \
   -e TIME_ZONE=<Your Timezone> \
   -e CONTEXT_PATH=/ \
   -e BANNER_MODE=OFF \
   -e TINI_SUBREAPER=true \
   --stop-timeout=30 \
   jpsonic/jpsonic:latest
```

<details>
<summary>Sample</summary>

```
docker run -d \
   --name jpsonic \
   --net=host \
   --hostname=SynologyNAS \
   --pid=host \
   --label=com.centurylinklabs.watchtower.enable=true \
   -v /volume1/docker/jpsonic-data:/jpsonic/data \
   -v /volume1/Music:/jpsonic/music \
   -v /volume1/Podcasts:/jpsonic/podcasts \
   -v /volume1/Playlists:/jpsonic/playlists \
   --memory=1024m \
   --memory-swappiness=1 \
   -e JAVA_OPTS='-Xms640m -Xmx640m -XX:+UseG1GC -XX:MaxGCPauseMillis=500' \
   -e JPSONIC_PORT=4040 \
   -e UPNP_PORT=4041 \
   -e USER_ID=$(id -u jpsonic) \
   -e GROUP_ID=$(id -g jpsonic) \
   -e TIME_ZONE=Asia/Tokyo \
   -e CONTEXT_PATH=/ \
   -e BANNER_MODE=OFF \
   -e TINI_SUBREAPER=true \
   --stop-timeout=30 \
   jpsonic/jpsonic:latest
```
</details>

 - Please enter the volume paths of the four directories to【Path to ***】.
 - Please enter the user you created in advance to 【User for running Jpsonic】.
 - Please enter Timezone to【Your Timezone】.
 - Please enter the Port used for HTTP/UPnP in 【Port number used for ***】.
 - Please rewrite 【Docker max memory】and 【Java max memory】. It is possible to adjust the memory used according to the number of songs. See [Memory Requirements](https://github.com/jpsonic/jpsonic/wiki/Requirements-%E2%80%90-Memory-configuration#memory-requirements).

Run it after saving.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/244e4833-0f25-45e4-8eb4-4078b91c65ba)

#### Notes on docker commands

[production.synology.yml](https://raw.githubusercontent.com/jpsonic/jpsonic/master/install/docker/production.synology.yml) and docker commnd are not chicken and egg. It originally came from docker commands. However, docker commands are very complicated. Yes, it's very complicated. Jpsonic first provided production.synology.yml to simplify this.

Please note that the above docker commands are limited to what you need. Several options are available. Paramaters whose names are written in uppercase letters in production.synology.yml can be added in the docker command using the `-e <NAME>=<Value>` format. 






# After starting

## Login

The database will be constructed at the first startup, so please wait for a while. If you haven't changed the port setting in production.synology.yml, you can access it at the following address.

`http://<YourHostIP>:4040`

The user name and password immediately after installation is `admin`. Remember to change your password after logging in.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/552afcc3-e72a-4cd0-8630-e522f941339e)

## UPnP Settings

Well, if you use NAS, UPnP will be very convenient. Unlike Subsonic and Airsonic, JPsonic's UPnP supports browsing various tree nodes such as indexes. BubbleUPnP and Hi-Fi Cast outperform all Subsonic apps when it comes to browsing and searching usability, playing ability, and device connectivity.

UPnP settings can be found in `Settings > UPnP`. Specify an accessible address within the LAN for the LAN Server address. You are probably using it when logging in.

`http://<YourHostIP>:4040`

![image](https://github.com/jpsonic/jpsonic/assets/27724847/554cbe0a-ea81-402d-95bf-4523a37fb9d2)

UPnP is a protocol intended for use within a limited segment of a LAN. Do not enable it above the router.

## UPnP App Settings

Some UPnP apps implement search correctly according to the UPnP specification, while others only support local search. Currently, the best UPnP app among Android Apps is [BubbleUPnP for DLNA/Chromecast](https://play.google.com/store/apps/details?id=com.bubblesoft.android.bubbleupnp), but BubbleUPnP supports both server side and local. Therefore, when using BubbleUPnP, it is a good idea to check whether server-side search is performed correctly.

This setting can be done in `Devices > Jpsonic > Settings`.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/6bfb0155-66ac-4036-9862-1a428efbe8c4)

Enable Force server-side search.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/4a227150-b1e7-4c62-b920-4aad06b95435)

Although Jpsonic uses a Japanese search engine, we believe it has the highest search accuracy of all servers that support the Subsonic API, regardless of target language. Designed with diversity in mind, searche targets include sorting tags and can be easily linked to voice input in any language using auxiliary input. Composer is also available as an option. Note that search accuracy will be degraded in apps that do not support server-side search. Also, the speed target is 500ms or less, which is the same as DLNA. Using Jpsonic's server-side search for large libraries will likely outperform local search, even in terms of speed.

The result of UPnP search depends on the Client implementation, but in most cases it is an Artist/Album/Songs search. Web pages, Subsonic Apps, and UPnP Apps will return exactly the same search results if you only use Jpsonic and apps with the correct API implementation. 

## Shutdown

DSM help says something like this :

> Synology has developed an optimized Docker management GUI for users to create and manage containers in DSM. You may find step-by-step instructions in the relevant pages.

This is a good place to stop or restart Jpsonic. 

![image](https://github.com/jpsonic/jpsonic/assets/27724847/2a900f20-e15b-4d70-b861-58ea19758f4c)

Jpsonic's Docker image supports graceful shutdown and exit codes will be properly notified to the platform. A warning will appear in "Notifications" if an unwanted shutdown occurs.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/61d72b84-7fea-4f95-964e-adcf714c54f1)


## Auto update settings

[Watchtower](https://containrrr.dev/watchtower/) can be used to easily schedule automatic updates of your Docker images. Jpsonic may release patches for library updates, urgent issues, and issues pointed out by users after the release. In particular, library updates are cumulatively released at a certain frequency, so if you leave it to automatic updates, you will be able to save time and effort. Linux-side components included in Docker will also be modernized when patches are released.


### With docker-compose

Get **docker-compose.watchtower.yml**.

```
wget https://raw.githubusercontent.com/jpsonic/jpsonic/master/install/docker/docker-compose.watchtower.yml
vi docker-compose.watchtower.yml
```

Check the TIME_ZONE, also the Cron schedule (by default the check will be done at 1:00 AM every day). After rewriting the settings, just run the following command.

```docker-compose -f docker-compose.watchtower.yml up -d```

### With DSM Task Scheduler

It's a famous tool, so if you search, you're sure to find it.

 - [Synology: 30 Second Watchtower Install Using Task Scheduler & Docker](https://mariushosting.com/synology-30-second-watchtower-install-using-task-scheduler-docker/)
