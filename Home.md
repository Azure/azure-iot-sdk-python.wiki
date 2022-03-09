# Welcome to the Azure IoT for Python wiki!

This wiki will contain long-form documents related to implementation, design, and motivation surrounding the Azure IoT Python codebase written by the maintainers.

## Notes for users of the library
- [Correct use of X-509](./X509_Chain)
- [Common pitfalls and known issues](./pitfalls)

## Convention Notes
- [Use of callbacks](./callbacks)
- [Logging levels](./Guidelines-for-choosing-logging-levels)
- [URL Encoding/Decoding Policy](./URL-Encoding-(MQTT))

## Implementation Notes
- [Asynchronous APIs Leveraging Synchronous Code](./Async)
- [Various kwargs for client creation methods](./key-word-arguments-during-client-creations)

## Testing Notes
- [Basics of unit-testing](./unittesting_basics)
- [Examples of different test units](./unittesting_unit_examples)
- [Unit-testing with asynchronous code](./unittesting_async)
- [Unit-testing with AbstractBaseClasses](./unittesting_abc)
- [Advanced pattern: Shared tests via inheritance](./unittesting_inheritance)
- [Advanced pattern: Mocking APIs that accept callbacks](./unittesting_callback_mock)
    * Coming soon
- [Manual Testing of Proxies](./Manual-Testing-of-Proxies)

## Maintenance Notes
- [The Azure IoT Namespace Package (azure-iot-nspkg)](./nspkg)
- [Releasing packages on PyPi](./release)