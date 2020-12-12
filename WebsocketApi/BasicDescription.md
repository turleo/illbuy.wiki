# Basic description
of command syntaxis

## content type
All messages between server and client are json 

Example message:
```json
{
    "type": "new",
    "name": "a"
}
```

## type
`type` is a field, that describes message type ([here all types](WebsocketTypes))

## arguments
Another arguments, different for every message type