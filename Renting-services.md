This is a list of REST services used in our mobile application but also an API for external integration.

# Renting services 

TODO

### @Path("/show_free_vehicles")  
@GET  
@Produces(MediaType.APPLICATION_JSON)  

returns a list of free vehicles in the database and the count of free vehicles.

{"response":
[{"id_vehicle":1,"state":"online","rent_state":"free","color":"rojo","vin":"1010DKR","battery_level":40,"battery_range":99.0,"latitude":41.6563497,"longitude":-0.876566,"inside_temp":0.0,"outside_temp":0.0,"sun_roof":true},{"id_vehicle":3,"state":"online","rent_state":"free","color":"azul","vin":"1818GGJ","battery_level":90,"battery_range":454.0,"latitude":41.65021,"longitude":-0.8799,"inside_temp":0.0,"outside_temp":0.0,"sun_roof":true}],"count":2}
   
   
### @Path("/show_reserved_vehicles")  
@GET   
@Produces(MediaType.APPLICATION_JSON)    
@QueryParam("username")String username   
    
returns a list of vehicles reserved by the user "username". The list can be null (the user hasn't any vehicles reserved) or 1 (the user has 1 vehicle reserved).   
    
{"response":[{"id_vehicle":2,"state":"online","rent_state":"reserved","color":"amarillo","vin":"2020RRS","battery_level":75,"battery_range":310.0,"latitude":41.662,"longitude":-0.8713,"inside_temp":0.0,"outside_temp":0.0,"sun_roof":false}],"count":1}
    
{"response":[null],"count":0}   
   
  
### @Path("/canBook")  
@POST  
@Produces(MediaType.APPLICATION_JSON)  
@QueryParam("username")String username, @QueryParam("vehicle")int vehicle   
  
returns true if the user "username" was able to reserver the vehicle "vehicle".  
   
{"response":{"result":true,"reason":""}}   
   
returns false and the reason if the user wasn't able to reserve the vehicle "vehicle".  
   
{"response":{"result":false,"reason":"You have another vehicle reserved"}}
   
    
### @Path("/can_liberated")    
@POST   
@Produces(MediaType.APPLICATION_JSON)     
@QueryParam("username")String username, @QueryParam("vehicle")int vehicle    
    
returns true if the user "username" was able to release the reserved vehicle "vehicle".    

{"response":{"result":true,"reason":""}}    
     
returns false and the reason if the user "username" wasn't able to release the reserved vehicle "vehicle".   
    
{"response":{"result":false,"reason":"An error has occurred"}}    
    
     
### @Path("/rent")   
@POST   
@Produces(MediaType.APPLICATION_JSON)   
@QueryParam("username")String username, @QueryParam("vehicle")int vehicleId   
   
returns true if the user "username" was able to rent the vehicle "vehicle"  

{"response":{"result":true,"reason":""}}   
  
returns false and the reason if the user "username" wasn't able to rent the vehicle "vehicle".    
    
{"response":{"result":false,"reason":"You have another reserved vehicle"}}    
    
    
### @Path("/registerBd")   
@POST   
@Produces(MediaType.APPLICATION_JSON)   
@QueryParam("email") String email, @QueryParam("password") String pass, @QueryParam("name") String name,  
@QueryParam("surname") String surname, @QueryParam("birthday") String birth, @QueryParam("phone") int phone, @QueryParam("driveNumber") String driveNumber, @QueryParam("driveDate") String driveDate, 
@QueryParam("creditNumber") String creditCardNumber, @QueryParam("creditCardName") String creditCardName, @QueryParam("creditCardCVS") int creditCardCVS, @QueryParam("creditCardDate") String creditCardDate
    
returns true if the user registration with all parameters is correct    
    
{"response":{"result":true,"reason":""}}   
   
returns false an the reason if the user registration fails   
     
{"response":{"result":false,"reason":"Failed to register user"}}    
   
  
### @Path("/check_rent")   
@GET   
@Produces(MediaType.APPLICATION_JSON)   
@QueryParam("username") String username   
   
returns a list of vehicles rented by the user username . The list can be null (the user hasn't any vehicles rented) or 1 (the user has 1 vehicle rented).   
    
{"response":[{"id_vehicle":3,"state":"online","rent_state":"rented","color":"azul","vin":"1818GGJ","battery_level":90,"battery_range":454.0,"latitude":41.65021,"longitude":-0.8799,"inside_temp":0.0,"outside_temp":0.0,"sun_roof":true}],"count":1}
     
{"response":[null],"count":0}    
    
     
### @Path("/show_rent")   
@GET     
@Produces(MediaType.APPLICATION_JSON)    
@QueryParam("username") String username    
    
returns start date and initial battery of the rented vehicle by the user "username"    
	     	
{"response":{"battery_start":90,"date_start":1504615765000}}
     
    
### @Path("/finish")     
@POST    
@Produces(MediaType.APPLICATION_JSON)    
@QueryParam("username")String username, @QueryParam("vehicle")int vehicle     
    		
return true and the price if successful      
    
{"response":{"result":true,"reason":"2.14"}}     
    
return false and the reason if not successful   
   
{"response":{"result":true,"reason":"error finishing rent"}}    
   
   
### @Path("/show_my_profile")   
@GET   
@Produces(MediaType.APPLICATION_JSON)      
@QueryParam("username")String username   
   
return the number of travels, the total cost , the total time in ms and the average cost of all user "username" travels   
  
{"response":{"num_travels":3,"cost":227.61,"time":6.5031123E7,"average":75.87}}     
  
return null if there are not travels or if not succesful  
    
{"response":null}  

### @Path("/list_travels")     
@GET     
@Produces(MediaType.APPLICATION_JSON)       
@QueryParam("username")String username      
           
returns the user's "username" travel list with full details and the count.
    		
{"response":[{"vin":"2020RRS","model":"S","date_start":1504681998000,"latitude_start":41.662,"longitude_start":-0.8713,"date_end":1504682017000,"latitude_end":41.662,"longitude_end":-0.8713,"cost":0.07,"time":18893.0},{"vin":"1818GGJ","model":"X","date_start":1504682025000,"latitude_start":41.65021,"longitude_start":-0.8799,"date_end":1504682029000,"latitude_end":41.65021,"longitude_end":-0.8799,"cost":0.02,"time":4294.0}],"count":2}

returns empty list if there are not travels or if not succesful.

{"response":[],"count":0}	
 

### @Path("/register")  
@POST   
@Produces(MediaType.APPLICATION_JSON)    
@QueryParam("username") String username, @QueryParam("password") String pass   
     
return true if succesfull.

{"response":{"result":true,"reason":""}}    

return false and the reason if not succesful.

{"response":{"result":false,"reason":"imposible to register"}}     
 



   	  
