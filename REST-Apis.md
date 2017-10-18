digiTreck provides several REST apis for locating device, managing tracking sessions and places.

## Checksum Generation

digiTreck APIs use hashing for data verification. Every POST api call requires **hash** field, which is SHA-512 hash string of the request data.

**Production Base Url**
```xml
http://api.digitreck.com
```
**Sandbox Base Url**
```xml
http://sandbox-api.digitreck.com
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
  "timestamp": 1483535332
}
```

**Generating SHA-512 Hash**
```php
json_string = jsonString(data)
checksum = sha512(serverKey|timestamp|json_string|privateKey)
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
  "checksum": "1kup2pbevdf84ljap6h4v5csj1hb75h00pmpbc0fre7ee0ch12q6m7eulm0rvvg3aklt7kb70peu7umkge3",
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
  "checksum": "1kup2pbevdf84ljap6h4v5csj1hb75h00pmpbc0fre7ee0ch1ukklm0rvvg3aklt7kb70peu7umkge3",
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
  "checksum": "1kup2pbevdf84ljap6h4v5csj1hb75h00pmpbc0fre7ee0ch12q6m7eu3ukklm0rvvg3aklt7kb70peu7umkge3",
  "timestamp": 1483535332
}
```


## Session Management

This section consists of session management apis like creating new tracking session for location sharing and freeing up the device by releasing the session.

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
  "checksum": "1kup2pbevdf84ljap6h4v5csj1hb75h00pmpbc0fre7eetfbukklm0rvvg3aklt7kb70peu7umkge3",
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
  "checksum": "1kup2pbevdf84ljap6h4v5csj1hb75h00pmpbc0fre7ee0ch12q6m7eu3tjl0r0im0rvvg3aklt7kb70peu7umkge3",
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
  "checksum":"1kup2pbevdf84ljap6h4v5csj1hb75h00pmpbc0fre7ee0ch12q6m7eu3tjl0r0ijpsibgpeu7umkge3",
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
  "checksum": "1kup2pbevdf84ljap6h4v5csj1hb75h00pmpbc0fre7ee0ch12q6m7kklm0rvvg3aklt7kb70peu7umkge3",
  "timestamp": 1483535332
}
```