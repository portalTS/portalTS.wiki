# Users Module API (Web Service - RESTful)

In this documents the RESTful API exposed by the Users Module are described.

## User Information

This method returns basic informations of the user performing the request.
The basic informations include:
* user id
* username
* the user groups, including the name and the id for each group

Method:
```
GET /users/me
```

Response:
```json
{
    "_id": "56bccdd92b16bb8b7c130724",
    "username": "luca.roverelli@gmail.com",
    "groups": [
        {
            "_id": "560eada849d4c0c90c1ad79d",
            "name": "Registered"
        }
    ]
}
```
