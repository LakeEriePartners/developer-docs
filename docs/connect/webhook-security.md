---
title: Webhook Security
sidebar_label: Webhook Security
---

# Webhook Security

## Response codes and retries

For webhook POSTs, TPA Stream listens for the following codes from
your server and reacts accordingly:

| Code | Behavior |
|---|---|
| `200` / `2xx` | TPA Stream marks the POST successful. No retry. |
| `406` (Not Acceptable) | TPA Stream marks the POST consciously rejected. No retry. |
| Any other code | TPA Stream retries with exponential backoff for up to 4 hours. |

The `406` semantics are a TPA Stream convention rather than a strict
reading of RFC 7231. Use it when your endpoint received the post but
deliberately chose to drop it (deduplication, business-rule mismatch,
etc.) and you don't want TPA Stream to keep retrying.

## Webhook signature verification

Every webhook request carries three JWT signatures, in three headers.
Use any one of them to verify the request originated from TPA Stream
and not some other party. You do not need all three.

| Header | Algorithm | Key |
|---|---|---|
| `TPAStream-Signature-RSA4096` (our suggestion) | `RS256` | [Our RSA 4096 SSH key](/public-keys#new-ssh-keys) |
| `TPAStream-Signature-Ed25519` | `EdDSA` (Ed25519) | [Our Ed25519 SSH key](/public-keys#new-ssh-keys) |
| `TPAStream-Signature` (continues to be sent) | `RS256` | [Our RSA SSH key](/public-keys#rsa-keys) |

All three tokens carry the same claims: `iat` (the time we issued the
token) and `exp` (one day after `iat`). The library you choose should
support the algorithm of the header you verify, and should also
support an `exp` check (though you can also do that yourself with a
UTC timestamp).

We **strongly recommend** verifying the signature on every webhook
endpoint you wire up. Decoding examples in most languages live at
[jwt.io](https://jwt.io).

### TPAStream-Signature-RSA4096

This header holds a JWT with the JOSE header
`{"alg": "RS256", "typ": "JWT"}`, signed with our RSA 4096 key. The
public key is `tpastream_sftp_rsa4096.pub`, in OpenSSH format. Download
it from [Our public keys](/public-keys#new-ssh-keys) and compare its
fingerprint, `SHA256:ZbZmvd1bBaIOO3b6+SXSU3cTpTx1ZEheimX1+WCqAks`,
with the value on that page.

This Python example uses [PyJWT](https://pyjwt.readthedocs.io) with the
`cryptography` package (`pip install pyjwt cryptography`):

```python
import jwt
from cryptography.hazmat.primitives.serialization import load_ssh_public_key

with open("tpastream_sftp_rsa4096.pub", "rb") as f:
    public_key = load_ssh_public_key(f.read())


def verify_tpastream_signature(token):
    # Raises jwt.InvalidTokenError if the signature or expiry is not valid.
    return jwt.decode(
        token,
        public_key,
        algorithms=["RS256"],
        options={"require": ["iat", "exp"]},
    )
```

Pass it the value of the `TPAStream-Signature-RSA4096` header.

### TPAStream-Signature-Ed25519

This header holds a JWT with the JOSE header
`{"alg": "EdDSA", "typ": "JWT"}`, signed with our Ed25519 key. The
public key is `tpastream_sftp_ed25519.pub`, in OpenSSH format. Download
it from [Our public keys](/public-keys#new-ssh-keys) and compare its
fingerprint, `SHA256:VTMgza5inttqJPLm3slSxbMpMRQUQEfsi6+Dq5peJbA`,
with the value on that page.

This Python example uses [PyJWT](https://pyjwt.readthedocs.io) with the
`cryptography` package (`pip install pyjwt cryptography`):

```python
import jwt
from cryptography.hazmat.primitives.serialization import load_ssh_public_key

with open("tpastream_sftp_ed25519.pub", "rb") as f:
    public_key = load_ssh_public_key(f.read())


def verify_tpastream_signature(token):
    # Raises jwt.InvalidTokenError if the signature or expiry is not valid.
    return jwt.decode(
        token,
        public_key,
        algorithms=["EdDSA"],
        options={"require": ["iat", "exp"]},
    )
```

Pass it the value of the `TPAStream-Signature-Ed25519` header.

### TPAStream-Signature

This header holds a JWT signed with TPA Stream's SSH RSA key. The JWT
hashing algorithm is `RS256`. This header is unchanged and continues
to be sent on every webhook. If you already verify it, you do not need
to change anything.

The public key is listed under
[RSA keys](/public-keys#rsa-keys) on Our public keys.
