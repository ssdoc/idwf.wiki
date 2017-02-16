# REST API: WORKFLOW

## Overview

[Dokumentasi API](http://docs.tpa.travelio.com)

Sandbox API HIP bisa di akses dengan url  [http://tpa.sandbox.travelio.com](http://tpa.sandbox.travelio.com)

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

Catatan : Jika terjadi `error` dan belum mengetahui permasalahanya bisa mengirimkan email ke `dev@travelio.com` berikut dengan "`errorCode`" dan "`message`". ^^

## Workflows 

- Search property
- Available Room
- Create Booking
- Invoicing

## Search Property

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
