**Vagrant** creates a virtual machine in **Virtualbox** and it is automatically installed with **Ansible** scripts

More info in [Vagrant](https://www.vagrantup.com), [Ansible](https://www.ansible.com) and [Virtualbox](https://www.virtualbox.org) websites.

# How to start

In root project directory, you have to execute `vagrant up` and a virtual machine will be created and started in VirtualBox.

Once started, you can log to server with `vagrant ssh`.

# Architecture

We have created a minimal architecture for the project, although it should evolve into production environments.

By default, automation generates a server with the following elements:
* Centos 7
* Java 1.8
* Apache Tomcat 8.5
* Keycloak 3.2.1.Final 
* MariaDB

[[https://github.com/neodoo/knightrider/blob/master/documentation/img/architecture_minimal.png|alt=Minimal architecture]]

## Apache Tomcat

This is the web container where services that simulate the Tesla API and the REST calls of the application are hosted.

All Tomcat ports are shifted 10000.

You can access with http://localhost:18080

_The Web Container hosts a WAR project with REST API, services invoked from the mobile application._

More info in [Tomcat website](http://tomcat.apache.org/).

## Keycloak

This is the authentication server.

You can access server with http://localhost:8080 or directly with ip server.

We have also created a keycloak user we can use for accessing to admin web page:
* Username: admin
* Password: .admin8$

_This server allows to authenticate to others systems such as REST services._

More info in [Keycloak website](http://www.keycloak.org/).

## MariaDB

This is the database.
