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
