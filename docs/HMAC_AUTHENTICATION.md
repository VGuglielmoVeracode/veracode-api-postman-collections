# Veracode HMAC-SHA-256 Authentication

## Overview

Veracode REST APIs use **HMAC-SHA-256** authentication. Your API key is never transmitted over the wire -- it is used locally to compute a cryptographic signature that proves you possess the key.

## Authorization Header Format

```
VERACODE-HMAC-SHA-256 id={api_id},ts={timestamp_ms},nonce={hex_nonce},sig={hex_signature}
```

| Field | Description |
|-------|-------------|
| `id` | Your Veracode API ID |
| `ts` | Current Unix timestamp in **milliseconds** |
| `nonce` | 16 random bytes, hex-encoded (32 hex characters) |
| `sig` | Computed HMAC signature, hex-encoded |

## Signing Algorithm

### Step 1: Build the Signing Data String

```
id={api_id}&host={host}&url={url_path}&method={HTTP_METHOD}
```

- `host` is the API hostname (e.g., `api.veracode.com`)
- `url` is the full request path including query string (e.g., `/appsec/v1/applications?page=0&size=50`)
- `method` is the HTTP method in uppercase (e.g., `GET`, `POST`)

### Step 2: Compute the Chained HMAC-SHA-256 Signature

The signature uses a 4-step HMAC chain. Each step uses the output of the previous step as the key for the next:

```
1. hashed_nonce     = HMAC-SHA256(key=api_key_bytes,       data=nonce_bytes)
2. hashed_timestamp = HMAC-SHA256(key=hashed_nonce,         data=timestamp_string)
3. hashed_version   = HMAC-SHA256(key=hashed_timestamp,     data="vcode_request_version_1")
4. signature        = HMAC-SHA256(key=hashed_version,       data=signing_data_string)
```

The final signature is output as a lowercase hex string.

### Important Notes

- The `api_key` is a hex-encoded string that must be decoded to raw bytes before use
- The `nonce` is 16 random bytes, also hex-encoded for the header but used as raw bytes for HMAC
- The version constant `vcode_request_version_1` is a fixed string
- The timestamp is milliseconds since Unix epoch, as a string

## Pre-Request Script (Postman)

Every collection in this repository includes a pre-request script that handles authentication automatically. The script:

1. Reads `api_id` and `api_key` from the Postman environment
2. Parses the request URL to extract hostname and path
3. Generates a random nonce and current timestamp
4. Computes the chained HMAC-SHA-256 signature using Postman's built-in CryptoJS
5. Adds the `Authorization` header to the request

You do not need to manually configure any authentication settings.

## Reference Implementations

| Language | Source |
|----------|--------|
| Multi-language reference | [GitHub Gist (mrpinghe)](https://gist.github.com/mrpinghe/f44479f2270ea36bf3b7cc958cc76cc0) |
| Python (veracode-api-signing) | [PyPI](https://pypi.org/project/veracode-api-signing/) |
| Java | [Maven Central - com.veracode.vosp.api.wrappers](https://central.sonatype.com/artifact/com.veracode.vosp.api.wrappers/vosp-api-wrappers-java) |
| Official Postman scripts | [github.com/veracode/veracode-postman](https://github.com/veracode/veracode-postman) |

## Veracode Documentation

- [Enabling HMAC Authentication](https://docs.veracode.com/r/c_enabling_hmac)
- [Veracode API Credentials](https://docs.veracode.com/r/c_api_credentials3)
- [API Usage Guidelines](https://docs.veracode.com/r/c_API_usage_guidelines)
