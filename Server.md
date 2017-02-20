digiTreck provides several APIs for device management, locating device and tracking their path.

We are created several libraries in almost all popular programming languages to assists with server APIs.

[**PHP**](https://github.com/digitreck/nautilus-php) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[**Python**](https://github.com/digitreck/nautilus-python) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[**Java**](https://github.com/digitreck/nautilus-java) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[**ASP.NET**](https://github.com/digitreck/nautilus-asp) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[**Ruby On Rails**](https://github.com/digitreck/nautilus-ruby) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[**Node.js**](https://github.com/digitreck/nautilus-nodejs) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[**GO**](https://github.com/digitreck/nautilus-go)

<br>
But for coding enthusiasts, we have also provided detailed APIs description. 

##Hash Generation
digiTreck APIs use hashing for data verification. Every API call requires **hash** field, which is SHA-512 hash string of the request data.

**Basic API Request Headers**
```php
Content-Type : application/json
X-ServerKey : htxpdi29xxhgy8xnf05h
```

**Basic API Request Body**
```json
{
  "data": {
    "id": "btxpmi29xyhpy8xnf05h"
  },
  "hash": "string",
  "request": "string",
  "timestamp": 1483535332
}
```

**Generating SHA-512 Hash**
```php
json_string = jsonString(data)
hash_string = sha512(serverKey|timestamp|json_string|privateKey|request_name)
```

##Location Management
This section consists of location management apis like device location, path and fetching nearby devices.

###Device Location

###Nearby Devices
```json
{
  "data": {
      "accessKey": "######################", <!--accesskey for requested device type, 22 characters long-->
      "count": 0, //number for device
      "lat": 0, //latitude
      "lng": 0, //longitude
      "range": 0 //radius of the area to search
  },
  "hash": "string", //request checksum hash
  "request": "nearby_device", //request name
  "timestamp": 1483535332 //timestamp of the request
}
```

##Tracking Management

###Assign Devices

###Release Devices