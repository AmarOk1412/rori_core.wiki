# Querying a name `GET /name/:name`

## Success

If the name is found, a response with status code `200 OK` must be sent to the client with a Content-type field set as `application/json`.

The body is a JSON documents with 4 string attributes: `name` `addr`, `full_devices`, `bridge_devices`. `name` is equal to the one requested and `addr` is an hexadecimal representation of the RingID prefixed with 0x. `full_devices` is devices registered with that user and which are not a bridge else it's in `bridge_devices`. 

Example:
```json
{
    "name":"foobar",
    "addr":"0x29347542eb07159f316577e1ae16243d152f6b7b",
    "full_devices":"0x29347542eb07159f316577e1ae16243d152f6b7b",
    "bridge_devices":""
}
```

## Error

If the name is not found, a response with status code `404` Not Found must be sent to the client with a Content-type field set as `application/json`.

The body is a JSON documents with 1 string attribute: `error`. This attribute is filled with an error message that explains the error (and could be displayed in the client in the future).

Example
```json
{
    "error":"name not registered"
}
```


# Querying an address `GET /addr/:addr`

## Success

If the address is found, a response with status code `200 OK` must be sent to the client with a Content-type field set as `application/json`.

The body is a JSON documents with 2 string attributes and 1 boolean: `name` equals to the one linked to the RingID (`:addr`). `is_bridge` if the device is a bridge, `users_list` users possible on this device.

Example:
```json
{
    "name":"foobar",
    "is_bridge":1,
    "users_list":"foobar;glados"
}
```

## Error

If the name is not found, a response with status code `404` Not Found must be sent to the client with a Content-type field set as `application/json`.

The body is a JSON documents with 1 string attribute: `error`. This attribute is filled with an error message that explains the error (and could be displayed in the client in the future).

Example
```json
{
    "error":"address not registered"
}
```