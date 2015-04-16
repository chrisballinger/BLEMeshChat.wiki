# Identity Message (type 0x00)

| # bytes    | desc                |
|------------|---------------------|
|      1     | version             |
|      1     | type                |
|      32    | public key          |
|      32    | signing public key  |

# Authenticated Message (type 0x01)

| byte #     | desc                |
|------------|---------------------|
|      1     | version             |
|      1     | type                |
|      4     | length              |
|      X     | blob                |
|      64    | signature           |
|      32    | signing public key  |

# Encrypted Message (type 0x02)

| byte #     | desc        |
|------------|-------------|
|      1     | version     |
|      1     | type        |
|      4     | length      |
|      X     | E(blob)     |
|      32    | public key  |
|      24    | nonce       |