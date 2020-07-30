Our `azure-iot-device` package offers various key-word arguments aka `kwargs` to enable the user pass in options during creations of clients.

# defined kwargs

| kwarg                    | type                                  | meaning                                                                                                                                                                                             | default values |
|--------------------------|---------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|
| product_info             | string                                | arbitary information about the product that will be <br>appended to the user agent used for tracking purposes                                                                                       | empty ("")     |
| websockets               | boolean                               | indicator which shows usage of protocol over websockets, relevant<br>if a firewall blocks port 8883 for MQTT from use.                                                                              | False          |
| cipher                   | string or list of strings             | set of algorithms, more specifically a set of steps <br>for performing any cryptographic function                                                                                                   | empty ("")     |
| server_verification_cert | string (content of pem or der files)  | the trusted certificate chain, necessary when connecting to an endpoint <br>which has a non-standard root of trust, such as a protocol gateway.                                                     | None           |
| proxy_options            | class `azure.iot.device.ProxyOptions` | options for sending traffic through proxy servers                                                                                                                                                   | None           |
| sastoken_ttl             | int (in seconds)                      | the time to live for the created SasToken used for authentication                                                                                                                                   | 3600           |
| keep_alive               | int (in seconds)                      | Maximum period in seconds between communications with the broker.<br>If no other messages are being exchanged, this controls the <br>rate at which the client will send ping messages to the broker | 60             |
|                          |                                       |                                                                                                                                                                                                     |                |

# kwargs usage for Device/Module client creation APIs 

| kwarg                    | create_from_connection_string | create_from_x509_certificate | create_from_symmetric_key | create_from_edge_environment |
|--------------------------|-------------------------------|------------------------------|---------------------------|------------------------------|
| product_info             | :heavy_check_mark:            | :heavy_check_mark:           | :heavy_check_mark:        | :heavy_check_mark:           |
| websockets               | :heavy_check_mark:            | :heavy_check_mark:           | :heavy_check_mark:        | :heavy_check_mark:           |
| cipher                   | :heavy_check_mark:            | :heavy_check_mark:           | :heavy_check_mark:        | :heavy_check_mark:           |
| server_verification_cert | :heavy_check_mark:            | :heavy_check_mark:           | :heavy_check_mark:        | :x:                          |
| proxy_options            | :heavy_check_mark:            | :heavy_check_mark:           | :heavy_check_mark:        | :heavy_check_mark:           |
| sastoken_ttl             | :heavy_check_mark:            | :x:                          | :heavy_check_mark:        | :heavy_check_mark:           |
| keep_alive               | :heavy_check_mark:            | :heavy_check_mark:           | :heavy_check_mark:        | :heavy_check_mark:           |

## example
```python
device_client = IoTHubDeviceClient.create_from_connection_string(conn_str, websockets=True)
```

# kwargs usage for provisioning client creation APIs 

| kwarg                    | create_from_x509_certificate | create_from_symmetric_key |
|--------------------------|------------------------------|---------------------------|
| product_info             | :heavy_check_mark:           | :heavy_check_mark:        |
| websockets               | :heavy_check_mark:           | :heavy_check_mark:        |
| cipher                   | :heavy_check_mark:           | :heavy_check_mark:        |
| server_verification_cert | :heavy_check_mark:           | :heavy_check_mark:        |
| proxy_options            | :heavy_check_mark:           | :heavy_check_mark:        |
| sastoken_ttl             | :x:                          | :heavy_check_mark:        |
| keep_alive               | :heavy_check_mark:           | :heavy_check_mark:        |


## example
```python
provisioning_device_client = ProvisioningDeviceClient.create_from_symmetric_key(
        provisioning_host=provisioning_host,
        registration_id=registration_id,
        id_scope=id_scope,
        symmetric_key=symmetric_key,
        keep_alive=65
)
```