# WORKFLOW

`Login` --> `Search Properties` --> `Room Availables` --> `Payment` --> `Booking` --> `Confirmation` --> `Finish`

# Environments

- Staging : Test environment digunakan untuk testing 
- Production : Live environment setelah proses development selesai.

## API Base Url

Staging : `http://tpa.sandbox.travelio.com/v1/`

## Master Data

- Countries : [Documentation](http://docs.tpa.travelio.com/#api-Countries-SearchCountries) `/countries/search`
- Cities : [Documentation](http://docs.tpa.travelio.com/#api-Cities-SearchCities) `/cities/search`
- Areas : [Documentation](http://docs.tpa.travelio.com/#api-Areas-SearchAreas) `/areas/search`

## Login 

- Request : `/login` `POST` Params : [`email`,`password`]
- Respond : {`_id`,`accessToken`,`expiryTime`,`status`]

## Search Properties

- Request : [Documentation](http://docs.tpa.travelio.com/#api-Properties-SearchProperties) `/properties/search` `GET` 

	## Get Inventories

	- Request : [Documentation](http://docs.tpa.travelio.com/#api-Properties-GetInventories) `/properties/getInventories` `POST`

	## Get Room Availables

	- Request : [Documentation](http://docs.tpa.travelio.com/#api-Properties-GetAvailableRooms) `/properties/getAvailableRooms` `POST` 
	## Get Property

	- Request [Documentation](http://docs.tpa.travelio.com/#api-Properties-GetProperty) `/properties/:id` `GET`

## Payment

- `N/A`

## Booking

- Create Booking, Search Booking, Get Booking, Get Inventories, Get Voucher

	### Create Booking

	* Request : [Documentation](http://docs.tpa.travelio.com/#api-Bookings-CreateBooking) `/bookings` `POST`

	### Search Booking

	* Request : [Documentation](http://docs.tpa.travelio.com/#api-Bookings-SearchBookings) `/bookings/search` `GET`

	### Get Booking

	* Request : [Documentation](http://docs.tpa.travelio.com/#api-Bookings-GetBooking) `/bookings/:id` `GET`

	### Get Invoice

	* Request : [Documentation](http://docs.tpa.travelio.com/#api-Bookings-GetInvoice) `/bookings/getInvoice/:id` `GET`

	### Get Voucher

	* Request : [Documentation](http://docs.tpa.travelio.com/#api-Bookings-GetVoucher) `/bookings/getVoucher/:id` `GET`

