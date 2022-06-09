When you first run the server, it won't have any user registered, but as a feature the service will allow you to login with any credentials, this will work only if there are no registered users on the server so you must create a new user after accessing the service.

# API Keys

## Get API Keys

HTTP Request

```
GET /apikeys HTTP/2
Host: 127.0.0.1:8080
Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjoiZHVtbXkiLCJ1c2VybmFtZSI6ImR1bW15IiwiZXhwIjoxNjU1MzQyODA3fQ.9q7oybRfwQ0dLkEMy9iiA5zbk-SwNaZCRWwTdr_pvTI
Accept: application/json

```

HTTP Response:
```
[
    {
        "id": "62a12ef2a8bfff4ba6b7fae8e",
        "created_at": "2022-02-09T00:24:38.731Z",
        "updated_at": "2022-02-09T01:14:08.112Z",
        "api_key": "7bf56ff558965e42e8a434e1c7ccb9ba",
        "enabled": true
    }
]
```

## Get API Key

```
GET /apikeys/62a12ef2a8bfff4ba6b7fae8e HTTP/2
Host: 127.0.0.1:8080
Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjoiZHVtbXkiLCJ1c2VybmFtZSI6ImR1bW15IiwiZXhwIjoxNjU1MzQyODA3fQ.9q7oybRfwQ0dLkEMy9iiA5zbk-SwNaZCRWwTdr_pvTI
Accept: application/json

```

HTTP Response:
```
{
        "id": "62a12ef2a8bfff4ba6b7fae8e",
        "created_at": "2022-02-09T00:24:38.731Z",
        "updated_at": "2022-02-09T01:14:08.112Z",
        "api_key": "7bf56ff558965e42e8a434e1c7ccb9ba",
        "enabled": true
}
```

## Update API Key

HTTP Request:
```
POST /apikeys/62a12ef2a8bfff4ba6b7fae8e
Host: 127.0.0.1:8080
Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjoiZHVtbXkiLCJ1c2VybmFtZSI6ImR1bW15IiwiZXhwIjoxNjU1MzQyODA3fQ.9q7oybRfwQ0dLkEMy9iiA5zbk-SwNaZCRWwTdr_pvTI
Accept: application/json
Content-Type: application/json
Content-Length: 145

{
        "api_key": "7bf56ff558965e42e8a434e1c7ccb9bf",
        "enabled": false
}
```

HTTP Response:
```
{
        "id": "62a12ef2a8bfff4ba6b7fae8e",
        "created_at": "2022-02-09T00:24:38.731Z",
        "updated_at": "2022-02-09T01:14:08.112Z",
        "api_key": "7bf56ff558965e42e8a434e1c7ccb9bf",
        "enabled": false
}
```

## Create API Key

HTTP Request:
```
POST /apikeys
Host: 127.0.0.1:8080
Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjoiZHVtbXkiLCJ1c2VybmFtZSI6ImR1bW15IiwiZXhwIjoxNjU1MzQyODA3fQ.9q7oybRfwQ0dLkEMy9iiA5zbk-SwNaZCRWwTdr_pvTI
Accept: application/json
Content-Type: application/json
Content-Length: 145

{
        "api_key": "7bf56ff558965e42e8a434e1c7ccb9bf",
        "enabled": true
}
```

HTTP Response:
```
{
        "id": "62a12ef2a8bfff4ba6b7fae8e",
        "created_at": "2022-02-09T00:24:38.731Z",
        "updated_at": "2022-02-09T01:14:08.112Z",
        "api_key": "7bf56ff558965e42e8a434e1c7ccb9bf",
        "enabled": false
}
```

## Delete API Key

HTTP Request:
```
POST /apikeys/62a12ef2a8bfff4ba6b7fae8e/delete
Host: 127.0.0.1:8080
Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjoiZHVtbXkiLCJ1c2VybmFtZSI6ImR1bW15IiwiZXhwIjoxNjU1MzQyODA3fQ.9q7oybRfwQ0dLkEMy9iiA5zbk-SwNaZCRWwTdr_pvTI
Accept: application/json
Content-Type: application/json
Content-Length: 0

```

# Companies

# Domains

# Subdomains

# Users