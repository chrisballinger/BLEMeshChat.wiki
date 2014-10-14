# Bluetooth 4.0 Low Energy Mesh Chat Spec

Message body is UTF-8. All protocol data is always versioned, timestamped and signed in its entirety by your public key. All data after the version byte is compressed with zlib before being sent over the wire.

## Definitions

* `version`: Spec version, 1 byte
* `display_name`: desired nickname, 20 bytes
* `timestamp`: Current 64-bit Unix timestamp, 8 bytes
* `signature`: 512-bit Ed25519 signature, 64 bytes
* `sender_public_key`: 256-bit Ed25519 public key, 32 bytes
* `message`: UTF-8 message body, 140 bytes
* `reply_signature`: `signature` of message you're replying to
* `unused`: currently null bytes for padding

## Identity

Your identity is revealed on the first read to the identity characteristic. Subsequent reads give other people's identities signed by your own.

Your Identity (140-bytes): `[[version=1][display_name=35][timestamp=8][sender_public_key=32]][signature=64]`

Propagated Identities (245-bytes): `[[version=1][others_identity=140][timestamp=8][sender_public_key=32]][signature=64]`


## Public Messages

If message is less than 140 characters, pad with `" "`. Messages without a reply can pad `reply_signature` with null bytes. 

`[[message=140][timestamp=8][reply_signature=64]][signature=64]`

`signature = sign(display_name + timestamp + reply_signature)`

### Public Replies
`[[message=140][timestamp=8][original_signature=64]][signature=64][public_key=32]`

## Direct Messages

TBD