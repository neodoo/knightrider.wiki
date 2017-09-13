This is a list of REST services used in our mobile application but also an API for external integration.

## Obtener vehículos libres

GET 
http://drivip.neodoo.es:8080/renting/v1/show_free_vehicles

## Ver detalles de un vehículo

GET 
http://drivip.neodoo.es:8080/renting/v1/{vehicleId}/show_details

## Obtener vehículos reservados

GET 
http://drivip.neodoo.es:8080/renting/v1/show_reserved_vehicles
public Response listReservedVehicles(@QueryParam("username")String username) throws Exception {

## Reservar un vehículo

POST
http://drivip.neodoo.es:8080/renting/v1/book
public Response book(@QueryParam("username")String username, @QueryParam("vehicle")int vehicle) throws 

## Puede el usuario reservar

POST
http://drivip.neodoo.es:8080/renting/v1/can_book
public Response canBook(@QueryParam("username")String username) throws Exception {

## Está el vehículo liberado

POST
http://drivip.neodoo.es:8080/renting/v1/liberated
public Response liberated(@QueryParam("username")String username, @QueryParam("vehicle")int vehicle) throws Exception {

## Alquilar un vehículo

POST
http://drivip.neodoo.es:8080/renting/v1/rent
public Response rented(@QueryParam("username")String username, @QueryParam("vehicle")int vehicleId ) throws Exception {

## Registrar en la base de datos

POST
http://drivip.neodoo.es:8080/renting/v1/registerBd
	public Response registerBd(@QueryParam("email") String email, @QueryParam("password") String pass, @QueryParam("name") String name, @QueryParam("surname") String surname, 
			@QueryParam("birthday") String birth, @QueryParam("phone") int phone, @QueryParam("driveNumber") String driveNumber, @QueryParam("driveDate") String driveDate, 
			@QueryParam("creditNumber") String creditCardNumber, @QueryParam("creditCardName") String creditCardName, @QueryParam("creditCardCVS") int creditCardCVS, @QueryParam("creditCardDate") String creditCardDate){

## Comprobar alquiler

GET
http://drivip.neodoo.es:8080/renting/v1/check_rent
public Response checkRented(@QueryParam("username") String username)

## Ver alquiler

GET
http://drivip.neodoo.es:8080/renting/v1/show_rent
public Response showRented(@QueryParam("username") String username) throws Exception {

## Finalizar alquiler del coche

POST
http://drivip.neodoo.es:8080/renting/v1/finish
public Response finish(@QueryParam("username")String username, @QueryParam("vehicle")int vehicle) throws Exception {

## Ver el perfil

GET
http://drivip.neodoo.es:8080/renting/v1/show_my_profile
public Response showMyProfile(@QueryParam("username")String username) throws Exception {

## Listar los viajes del usuario

GET
http://drivip.neodoo.es:8080/renting/v1/list_travels
public Response listTravels(@QueryParam("username")String username) throws Exception {

## Registrar al usuario

POST
http://drivip.neodoo.es:8080/renting/v1/register
public Response register(@QueryParam("username") String username, @QueryParam("password") String pass){
