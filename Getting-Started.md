# Getting Started
## Prerequesite
  - Docker Compose [Installation Guide ](https://docs.docker.com/compose/install/)
## Deploy Services
  * Clone the repository
  * At root project, executes this : `docker-compose up -d --build`
## LDAP : Create User and Group
  * Go to [LDAP UI](https://localhost:3454)
  * Connect with administrator account
     - User : cn=admin,dc=example,dc=org
     - Password : admin
  * Add group "gerrit" of type Unit Group
  * Add gerrit subgroups "people" and "groups" of type Unit Group
  * Add a user of type posixAccount in people group (ex: Pipo Yolo)
## Gerrit
  * Go to [Gerrit](http://localhost:8080)
  * Enter the user id (i.e. pyolo for Pipo Yolo) and its password