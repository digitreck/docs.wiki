digiTreck provides several APIs for device management, locating device and tracking their path.

We are created several libraries in almost all popular programming languages to assists with server APIs.

[**PHP**](https://github.com/digitreck/nautilus-php) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[**Python**](https://github.com/digitreck/nautilus-py) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[**Java**](https://github.com/digitreck/digitreck-java) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[**ASP.NET**](https://github.com/digitreck/nautilus-asp) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[**Ruby On Rails**](https://github.com/digitreck/nautilus-ruby) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[**Node.js**](https://github.com/digitreck/nautilus-NodeJs/tree/master/Nautilus) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[**GO**](https://github.com/digitreck/nautilus-go)

<br>
But for coding enthusiasts, we have also provided detailed APIs description. 

##Hash Generation
digiTreck APIs use hashing for data verification. Every API call requires **hash** field, which is SHA-512 hash string of the request data.

**Base Url**
```xml
http://api.digitreck.com
```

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
  "checksum": "checksum_for_request_validation",
  "request": "request_name",
  "timestamp": 1483535332
}
```

**Generating SHA-512 Hash**
```php
json_string = jsonString(data)
checksum = sha512(serverKey|timestamp|json_string|privateKey|request_name)
```

## Location Management

This section consists of location management apis like device location, path and fetching nearby devices.

### Device Location
```http
POST /v1/device/location HTTP/1.1
Host: api.digitreck.com
Content-Type: application/json
X-ServerKey: htxpdi29xxhgy8xnf05h

{
  "data": {
      "id": "btxpmi29xyhpy8xnf05h"
  },
  "checksum": "1kup2pbevdf84ljap6h4v5csj1hb75h00pmpbc0fre7ee0ch12q6m7eu3tjl0r0ijpsibgdtfbukklm0rvvg3aklt7kb70peu7umkge3",
  "request": "device_location",
  "timestamp": 1483535332
}
```

### Device Path
```http
POST /v1/device/path HTTP/1.1
Host: api.digitreck.com
Content-Type: application/json
X-ServerKey: htxpdi29xxhgy8xnf05h

{
  "data": {
      "id": "btxpmi29xyhpy8xnf05h",
      "endDate": 1483535332000,
      "startDate": 1483535352000
  },
  "checksum": "1kup2pbevdf84ljap6h4v5csj1hb75h00pmpbc0fre7ee0ch12q6m7eu3tjl0r0ijpsibgdtfbukklm0rvvg3aklt7kb70peu7umkge3",
  "request": "device_path",
  "timestamp": 1483535332
}
```


### Nearby Devices
```http
POST /v1/device/nearby HTTP/1.1
Host: api.digitreck.com
Content-Type: application/json
X-ServerKey: htxpdi29xxhgy8xnf05h

{
  "data": {
      "accessKey": "U8xpdi29xxhgy8xnf05h",
      "count": 10,
      "lat": 12.42523,
      "lng": 77.34221,
      "range": 100
  },
  "checksum": "1kup2pbevdf84ljap6h4v5csj1hb75h00pmpbc0fre7ee0ch12q6m7eu3tjl0r0ijpsibgdtfbukklm0rvvg3aklt7kb70peu7umkge3",
  "request": "device_path",
  "timestamp": 1483535332
}
```


## Session Management

This section consists of session management apis like creating new session for location sharing and freeing up the device by releasing the session.

### Session Create
```http
POST /v1/session/create HTTP/1.1
Host: api.digitreck.com
Content-Type: application/json
X-ServerKey: htxpdi29xxhgy8xnf05h

{
  "data": {
      "deviceIds": [
          "U8xpdi29xxhgy8xnf05h",
          "btxpmi29xyhpy8xnf05h"
      ]
  },
  "checksum": "1kup2pbevdf84ljap6h4v5csj1hb75h00pmpbc0fre7ee0ch12q6m7eu3tjl0r0ijpsibgdtfbukklm0rvvg3aklt7kb70peu7umkge3",
  "request": "session_create",
  "timestamp": 1483535332
}
```

### Session Release
```http
POST /v1/session/release HTTP/1.1
Host: api.digitreck.com
Content-Type: application/json
X-ServerKey: htxpdi29xxhgy8xnf05h

{
  "data": {
      "id": "U8xpdi29xxhgy8xnf05h"
  },
  "checksum": "1kup2pbevdf84ljap6h4v5csj1hb75h00pmpbc0fre7ee0ch12q6m7eu3tjl0r0ijpsibgdtfbukklm0rvvg3aklt7kb70peu7umkge3",
  "request": "session_release",
  "timestamp": 1483535332
}
```

## Places Management

This section consists of places management apis like adding and deactivating places.


### Adding a Place
```http
POST /v1/place/add HTTP/1.1
Host: api.digitreck.com
Content-Type: application/json
X-ServerKey: htxpdi29xxhgy8xnf05h

{
  "data":{
      "accessKey":"U8xpdi29xxhgy8xnf05h",
      "label":"unique_place_label",
      "lat":12.9145009,
      "lng":77.50123009,
      "range":100
  },
  "checksum":"1kup2pbevdf84ljap6h4v5csj1hb75h00pmpbc0fre7ee0ch12q6m7eu3tjl0r0ijpsibgdtfbukklm0rvvg3aklt7kb70peu7umkge3",
  "request":"place_add",
  "timestamp":1483535332
}
```

### Deactivating Place
```http
POST /v1/place/deactivate HTTP/1.1
Host: api.digitreck.com
Content-Type: application/json
X-ServerKey: htxpdi29xxhgy8xnf05h

{
  "data": {
      "id": "U8xpdi29xxhgy8xnf05h"
  },
  "checksum": "1kup2pbevdf84ljap6h4v5csj1hb75h00pmpbc0fre7ee0ch12q6m7eu3tjl0r0ijpsibgdtfbukklm0rvvg3aklt7kb70peu7umkge3",
  "request": "place_deactivate",
  "timestamp": 1483535332
}
```