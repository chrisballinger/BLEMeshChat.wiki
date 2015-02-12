## Overview

BLE GATT response packets are limited to 20 bytes in length. This protocol aims to establish a standard for BLE responses exceeding this size. To send larger amounts of data, you must split request over multiple request_ids. 

## Protocol

* `max_packet_size`: 20 bytes
* `header_size`: 3 bytes
* `packet_data_size`: 17 bytes

## Packet Description

* `request_id`: [0] = Request ID (0-255)
* `request_length`: [1] = Length (0-255)
* `packet_number`: [2] = Packet Number (0-255)
* `packet_data`: [3-19] = Data


## Example Request and Response

|            | request_id  | request_length  | packet_number | packet_data    |
|------------|-------------|-----------------|---------------|----------------|
| field size | 1 byte      | 1 byte          | 1 byte        | 17 bytes       |
| byte index | 0           | 1               | 2             | 3-19           |

## Example Response

| packet #   | response_id | response_length | packet_number | packet_data    |
|------------|-------------|-----------------|---------------|----------------|
|      1     | 0x01        | 0x05            | 0x00          | data           |
|      2     | 0x01        | 0x05            | 0x01          | data           |
|      3     | 0x01        | 0x05            | 0x02          | data           |
|      4     | 0x01        | 0x05            | 0x03          | data           |
|      5     | 0x01        | 0x05            | 0x04          | data           | 