# Bluetooth 4.0 Low Energy Mesh Chat Spec

Using Ed25519 for `signature` and `public_key`. All text is UTF-8.

## Identity
`[[display_name=20][timestamp=8]][signature=64][public_key=32]`

`signature = sign(display_name + timestamp)`

## Public Messages

If message is less than 140 characters, pad with `" "`.

`[[message=140][timestamp=8]][signature=64][public_key=32]`

`signature = sign(display_name + timestamp)`

### Public Replies
`[[message=140][timestamp=8][original_signature=64]][signature=64][public_key=32]`

## Direct Messages

TBD