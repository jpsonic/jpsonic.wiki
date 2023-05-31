
# Overview

This document describes how to run Jpsonic on a Docker container and how to set automatic updates. Of course, like Subsonic and Airsonic, Jpsonic can be run standalone without Docker or deployed to Tomcat. There are also people who have introduced examples on various distributions. Thank you!

Distribution | 😍Thanks!😂 | Links
-- | -- | --
TrueNAS | ryoh | [zenn.dev](https://zenn.dev/ryoh/articles/6bf3a6add0f024)
CentOS7 | centossrv.com | [centossrv.com](https://centossrv.com/jpsonic.shtml)
CentOS8 | cameserver.com | [cameserver.com](https://www.cameserver.com/centos/jpsonic%e3%82%a4%e3%83%b3%e3%82%b9%e3%83%88%e3%83%bc%e3%83%ab/)
CentOS8 | @qyen | [qiita.com](https://qiita.com/qyen/items/bc53bd7e7597f8caa343)
AlmaLinux8,AlmaLinux9 | centossrv.com | [centossrv.com](https://centossrv.com/almalinux/jpsonic.shtml)

The steps shown in this document have been tested on Synology DSM. But, the Docker Compose steps are the same for common Linux. The only point to note is the directory structure(and the hostname), and it can be used as an introductory material without any discomfort.

# Setup preparation using DSM

This section will guide you through the preparations for setup using DiskStation Manager (DSM).

![image](https://github.com/jpsonic/jpsonic/assets/27724847/8cece785-54ab-4758-9c1c-f87b298e5e45)


## Install Docker

Install Docker from `Package Center`. It's as easy as clicking.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/0385adbd-73dc-4f4e-82ed-f04bef447cba)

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

This section will guide you through how to configure Jpsonic container using Docker commands. Make sure that SSH can be used in advance. A note specific to DSM is that by default DSM is configured to run Docker with root privileges. If you don't want to use root privileges every time you use Docker, we recommend creating an administrative group like this:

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
