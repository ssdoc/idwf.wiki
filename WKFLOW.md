# REST API: WORKFLOW (EN)

## Overview

All API calls begin with the base: `http://tpa.sandbox.travelio.com/v1/login`

API Online Documentation : [Dokumentation](http://docs.tpa.travelio.com)

The current version of HIP API is **v1**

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

## Workflows 
- [Login](#login)
- [Get Token](#get-token)
- [Search property](#search-property)
- [Rooms Available](#rooms-available)
- [Create Booking](#create-booking)
- [Search Booking](#search-booking)

### Login

All API requests require you to have `authentication` to the account you’re trying to access. 

Request
```
type : post
Path: /login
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

To make an authenticated call to HIP API required `headers`

```
{
  hipAccessToken: accessToken,
  hipClientId: _id,
  Content-Type: 'application/json'
}
```

### Search Property

Before searching our properties, you must provide some information, such as below : 

- `Countries`, country destination
- `Cities`, city destination
- `Areas`, listing areas at the city
- `Check-in`, Arrival date
- `Check-out`, Departure date

We are provide master data of `Countries`, `Cities`, `Areas`. You can look our documentation [here](http://docs.tpa.travelio.com)

- [Countries](http://docs.tpa.travelio.com/#api-Countries-SearchCountries)
- [Cities](http://docs.tpa.travelio.com/#api-Cities-SearchCities)
- [Areas](http://docs.tpa.travelio.com/#api-Areas-SearchAreas)

Request #1 : /properties/search [Documentation](http://docs.tpa.travelio.com/#api-Properties-SearchProperties)
```
type : get
Path: /properties/search
query string: {
  countryId: countries._id,
  cityId: cities._id,
  numberOfGuests: form. numberOfGuests
}
```

Request #2 : /properties/getInventories [Documentation](http://docs.tpa.travelio.com/#api-Properties-GetInventories)

Get inventory and fare. fare in `IDR`
```
type : get
Path: /properties/getInventories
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

### Rooms Available

Make sure the `room` is available before create booking.
response from getInventories is `cache` data for few second ago.

Request [Documentation](http://docs.tpa.travelio.com/#api-Properties-GetAvailableRooms)
```
type : post
Path: /properties/getAvailableRooms
query string: {
  "checkinDate":"20180309",
  "numberOfRooms":"1",
  "numberOfGuests":"2",
  "numberOfNights":"1",
  "propertyIds":[properties[0]._id,properties[1]._id, ... ]
}
```

### Create Booking 

Request [Documentation](http://docs.tpa.travelio.com/#api-Bookings-CreateBooking)
```
type : post
Path: /bookings
query string: {
  "roomId":"xxx",
  "checkinDate":"1",
  "numberOfNights":"2",
  "numberOfGuests":"1",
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

### Search Booking

Request [Documentation](http://docs.tpa.travelio.com/#api-Bookings-SearchBookings)
```
type : get
Path: /bookings/search
query string: {
  "status":"pending,needConf,needPayment,approved,rejected"
}
```

## Contact Us
```
if (error || issue) sendEmail('dev@travelio.com',subject,message);
```