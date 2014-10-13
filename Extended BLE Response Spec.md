## Overview

BLE GATT response packets are limited to 20 bytes in length. This protocol aims to establish a standard for BLE responses exceeding this size, but not exceeding approximately 4 kB.

## Definitions

* `payload_data` the data to be transferred between peers. Maximum size is `response_data_max_length` == 4080 bytes.


## Protocol

* `max_packet_size`: 20 bytes
* `header_size`: 4 bytes
* `packet_data_size`: 16 bytes
* `response_data_max_length`: 16 * 251 = 4016 bytes (64 bytes reserved for message signature)
* `length` will always include 4 additional packets reserved for the 64-byte Ed25519 message signature at the end of each response.

## Packet Description

* `response_id`: [0,1] = Request ID (0-65536)
* `response_length`: [2] = Length (0-255)
* `packet_number`: [3] = Packet Number (0-255)
* `packet_data`: [4-19] = Data


## Example Request and Response

|            | response_id | response_length | packet_number | packet_data    |
|------------|-------------|-----------------|---------------|----------------|
| field size | 2 bytes     | 1 byte          | 1 byte        | 16 bytes       |
| byte index | 0-1         | 2               | 3             | 4-19           |

## Example Response

Notice how 16 bytes of data is encapsulated in a 100-byte response. This overhead is reduced for larger responses due to the constant 80-bytes of signature.

| packet #   | response_id | response_length | packet_number | packet_data    |
|------------|-------------|-----------------|---------------|----------------|
|      1     | 0x1234      | 0x05            | 0x00          | data           |
|      2     | 0x1234      | 0x05            | 0x01          | data_signature |
|      3     | 0x1234      | 0x05            | 0x02          | data_signature |
|      4     | 0x1234      | 0x05            | 0x03          | data_signature | 
|      5     | 0x1234      | 0x05            | 0x04          | data_signature | 