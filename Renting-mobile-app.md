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

In the Home page, we can see our city map, in this case zaragoza, with all the unblocked cars or if we are traveling with some car we will see that car. In this page we can see the unblocked cars in green and orange. green means the car has more than 65% of battery, orange has less than 65%. In black we can see our blocked or traveling car. The black point is the user position.

![](http://imagizer.imageshack.us/v2/1024x768q90/923/NtODYm.jpg)
In this picture we can see 4 unblocked cars and our position.

In this page we have 3 GET request between the client and the server.

1. http://localhost:8080/renting-services/api/1/vehicles/state/traveling?username=
2. http://localhost:8080/renting-services/api/1/vehicles/state/unblocked
3. http://localhost:8080/renting-services/api/1/vehicles/state/blocked?username=

This request don't need authentication so all user can see the unblocked vehicles.
Here we can see the schema.

![](http://imagizer.imageshack.us/v2/1024x768q90/923/uSL8vy.png)
