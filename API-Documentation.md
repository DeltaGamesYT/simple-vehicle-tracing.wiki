# API Documentation

To add a new vehicle or client, please use phpMyAdmin or other MySQL clients.
### Updating your Position
#### Request

API URL: `http[s]://<api_url>/update_pos.php`

GET Parameters:

| Parameter | Description | Format | Required | Example |
| --------- | ----------- | ------ | -------- | ------- |
| vehicle_id | Vehicle ID, the same one used in the database | `<vehicle_id>` | Yes | `vehicle_exm1` |
| passkey | Vehicle Passkey, the same one used in the database | `<passkey>` | Yes | `passkey` |
| position | New position, coordinates | `<lat,lng>` | Yes | `-12,-34` |

#### Response
A JSON document, with one of this three options:

Success, no errors:
```json
{
    "status": "success"
}
```

Authentication error:
```json
{
    "error": "Vehicle ID or passkey not authorized",
    "internal_error_code": "4"
}
```

GET parameters missing:
```json
{
    "error": "GET parameters missing.",
    "internal_error_code": "3"
}
```



### Getting the position of a specific vehicle

API URL: `http[s]://<api_url>/get_pos.php`

GET Parameters:

| Parameter | Description | Format | Required | Example |
| --------- | ----------- | ------ | -------- | ------- |
| vehicle | ID of the vehicle whose position you want to obtain | `<vehicle_id>` | Yes | `vehicle_exm1` |
| passkey | Client Passkey, the same one used in the database | `<passkey>` | Yes | `passkey` |

#### Response
A JSON document, with one of this three options:

Success, no errors:
```json
{
    "latitude": "-12",
    "longitude": "-34",
    "last_update": "1736711155"
}
```

Authentication error:
```json
{
    "error": "Client passkey not authorized",
    "internal_error_code": "4"
}
```

GET parameters missing:
```json
{
    "error": "GET parameters missing.",
    "internal_error_code": "3"
}
```

Vehicle not found or repeated:
```json
{
    "error": "Vehicle not found or repeated.",
    "internal_error_code": "2"
}
```


### Getting all vehicle positions
#### Request

API URL: `http[s]://<api_url>/get_all_vehicles.php`

GET parameters:

| Parameter | Description | Format | Required | Example |
| --------- | ----------- | ------ | -------- | ------- |
| passkey | Client Passkey | `<passkey>` | Yes | `passkey` |

#### Response

A JSON document, with one of this three options:

Success, no errors:
```json
[
    {
        "vehicle_id": "vehicle_exm1",
        "latitude": "-12345",
        "longitude": "-12345",
        "last_update": "1736711155"
    },
    {
        "vehicle_id": "vehicle_exm2",
        "longitude": "12345",
        "latitude": "12345",
        "last_update": "1736711155"
    }
]
```

Authentication error:
```json
{
    "error": "Client passkey not authorized",
    "internal_error_code": "4"
}
```

GET parameters missing:
```json
{
    "error": "passkey GET parameter missing.",
    "internal_error_code": "3"
}
```


All timestamps are Unix Timestamps.

> All coordinates or positions shown in this document are for example only and some points don't exists.