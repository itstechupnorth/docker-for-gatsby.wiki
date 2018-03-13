# New Project Workflow

How to map a new container to a new project. 

## Prerequisites

* <a href='https://www.wikidata.org/wiki/Q15206305' rel='tag'>Docker</a> running
* A [[Gatsby Build |GatsbyBuild]]

## Recipe

### Set Up Project

#### Get The Initial Project Code

Typically by cloning.

For example <a href='https://github.com/itstechupnorth/gatsby-starter-coming-soon'>gatsby-starter-coming-soon</a>, a simple minimal starter suitable for testing deployments and porting sites. 

```bash
tun@argos ~/source $ git clone git@github.com:itstechupnorth/gatsby-starter-coming-soon.git
Cloning into 'gatsby-starter-coming-soon'...
remote: Counting objects: 5, done.
remote: Compressing objects: 100% (5/5), done.
remote: Total 5 (delta 0), reused 0 (delta 0), pack-reused 0
Receiving objects: 100% (5/5), done.
```

#### Open Project Directory

```bash
tun@argos ~/source $ cd gatsby-starter-coming-soon/
```

#### Update Permissions

See [[Mapping Docker Users and Groups|MappingDockerUsersAndGroups]] for an explanation

##### Own By Shared Group

For example, when ```docker-volume``` is the local group sharing the gatsby GID in Docker

```bash 
tun@argos ~/source/gatsby-starter-coming-soon $ chgrp -R docker-volume .
```

##### Writable by Shared Group 

```
tun@argos ~/source/gatsby-starter-coming-soon $ chmod -R g+w .
```

##### Inherit shared group 

setgid to override primary group ID with directory group ID

```bash
tun@argos ~/source/gatsby-starter-coming-soon $ chmod g+s .
```
### Set Up Container

In the project directory

#### Find Image

Use ```docker images``` to find image.

For example

```bash
tun@argos ~/source/gatsby-starter-coming-soon $ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
<none>              <none>              d81263a4ef1f        2 days ago          347MB
<none>              <none>              a6cfce1aa6b9        2 days ago          201MB
<none>              <none>              3e88d4eccca7        2 days ago          122MB
```

And note ```IMAGE ID``` for example ```d81263a4ef1f```

#### Run New Container

Run new container from the image by (for example ```d81263a4ef1f```) with project directory mounted as ```/usr/app```

```bash
tun@argos ~/source/gatsby-starter-coming-soon $ docker run -d -it --mount type=bind,source="$(pwd)",target=/usr/app d81263a4ef1f
c28aa5345f536ded1081c4794984b876748fc3bf124acb89596a193b33e61e2e
```

Note container ID is ```c28aa5345f536ded1081c4794984b876748fc3bf124acb89596a193b33e61e2e```

#### Discover Container Name

For example, container ```c28aa5345f53``` is named ```upbeat_hypatia```

```bash
tun@argos ~/source/gatsby-starter-coming-soon $ docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
c28aa5345f53        d81263a4ef1f        "/bin/sh"           2 minutes ago       Up 2 minutes                            upbeat_hypatia
```

#### Open Terminal 

Open terminal to continue with [[Daily Development | DailyDevelopment]].

```bash
tun@argos ~/source/gatsby-starter-coming-soon $ docker exec -it upbeat_hypatia /bin/bash
bash-4.4$ 
```

Be prepared to run ```npm install```