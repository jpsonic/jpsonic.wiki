
# Overview

This document explains how to run Jpsonic and how to configure automatic updates.

## Installation method variations

There are several ways to deploy Jpsonic in a production environment.

 - Standalone
 - With Appserver
 - With Docker
 - With DSM Task Scheduler

Each method requires slightly different prerequisite knowledge, so the learning curve may be different.


  | Standalone | Appserver | Docker | DSM Task Scheduler
-- | -- | -- | -- | --
General knowledge of Linux commands | 〇 | 〇 | 〇 | (〇)
Knowledge of Java Appserver | | 〇 |   |  
Knowledge of Docker | |   | 〇 | (〇)

Each has pros and cons.

Installation method | Pros | Cons
-- | -- | --
Standalone | This is known as the most popular and basic method. You'll find many similar examples of Sonic Server on the web. The deployment size is the smallest because it is only the Jpsonic main body. | The total number of setting items is large. Depending on the distribution, FFmpeg may not be easily available and conpile may be required.
With Appserver | Deployment is easy if you already have Tomcat or Jetty running. You can override Jpsonic's Thread and Database pooling settings. | Management of the app server itself is required. Knowledge of Java is preferred.
With Docker | If you are familiar with Linux, this method is the easiest to deploy and remove. Can be used in a wide range of environments regardless of Linux distribution. Tuning using kernel parameters is provided as standard. Automatic updates are easy. | Knowledge of using Docker is required.
With DSM Task Scheduler | If you haven't seen this before, you may not know it, but it's a tool for pasting a shell into a text area and executing it. If there is enough precedent, it is even possible to use Docker images with Copy & Paste. If you know the standard NAS tools, you can operate Docker without using the console at all. | Only available on Synology NAS.


#  Standalone or App server

It is possible to divert the [Airsonic Documentation](https://airsonic.github.io/docs/). There are many different installation methods, and users who choose this installation method often have a certain level of knowledge. Therefore, detailed explanation will be omitted here.

Unlike Airsonic, the shortest command for Jpsonic would be:

`java -Xms512m -Xmx512m -XX:MaxGCPauseMillis=500 -jar jpsonic.war`

The reason for this is that it takes into consideration the requirements of Jpsonic, and the specifications are different from the JVM of Airsonic's era. See [Requirements](https://github.com/jpsonic/jpsonic/wiki/Requirements-%E2%80%90-Memory-configuration) for further information.

There are also people who have introduced examples on various distributions. Thank you!

Distribution | 😍Thanks!😂 | Links
-- | -- | --
TrueNAS | ryoh | [zenn.dev](https://zenn.dev/ryoh/articles/6bf3a6add0f024)
CentOS7 | centossrv.com | [centossrv.com](https://centossrv.com/jpsonic.shtml)
CentOS8 | cameserver.com | [cameserver.com](https://www.cameserver.com/centos/jpsonic%e3%82%a4%e3%83%b3%e3%82%b9%e3%83%88%e3%83%bc%e3%83%ab/)
CentOS8 | @qyen | [qiita.com](https://qiita.com/qyen/items/bc53bd7e7597f8caa343)
AlmaLinux8,AlmaLinux9 | centossrv.com | [centossrv.com](https://centossrv.com/almalinux/jpsonic.shtml)


# Setup preparation using DSM

WIP: The following is being edited, now.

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

# Setup with docker-compose

This section will guide you through how to configure Jpsonic container using Docker commands. Make sure that SSH can be used in advance. A note specific to DSM is that by default DSM is configured to run Docker with root privileges. If you don't want to use root user every time you use Docker, we recommend creating an administrative group like this:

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

## Get production.synology.yml

We provide a production.synology.yml that assumes a standard Synology DS220+ configuration. Diversion to general Linux is possible. Get it and edit it.

```
wget https://raw.githubusercontent.com/jpsonic/jpsonic/master/install/docker/production.synology.yml
vi production.synology.yml
```

Change some settings. **Be sure to check at least the following!**

 - USER_ID
 - GROUP_ID
 - TIME_ZONE
 - Check if the path of the directory volume that you have already created is correct.

Find the ID of the account to run Jpsonic that you created in the previous section.

```
$ id jpsonic
uid=1027(jpsonic) gid=100(users) groups=100(users)
```

It looks like uid=1027, gid=100.


## Run docker-compose

After rewriting the settings, just run the following command.

```docker-compose -f production.synology.yml up -d```

## After starting

The database will be constructed at the first startup, so please wait for a while. If you haven't changed the port setting in production.synology.yml, you can access it at the following address.

`http://<yourNasIP>:4040`

The user name and password immediately after installation is `admin`. Remember to change your password after logging in.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/552afcc3-e72a-4cd0-8630-e522f941339e)


Well, if you use NAS, UPnP will be very convenient. Unlike Subsonic and Airsonic, JPsonic's UPnP supports browsing various tree nodes such as indexes. BubbleUPnP and Hi-Fi Cast outperform all Subsonic apps when it comes to browsing and searching usability, playing ability, and device connectivity.

UPnP settings can be found in `Settings > UPnP`. Specify an accessible address within the LAN for the LAN Server address. You are probably using it when logging in.

`http://<yourNasIP>:4040`

![image](https://github.com/jpsonic/jpsonic/assets/27724847/554cbe0a-ea81-402d-95bf-4523a37fb9d2)

UPnP is a protocol intended for use within a limited segment of a LAN. Do not enable it above the router.

## Precautions when stopping

DSM help says something like this :

> Synology has developed an optimized Docker management GUI for users to create and manage containers in DSM. You may find step-by-step instructions in the relevant pages.

This is a good place to stop or restart Jpsonic. 

![image](https://github.com/jpsonic/jpsonic/assets/27724847/2a900f20-e15b-4d70-b861-58ea19758f4c)

Jpsonic's Docker image supports graceful shutdown and exit codes will be properly notified to the platform. A warning will appear in "Notifications" if an unwanted shutdown occurs.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/61d72b84-7fea-4f95-964e-adcf714c54f1)


# Automatic update settings

[Watchtower](https://containrrr.dev/watchtower/) can be used to easily schedule automatic updates of your Docker images. Jpsonic may release patches for library updates, urgent issues, and issues pointed out by users after the release. In particular, library updates are cumulatively released at a certain frequency, so if you leave it to automatic updates, you will be able to save time and effort. Linux-side components included in Docker will also be modernized when patches are released.


Get **docker-compose.watchtower.yml**.

```
wget https://raw.githubusercontent.com/jpsonic/jpsonic/master/install/docker/docker-compose.watchtower.yml
vi docker-compose.watchtower.yml
```

Check the TIME_ZONE, also the Cron schedule (by default the check will be done at 1:00 AM every day). After rewriting the settings, just run the following command.

```docker-compose -f docker-compose.watchtower.yml up -d```
