# Introduction

**renting-services** contains Renting services project, which is a web application (WAR) with Rest renting services.

This module is used by mobile application and any integration to an external system.

The project uses this technologies :
* Java EE platform: Servlets / JSP and JPA.
* Resteasy for rest services.
* Apache Tomcat 8
* Keycloak connector for security.
* Database MySQL / MariaDB.
* Centos 7.

# Installation

If you do it manually, you have to:
1. Create database and import schema and data in MySQL / MariaDB.
2. Copy WAR file in $TOMCAT_HOME/webapps directory 
3. Create directory $TOMCAT/HOME/Catalina/drivip.neodoo.es
4. Create context file ROOT.xml, configure jndi database access (jdbc/knightrider) and copy to $TOMCAT/HOME/Catalina/drivip.neodoo.es

If you prefer, you can execute vagrant from parent project and the project will be deployed automatically.

# REST API

This is a list of REST services used in our mobile application but also an API for external integration.

## Get unlocked vehicle listingGet unlocked vehicle listing

returns a list with available free vehicles

**GET** http://drivip.neodoo.es:8080/api/1/vehicles/state/unblocked

### **Parameters**

### **Request**

**Headers**

### **Response**

**Headers:**
Content-Type:application/json

**Body:**

    {  
      "response":[  
        {  
          "id_vehicle":1,  
          "state":"online",  
          "rent_state":"free",  
          "color":"rojo",  
          "vin":"1010DKR",  
          "battery_level":40,  
          "battery_range":99.0,  
          "latitude":41.6563497,  
          "longitude":-0.876566,  
          "inside_temp":0.0,  
          "outside_temp":0.0,
          "sun_roof":true,  
          "model":"S"  
        }  
      ],  
      "count":1  
    }  

***

## Obtener el vehículo bloqueado si existe

returns the vehicle blocked if exists

**GET** http://drivip.neodoo.es:8080/api/1/vehicles/state/blocked?username=email

### **Parameters**
_____email_____: the email of the username. example:alejandro@gmail.com

### **Request**

**Headers:**

### **Response**
**Headers:**
Content-Type:application/json

    {
      "response":[
        {
          "id_vehicle":1,
          "state":"online",
          "rent_state":"reserved",
          "color":"rojo",
          "vin":"1010DKR",
          "battery_level":40,
          "battery_range":99.0,
          "latitude":41.6563497,
          "longitude":-0.876566,
          "inside_temp":0.0,
          "outside_temp":0.0,
          "sun_roof":true,
          "model":"S"   
        }
      ],
      "count":1
    }

***

## Obtener el vehículo con el que se está viajando si existe

returns a list with rented cars

**GET** http://drivip.neodoo.es:8080/api/1/vehicles/state/traveling?username=email

### **Parameters**
_____email_____: The email of the user. Example: alejandro@gmail.com  

### **Request**

**Headers:**

### **Response**
**Headers:**
Content-Type:application/json

    {
      "response":[
        {
          "id_vehicle":3,
          "state":"online",
          "rent_state":"rented",
          "color":"azul",
          "vin":"1818GGJ",
          "battery_level":90,
          "battery_range":454.0,
          "latitude":41.65021,
          "longitude":-0.8799,
          "inside_temp":0.0,
          "outside_temp":0.0,
          "sun_roof":true,
          "model":null
        }
      ],
      "count":1
    }

***

## Bloquear un vehículo

Block a vehicle

**POST** http://drivip.neodoo.es:8080/api/1/vehicles/vehicle_id/block?username=email

### **Parameters**
_____email_____:the email of the user. example:alejandro@gmail.com  
_____vehicle_id_____: the id of the vehicle. example:1

### **Request**

**Headers:**
Authorization:Bearer {access_token}

### **Response**
**Headers:**
Content-Type:application/json

    {
      "response":{
        "result":true,
        "reason":""
      }
    }

***

## Desbloquear el vehiculo

Unblock the vehicle

**POST** http://drivip.neodoo.es:8080/api/1/vehicles/vehicle_id/unblock?username=email

### **Parameters**
_____email_____:the email of the user. example:alejandro@gmail.com  
_____vehicle_id_____: the id og the vehicle. example:1  

### **Request**

**Headers:**
Authorization:Bearer {access_token}

### **Response**
**Headers:**
Content-Type:application/json
   
    {
      "response":{
        "result":true,
        "reason":"Your vehicule is unblocked"
      }
    }

