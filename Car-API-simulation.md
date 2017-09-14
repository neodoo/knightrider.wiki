We have taken as reference the same specifications of the **Tesla API** to take as base to export to the **OSVehicle** project.

More info in [Tesla](http://www.tesla.com) and [OSVehicle](https://www.osvehicle.com) projects.

# Tesla Model S JSON

We have used the unofficial documentation from Tim Dorr.

List of features functionality to monitor and control the Model S remotely :

* Authentication
    * Tokens
        * Get an Access Token
* Vehicles
    * Vehicle Collection
        * List all Vehicles 
    * States and Settings
        * Mobile Access
        * Charge State
        * Climate Settings
        * Driving and Position
        * GUI Settings
        * Vehicle State
* Vehicle Commands
    * Wake Up Car
    * Set Valet Mode 
    * Reset Valet PIN
    * Open Charge Port
    * Set Charge Limit to Standard
    * Set Charge Limit to Max Range
    * Set Charge Limit
    * Start Chagrging
    * Stop Charging
    * Flash Lights
    * Honk Horn
    * Unlock Doors
    * Lock Doors
    * Set Temperature
    * Start HVAC System
    * Stop HVAC System
    * Move Pano Roof
    * Remote Start
    * Open Trunk/Frunk

More info in [Tim Dorr documentation](http://docs.timdorr.apiary.io).

# WAR application

The project is a WAR application that implements the Tesla API specification.

This project is made with Java EE platform using servlets, JPA and REST services. 

Although we have all these services our mobile rental car application will only use the services of **Driving and Position**, **Unlock Doors** and **Lock Doors**, in the future probably we will use **Climate Settings** and **Set Temperature** too.
