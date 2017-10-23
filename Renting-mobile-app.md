# Introduction

**renting mobile app** contains the mobile application.

The project uses this technologies :
* Apache Cordova.
* Ionic 2.
* Android sdk.

# Installation

You have to:
1. Execute the command: "ionic cordova run android" in the "drivip" folder.
2. Copy to your phone the file: $drivip/platforms/android/build/outputs/apk/android-debug.apk
3. install the apk and you can start to use it.

# Mobile App

In the Home page, we can see our city map, in this case Zaragoza, with all the unblocked cars. In this page we can see the unblocked cars in green and orange. Green means the car has more than 65% of battery, orange has less than 65%. The black point is the user position.

![](http://imagizer.imageshack.us/v2/1024x768q90/923/NtODYm.jpg)

In this picture we can see 4 unblocked cars and our position. In the next picture we can see 3 unblocked cars and our blocked car.

![](http://imagizer.imageshack.us/v2/1024x768q90/924/zeyBPP.jpg)

In this page we have 3 GET request between the client and the server.

1. http://localhost:8080/renting-services/api/1/vehicles/state/traveling?username=
2. http://localhost:8080/renting-services/api/1/vehicles/state/unblocked
3. http://localhost:8080/renting-services/api/1/vehicles/state/blocked?username=

This request don't need authentication so all user can see the unblocked vehicles.
Here we can see the schema.

![](http://imagizer.imageshack.us/v2/1024x768q90/923/uSL8vy.png)

If we select a car we can see details of it and we can choose if we want to block the car or start traveling with it. Here we can se the picture.

![](http://imagizer.imageshack.us/v2/1024x768q90/924/DTccOo.jpg)

If we touch the information panel this will become larger and show more information. Here we can see the picture.

![](http://imagizer.imageshack.us/v2/1024x768q90/922/2vARId.jpg)

When we rent a car, we only see our rented car in the home page. we can see it in this picture.

![](http://imagizer.imageshack.us/v2/1024x768q90/924/gppbWH.jpg)

In this case the client only do 1 request to the server and with the response we know that we are traveling so we don't need see the other vehicles.

1. http://localhost:8080/renting-services/api/1/vehicles/state/traveling?username=

Here we can see the schema.

![](http://imagizer.imageshack.us/v2/1024x768q90/923/5vrYYA.png)

If we want to block a car or to start a travel we need authentication, this means that we need to be registered in our system. If we are already registered when blocking a car we will make a request to our keycloak server that will return the access token with which we can make the protected calls. Once we have the token we must include it in all calls that require authentication. Here we can see the schema for block a car.

![](http://imagizer.imageshack.us/v2/1024x768q90/923/o7Dr8Y.png)

And here we can see the schema for rent a car. In these two cases we will have to obtain the token before communicating with our server.

![](http://imagizer.imageshack.us/v2/1024x768q90/924/nIgmPW.png)

When we are traveling with one car we can select our car and we can see details from the travel. Here we can see the picture.

![](http://imagizer.imageshack.us/v2/1024x768q90/923/QNdnR8.jpg)

When we touch our traveling car we do another request to the server this time we need authentication so first we obtain the acces token from the keycloak server:

1. http://localhost:9080/auth/realms/knightrider_realm/protocol/openid-connect/token
2. http://localhost:8080/renting-services/api/1/customer/traveling_details?username=

Here we can see the schema.

![](http://imagizer.imageshack.us/v2/1024x768q90/923/rMk0Sj.png)

If we finish our travel we have to do 3 request.

1. http://localhost:9080/auth/realms/knightrider_realm/protocol/openid-connect/token
2. http://localhost:8080/renting-services/api/1/customer/travel_finish?username=
3. http://{vehicleIp}:8080/car-services/api/1/vehicle/{vehicleId}/command/door_lock

Here we can see the schema.







