We are using Vagrant and Ansible for automate IT project.

You need Virtualbox, Vagrant and Ansible.

In root project directory, you have to execute `vagrant up` and a virtual machine will be created and started in VirtualBox.

Once started, you can log to server with `vagrant ssh`.

# Server

This server has: 
* Centos 7
* Java 1.8
* Apache Tomcat 8.5
* Keycloak 3.2.1.Final 
* MariaDB

## Apache Tomcat

All Tomcat ports are shifted 10000.

You can access with http://localhost:18080

_The Web Container hosts a WAR project with REST API, services invoked from the mobile application._

## Keycloak

By default, ports 8080 and 9990 are redirect to localhost.  

You can access server with http://localhost:8080 or directly with ip server.

We have also created a keycloak user we can use for accessing to admin web page:
* Username: admin
* Password: .admin8$

_This server allows to authenticate to others systems such as REST services._

More info in [Keycloak website](http://www.keycloak.org/).

## MariaDB

This is the database used by the project.

# keycloak-client project

This is only a small project for testing class we will use in other projects for manage users.

There's also a main class for initialise Keycloak configuration with a realm, client and user for Knightrider application.
