## Definitions

* `payload_data` the data to be transferred between peers. Maximum size is `request_data_max_length` == 4080 bytes.


## Protocol

* `max_packet_size`: 20 bytes
* `header_size`: 4 bytes
* `packet_data_size`: 16 bytes
* `request_data_max_length`: 16 * 253 = 4048 bytes (32 bytes reserved for message signature)

## Packet Description

* `request_id`: [0,1] = Request ID (0-65536)
* `length`: [2] = Length (0-255)
* `packet_number`: [3] = Packet Number (0-255)
* `packet_data`: [4-19] = Data

## Header Description

* `length` shall have value equal to the `payload_data` length / `packet_data_size` + 2. 