***

## Comenzar viaje con el vehículo

Start travel

**POST** http://drivip.neodoo.es:8080/api/1/vehicles/vehicle_id/travel_start?username=email

### **Parameters**
_____email_____:the email of the user. example:alejandro@gmail.com  
_____vehicle_id_____: the id og the vehicle. example:1

### **Request**

**Headers:**
Authorization:Bearer {access_token}

### **Response**
**Headers:**
Content-Type:application/json
   
    {
      "response":{
        "result":true,
        "reason":"Ha comenzado su alquiler"
      }
    }

***

## Finalizar viaje del coche

finishes the travel of the car and returns the rental price

**POST** http://drivip.neodoo.es:8080/api/1/vehicles/vehicle_id/travel_finish?username=email

### **Parameters**
_____email_____:the email of the user. example:alejandro@gmail.com  
_____vehicle_id_____: the id og the vehicle. example:1

### **Request**

**Headers**
Authorization:Bearer {access_token}

### **Response**
**Headers:**
Content-Type:application/json

    {
      "response":{
        "result":true,
        "reason":"9.55"
      }
    }

***

## Ver datos del viaje en curso

returns information about the rented car

**GET** http://drivip.neodoo.es:8080/api/1/customer/traveling_details?username=email

### **Parameters**
_____email_____: The email of the user. Example: alejandro@gmail.com  

### **Request**

**Headers**
Authorization:Bearer {access_token}

### **Response**
**Headers:**
Content-Type:application/json

    {
      "response":{
        "battery_start":90,
        "date_start":1505331391000
      }
    }

***

## Ver el perfil

returns information about the user

**GET** http://drivip.neodoo.es:8080/api/1/customer/profile?username=email

### **Parameters**
_____email_____: the email of the username. example:alejandro@gmail.com

### **Request**

**Headers**
Authorization:Bearer {access_token}

### **Response**
**Headers:**
Content-Type:application/json

    {
      "response":{
        "num_travels":6,
        "cost":92.39,
        "time":2.6396935E7,
        "average":15.4,
        "name":"alejandro"
      }
    }

***

## Listar los viajes del usuario

returns a list of user travels trips

**GET** http://drivip.neodoo.es:8080/api/1/customer/travels?username=email

### **Parameters**
_____email_____: the email of the username. example:alejandro@gmail.com

### **Request**

**Headers**
Authorization:Bearer {access_token}

### **Response**
**Headers:**
Content-Type:application/json

    {
      "response":[
        {
          "vin":"1818GGJ",
          "model":"X",
          "date_start":1505209861000,
          "latitude_start":41.65021,
          "longitude_start":-0.8799,
          "date_end":1505209887000,
          "latitude_end":41.65021,
          "longitude_end":-0.8799,
          "cost":0.09,
          "time":25755.0
        }
      ],
      "count":1
    }

***


## Registrar en la base de datos

registers the customer in the system

**POST** http://drivip.neodoo.es:8080/api/1/customer/register?username=email&password=password&name=name&surname=surname&birthday=birthday&phone=phone&driveNumber=driveNumber&driveDate=driveDate&creditNumber=creditNumber&creditCardName=creditCardName&creditCardCVS=creditCardCVS&creditCardDate=creditCardDate

### **Parameters**
_____email_____: The email of the user. Example: alejandro@gmail.com  
_____password_____: The password of the user. Example: password123$     
_____name_____: The name of the user. Example: Alejandro.  
_____surname_____: The surname of the user. Example: Hernandez Pardos.  
_____birthday_____: The birthday of the user. Example: 1999-01-01   
_____phone_____: The phone number of the suer. Example:666666666  
_____driveNumber_____: The number of the user's driving license. Example:12345678j  
_____driveDate_____: The Expiration date of the user's driving license. Example: 1999-01-01  
_____creditNumber_____: The number of the user's credit card. Example: 1234567898765  
_____creditCardName_____: The name of the credit card owner. Example Alejandro Hernandez Pardos  
_____creditCardCVS_____: The CVS of the credir card. Example: 123  
_____creditCardDate_____: The Expiration date of the user's credit card. Example: 1999-01-01  


### **Request**

**Headers**

### **Response**
**Headers:**
Content-Type:application/json

    {
      "response":{
        "result":true,
        "reason":"Usuario registrado correctamente"
      }
    }

***
