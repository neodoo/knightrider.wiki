# Introduction

**renting mobile app** contains the mobile application.

The project uses this technologies :
* Apache Cordova.
* Ionic 2.
* Android sdk.

# Instalation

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

If we want to block a car or to start a travel we need authentication, this means that we need to be registered in our system. If we are already registered when blocking a car we will make a request to our keycloak server that will return the access token with which we can make the protected calls. Once we have the token we must include it in all calls that require authentication. Here we can see the schema for block a car.

1. http://localhost:9080/auth/realms/knightrider_realm/protocol/openid-connect/token
2. http://localhost:8080/renting-services/api/1/vehicles/{vehicleId}/block?username=

![](http://imagizer.imageshack.us/v2/1024x768q90/923/o7Dr8Y.png)

And here we can see the schema for rent a car. In these two cases we will have to obtain the token before communicating with our server.

1. http://localhost:9080/auth/realms/knightrider_realm/protocol/openid-connect/token
2. http://localhost:8080/renting-services/api/1/vehicles/{vehicleId}/block?username=
3. http://{vehicleIp}:8080/car-services/api/1/vehicle/{vehicleId}/command/door_unlock

![](http://imagizer.imageshack.us/v2/1024x768q90/924/nIgmPW.png)

Once we are traveling, we only see our rented car in the home page. we can see it in this picture.

![](http://imagizer.imageshack.us/v2/1024x768q90/924/gppbWH.jpg)

In this case the client only do 1 request to the server and with the response we know that we are traveling so we don't need see the other vehicles.

1. http://localhost:8080/renting-services/api/1/vehicles/state/traveling?username=

Here we can see the schema.

![](http://imagizer.imageshack.us/v2/1024x768q90/923/5vrYYA.png)

Now that we are traveling in a car we can select our car and we can see details from the travel. Here we can see the picture.

![](http://imagizer.imageshack.us/v2/1024x768q90/923/QNdnR8.jpg)

When we touch our traveling car we do another request to the server this time we need authentication but we have the token we obtained earlier

1. http://localhost:8080/renting-services/api/1/customer/traveling_details?username=

Here we can see the schema.

![](http://imagizer.imageshack.us/v2/1024x768q90/923/vltfdU.png)

If we finish our travel we have to do 2 request.

1. http://localhost:8080/renting-services/api/1/customer/travel_finish?username=
2. http://{vehicleIp}:8080/car-services/api/1/vehicle/{vehicleId}/command/door_lock

Here we can see the schema.

![](http://imagizer.imageshack.us/v2/1024x768q90/922/25jQKX.png)

if we want to register in the application we have to select to create an account in the menu. We have to complete 4 pages, here we can see the pictures.

![](http://imagizer.imageshack.us/v2/1024x768q90/924/lMNVgb.jpg)

![](http://imagizer.imageshack.us/v2/1024x768q90/922/pI7KKp.jpg)

![](http://imagizer.imageshack.us/v2/1024x768q90/923/wWzLSw.jpg)

![](http://imagizer.imageshack.us/v2/1024x768q90/922/0GlbfJ.jpg)

1. http://drivip.neodoo.es:8080/api/1/customer/register?username=email&password=password&name=name&surname=surname&birthday=birthday&phone=phone&driveNumber=driveNumber&driveDate=driveDate&creditNumber=creditNumber&creditCardName=creditCardName&creditCardCVS=creditCardCVS&creditCardDate=creditCardDate

Here we can see the schema.

![](http://imagizer.imageshack.us/v2/1024x768q90/922/Yj1FQT.png)

If we want to login to our application we have to select Login. Here we can see the picture.

![](http://imagizer.imageshack.us/v2/1024x768q90/923/3dV7Ds.jpg)

When we log in our application we do against the server keyclaok therefore we need to make 1 request to this.

1. http://localhost:9080/auth/realms/knightrider_realm/protocol/openid-connect/token

Here we can see the schema.

![](http://imagizer.imageshack.us/v2/1024x768q90/922/Wf4n5a.png)

Finally in my profile you can see some data about your account and a list of the travels, if you touch one trip you can see more details of it. Here we can see the pictures.

![](http://imagizer.imageshack.us/v2/1024x768q90/924/FfaKOV.jpg)

![](http://imagizer.imageshack.us/v2/1024x768q90/923/Fy53pY.jpg)

In this case we have to obtain the acces token too because we can see our profile without blocking or starting a travel, so we need 3 request.

1. http://localhost:9080/auth/realms/knightrider_realm/protocol/openid-connect/token      
2. http://localhost:8080/renting-services/api/1/customer/profile?username=
3. http://localhost:8080/renting-services/api/1/customer/travels?username=

Here we can see the schema.

![](http://imagizer.imageshack.us/v2/1024x768q90/923/FrGpg0.png)











