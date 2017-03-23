# REST API: WORKFLOW (EN)

Documentation: `HIP API` | Docs version: `1.0.0` | Last updated : `2017/03/08`
```
- 2017/03/23 # login url : http://tpa.sandbox.travelio.com/login
```
## Overview

  - Environments

    - Staging : Use the staging environment to perform a test deployment and to perform final testing
    - Production : Live environment for production.

  - API Calls

    All API calls begin with the base: `http://tpa.sandbox.travelio.com/v1`

  - Documentation

    API Online Documentation : [Documentation](http://docs.tpa.travelio.com)

  - Versioning

    The current version of HIP API is **v1**

  - Metdata API

    Understanding metadata API : 

  #### HTTP/1.1 200 OK
  ```
  {
      "status": "success",
      "data": [object array]
  }
  ```

  #### HTTP/1.1 400 Bad Request
  ```
  {
      status: "failed",
      errorCode: "error_code",
      message: "Parameter validation failed.",
      invalidData: [ ],
      insufficientData: [ ]
  }
  ```

  #### HTTP/1.1 500 Internal Server Error
  ```
  {
      status: "failed",
      errorCode: "error_code",
      message: "Internal server error."
  }
  ```

  Note : 
  ```
  when you get an error, and need assistance. 
  send an email to 'dev@travelio.com' with "errorCode", "message" and the "data"
  ```

## Booking Flow

`Get Token` --> `Search Properties` --> `Room Availables` --> [`Payment`] --> `Booking` --> `Confirmation` --> `Finish`

- [Get Token](#get-token)
- [Search Properties](#search-properties)
- [Rooms Availables](#rooms-availables)
- [Create Booking](#create-booking)
- [Search Booking](#search-booking)
- [Get Booking, Voucher & Invoice](#get-booking-voucher--invoice)

  ### Get Token

  All API requests require you to have `authentication` to the account you’re trying to access. 

  Request
  ```
  type : post
  url: http://tpa.sandbox.travelio.com/login
  data : {
     email: xxx,
     password: xxx
  }
  ```

  Response
  ```
  {
     "status":"success",
     "accessToken":"xxxx",
     "expiryTime":xxxx,
     "_id":"xxxx"}
  ```

  **Required headers**

  To make an authenticated call to HIP API `required headers`

  ```
  {
    hipAccessToken: accessToken,
    hipClientId: _id,
    Content-Type: 'application/json'
  }
  ```

  ### Search Properties

  Before searching our properties, you must provide some information, such as below : 

  - `Countries`, country destination
  - `Cities`, city destination
  - `Areas`, listing areas on the city
  - `Check-in`, Arrival date
  - `Check-out`, Departure date

  We are provide master data of `Countries`, `Cities`, `Areas`. check it [here](http://docs.tpa.travelio.com)

  - [Countries](http://docs.tpa.travelio.com/#api-Countries-SearchCountries)
  - [Cities](http://docs.tpa.travelio.com/#api-Cities-SearchCities)
  - [Areas](http://docs.tpa.travelio.com/#api-Areas-SearchAreas)

  Request #1 : /properties/search [Documentation](http://docs.tpa.travelio.com/#api-Properties-SearchProperties)
  ```
  type : get
  endpoint: /properties/search
  query string: {
    countryId: countries._id,
    cityId: cities._id
  }
  ```

  Request #2 : /properties/getInventories [Documentation](http://docs.tpa.travelio.com/#api-Properties-GetInventories)

  Get inventories and fare. fare in `IDR` currency
  ```
  type : get
  endpoint: /properties/getInventories
  query string: {
    "checkinDate":"20180309",
    "numberOfRooms":"1",
    "numberOfGuests":"2",
    "numberOfNights":"1",
    "propertyIds":[properties[0]._id,properties[1]._id, ... ]
  }
  ```

  Response
  ```
  {
      "status": "success",
      "data": [
          {
              "propertyId": "property_id",
              "roomId": "room_id",
              "roomName": "room_name",
              "capacity": 2,
              "images": [
                  {
                      "_id": "image_id",
                      "c_oriUrl": "image_url"
                  },
                  {
                      "_id": "image_id",
                      "c_oriUrl": "image_url"
                  }
              ],
              "roomFacilities": [
                  {
                      "_id": "room_facility_id",
                      "name": "room_facility_name"
                  },
                  {
                      "_id": "room_facility_id",
                      "name": "room_facility_name"
                  }
              ],
              "roomType": "room_type",
              "size": "room_size",
              "numberOfBathrooms": 0,
              "bedConfigurations": [
                  {
                      "type": "bed_configuration_type",
                      "qty": 1
                  },
                  {
                      "type": "bed_configuration_type",
                      "qty": 1
                  }
              ],
              "instantConfirmation": true,
              "breakfastIncluded": false,
              "roomsAvailable": 5,
              "minimumStay": 1,
              "totalFare": xxxx
          },
          {
              "propertyId": "property_id",
              "roomId": "room_id",
              "roomName": "room_name",
              "capacity": 2,
              "images": [
                  {
                      "_id": "image_id",
                      "c_oriUrl": "image_url"
                  },
                  {
                      "_id": "image_id",
                      "c_oriUrl": "image_url"
                  }
              ],
              "roomFacilities": [
                  {
                      "_id": "room_facility_id",
                      "name": "room_facility_name"
                  },
                  {
                      "_id": "room_facility_id",
                      "name": "room_facility_name"
                  }
              ],
              "roomType": "room_type",
              "size": "room_size",
              "numberOfBathrooms": 0,
              "bedConfigurations": [
                  {
                      "type": "bed_configuration_type",
                      "qty": 1
                  },
                  {
                      "type": "bed_configuration_type",
                      "qty": 1
                  }
              ],
              "instantConfirmation": true,
              "breakfastIncluded": false,
              "roomsAvailable": 5,
              "minimumStay": 1,
              "totalFare": xxxxx
          },
      ]
  }
  ```

  ### Rooms Availables

  Make sure the `room` is available before create booking.
  response from getInventories is `cached` for 24 hours and will be updated when you request `getAvailableRooms`.

  Request [Documentation](http://docs.tpa.travelio.com/#api-Properties-GetAvailableRooms)
  ```
  type : post
  endpoint: /properties/getAvailableRooms
  data: {
    "checkinDate":"20180309",
    "numberOfRooms":"1",
    "numberOfGuests":"2",
    "numberOfNights":"1",
    "propertyId":[properties[0]._id,properties[1]._id, ... ]
  }
  ```

  ### Create Booking 

  Request [Documentation](http://docs.tpa.travelio.com/#api-Bookings-CreateBooking)
  ```
  type : post
  endpoint: /bookings
  data: {
    "roomId":"xxxx",
    "checkinDate":"xxxx",
    "numberOfNights":"xxxx",
    "numberOfGuests":"xxxx",
    "contactEmail":"xxxx",
    "contactName":"xxxx",
    "contactPhone":"xxxx",
    "contactCountryId":"xxxx",
    "guestName":"xxxx",
    "guestCountryId":"xxxx",
    "withBreakfast":"xxxx",
    "specialRequests":"xxxx"
  }
  ```

  Note : 
  ```
  For manual payments api will redirect user to "booking notification url" 
  ```

  ### Search Booking

  Request [Documentation](http://docs.tpa.travelio.com/#api-Bookings-SearchBookings)
  ```
  type : get
  endpoint: /bookings/search
  query string: {
    "status":"pending,approved,rejected"
  }
  ```

  ### Get Booking, Voucher & Invoice

  - Get Booking 

    Request [Documentation](http://docs.tpa.travelio.com/#api-Bookings-GetBooking)
      ```
        type : get
        endpoint: /bookings/:id
      ```

  - Get Invoice

    Request [Documentation](http://docs.tpa.travelio.com/#api-Bookings-GetInvoice)
      ```
        type : get
        endpoint: /bookings/getInvoice/:id
      ```

  - Get Voucher

    Request [Documentation](http://docs.tpa.travelio.com/#api-Bookings-GetVoucher)
      ```
        type : get
        endpoint: /bookings/getVoucher/:id
      ```

## Contact Us
```
if (error || issue) sendEmail('dev@travelio.com',subject,message);
```