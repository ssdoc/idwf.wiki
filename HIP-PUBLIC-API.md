# REST API: WORKFLOW

## Overview

[Dokumentasi API](http://docs.tpa.travelio.com)

Sandbox API HIP bisa di akses dengan url  [http://tpa.sandbox.travelio.com/v1/](http://tpa.sandbox.travelio.com/v1/)

Metadata API sebagai berikut : 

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

Catatan : Jika terjadi `error` dan belum mengetahui permasalahanya bisa mengirimkan email ke `dev@travelio.com` dengan informasi "`errorCode`", "`message`" berikut dengan "`data`" yang dikirim ke `API`. ^^

## Workflows 
- [Login](#login)
- [Search property](#search-property)
- [Rooms Available](#rooms-available)
- [Create Booking](#create-booking)
- [Search Booking](#search-booking)

### Login

Login diakses dengan menggunakan `API` `POST` : `/login` atau `http://tpa.sandbox.travelio.com/v1/login`
dengan parameter `email` dan `password`

`Respond` dari `API` berupa `accessToken` 

Untuk mendapatkan client data, termasuk di dalamnya client id dengan `request` ke `API` `GET` : `/apiClients/{id}`  , `{id}` didapat pada saat login

Simpan `respond` dari `API` agar bisa mengakses `API`. Sisipkan beberapa data dibawah ini setiap kali mengakses `API` : 

- `travelioB2B` : travelioB2B
- `travelioAccessToken` : travelioAccessToken
- `travelioClientId` : travelioClientId
- `Content-Type` : 'application/json'

### Search Property

Pencarian dapat dilakukan setelah kita menyediakan informasi data pencarian seperti : 
- `Country`, negara mana yang akan di-cari
- `City`, Kota mana yang akan di-cari
- `Area`, Area mana yang akan di-cari
- `Check-in`, Tanggal awal `booking` untuk property yang akan di-cari
- `Check-out`, Tanggal akhir `booking` untuk property yang akan di-cari

Untuk master data `Country`, `City`, `Area` sudah kita sediakan pada `API` untuk informasi lengkapnya dapat di akses pada [Dokumentasi API](http://docs.tpa.travelio.com) kita.

- [Country](http://docs.tpa.travelio.com/#api-Countries-SearchCountries)
- [City](http://docs.tpa.travelio.com/#api-Cities-SearchCities)
- [Area](http://docs.tpa.travelio.com/#api-Areas-SearchAreas)

Untuk `Search Property` dapat menggunakan `/properties/search` 
Sedangkan untuk mendapatkan harga property bisa menggunakan `/properties/getInventories` [Documentation](http://docs.tpa.travelio.com/#api-Properties-GetInventories)

Dengan hasil sebagai berikut : 
```
{
    "status": "success",
    "data": [
        {
            "_id": "property_id",
            "additionalInfos": [
                {
                  "title": "info_title",
                  "description": "info_description"
                },
                {
                  "title": "info_title",
                  "description": "info_description"
                }
            ],
            "address": "property_address",
            "area": {
                "_id": "area_id",
                "name": "area_name"
            },
            "checkinTime": "14:00",
            "checkoutTime": "12:00",
            "city": {
                "_id": "city_id",
                "name": "city_name"
            },
            "country": {
                "_id": "country_id",
                "name": "country_name",
                "code": "country_code"
            },
            "description_eng": "property_description",
            "facilities": [
                {
                    _id: "facility_id",
                    image: {
                        _id: "image_id",
                        c_oriUrl: "image_url"
                    },
                    name: "facility_name"
                },
                {
                    _id: "facility_id",
                    image: {
                        _id: "image_id",
                        c_oriUrl: "image_url"
                    },
                    name: "facility_name"
                }
            ],
            "genId": "gen_id",
            "images": [
                {
                    _id: "image_id",
                    c_oriUrl: "image_url"
                },
                {
                    _id: "image_id",
                    c_oriUrl: "image_url"
                }
            ],
            "loc": {
                "coordinates": [
                    0,
                    0
                ],
                "type": "Point"
            },
            "name": "property_name",
            "phone1": "phone_1",
            "phone2": "phone_2",
            "postalCode": "postal_code_of_property",
            "propertyType": "property_type",
            "region": {
                "_id": "region_id",
                "name": "region_name"
            },
            "stars": 1,
            "website": "website",
            "deposit": true,
            "depositAmount": 1000000,
            "checkinInstruction": "check_in_instructions",
            "profilePicture": {
                _id: "image_id",
                c_oriUrl: "image_url"
            },
            "depositInfo_eng": "deposit_info"
        },
        {
            "_id": "property_id",
            "additionalInfos": [
                {
                  "title": "info_title",
                  "description": "info_description"
                },
                {
                  "title": "info_title",
                  "description": "info_description"
                }
            ],
            "address": "property_address",
            "area": {
                "_id": "area_id",
                "name": "area_name"
            },
            "checkinTime": "14:00",
            "checkoutTime": "12:00",
            "city": {
                "_id": "city_id",
                "name": "city_name"
            },
            "country": {
                "_id": "country_id",
                "name": "country_name",
                "code": "country_code"
            },
            "description_eng": "property_description",
            "facilities": [
                {
                    _id: "facility_id",
                    image: {
                        _id: "image_id",
                        c_oriUrl: "image_url"
                    },
                    name: "facility_name"
                },
                {
                    _id: "facility_id",
                    image: {
                        _id: "image_id",
                        c_oriUrl: "image_url"
                    },
                    name: "facility_name"
                }
            ],
            "genId": "gen_id",
            "images": [
                {
                    _id: "image_id",
                    c_oriUrl: "image_url"
                },
                {
                    _id: "image_id",
                    c_oriUrl: "image_url"
                }
            ],
            "loc": {
                "coordinates": [
                    0,
                    0
                ],
                "type": "Point"
            },
            "name": "property_name",
            "phone1": "phone_1",
            "phone2": "phone_2",
            "postalCode": "postal_code_of_property",
            "propertyType": "property_type",
            "region": {
                "_id": "region_id",
                "name": "region_name"
            },
            "stars": 1,
            "website": "website",
            "deposit": true,
            "depositAmount": 1000000,
            "checkinInstruction": "check_in_instructions",
            "profilePicture": {
                _id: "image_id",
                c_oriUrl: "image_url"
            },
            "depositInfo_eng": "deposit_info"
        }
    ]
}
```

Get Inventories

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
            "totalFare": 26250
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
            "totalFare": 26250
        },
    ]
}
```

### Rooms Available

- Untuk memastikan `room` yang akan di-cari secara `stock` tersedia, maka kita harus request ke API kembali dengan `getAvailableRooms` atau `/properties/getAvailableRooms`. karena `getInventories` merupakan hasil `catch` data brapa detik terakhir. [Documentation](http://docs.tpa.travelio.com/#api-Properties-GetAvailableRooms)

### Create Booking 

- Untuk membuat booking dengan `API` `/bookings`, lihat [Documentasinya](http://docs.tpa.travelio.com/#api-Bookings-CreateBooking)

### Search Booking

- Untuk mencari data `booking` yang dilakukan berikut dengan statusnya berdasarkan `id` yang kita tentukan dapat melalui `API` `/bookings/search`. [Documentation](http://docs.tpa.travelio.com/#api-Bookings-SearchBookings)


## Contact Us
```
if (error || issue) sendEmail('dev@travelio.com',subject,message);
```