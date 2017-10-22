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

In the Home page, we can see our city map, in this case Zaragoza, with all the unblocked cars or if we are traveling with some car we will see that car. In this page we can see the unblocked cars in green and orange. green means the car has more than 65% of battery, orange has less than 65%. If we had a car blocked, we would see it black. The black point is the user position.

![](http://imagizer.imageshack.us/v2/1024x768q90/923/NtODYm.jpg)

In this picture we can see 4 unblocked cars and our position.

In this page we have 3 GET request between the client and the server.

1. http://localhost:8080/renting-services/api/1/vehicles/state/traveling?username=
2. http://localhost:8080/renting-services/api/1/vehicles/state/unblocked
3. http://localhost:8080/renting-services/api/1/vehicles/state/blocked?username=

This request don't need authentication so all user can see the unblocked vehicles.
Here we can see the schema.

![](http://imagizer.imageshack.us/v2/1024x768q90/923/uSL8vy.png)

If we select a car we can see details of it and we can choose if we want to block the car or start traveling with it. Here we can se the picture.

<------------------>

![](http://imagizer.imageshack.us/v2/1024x768q90/924/gppbWH.jpg)

<------------------>

If we touch the information panel this will become larger and show more information. Here we can see the picture.

![](http://imagizer.imageshack.us/v2/1024x768q90/922/2vARId.jpg)

When we rent a car, we only see our rented car in the home page. we can see it in this picture.

![](http://imagizer.imageshack.us/v2/1024x768q90/924/gppbWH.jpg)

In this case the client only do 1 request to the server and with the response we know that we are traveling so we don't need see the other vehicles.

1. http://localhost:8080/renting-services/api/1/vehicles/state/traveling?username=

Here we can see the schema.

![](http://imagizer.imageshack.us/v2/1024x768q90/923/5vrYYA.png)

When we are traveling with one car we can select our car and we can see details from the travel. Here we can see the picture.

![](http://imagizer.imageshack.us/v2/1024x768q90/923/QNdnR8.jpg)

When we touch our traveling car we do another request to the server this time we need authentication so first we obtain the acces token from the keycloak server:

1. http://localhost:9080/auth/realms/knightrider_realm/protocol/openid-connect/token

2. http://localhost:8080/renting-services/api/1/vehicles/state/traveling?username=

Here we can see the schema.

![](http://imagizer.imageshack.us/v2/1024x768q90/923/5vrYYA.png)





