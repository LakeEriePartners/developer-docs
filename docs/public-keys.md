---
title: Our public keys
sidebar_label: Our public keys
---

# Our public keys

TPA Stream publishes SSH keys and PGP keys for file exchange. This page
says what each key is for, where to download it, and how to check that
you have the right file.

We recommend the elliptic-curve keys for new connections. Our RSA keys
remain valid, and existing connections keep working. To move a
connection from an RSA key to an elliptic-curve key, see
[Using elliptic-curve keys](/elliptic-curve-keys).

These are **our** keys. To create a key for your own API access, see
[Generating an SSH Key](/api/ssh-keys).

## What the keys are for

**SSH keys.** When TPA Stream logs in to your SFTP server to deliver or
collect files, it uses one of these keys. You install the public key
for the login that we use on your server.

**PGP keys.** You encrypt the files you send us with one of these
keys. You can also use them to verify the signature on files we send
you.

## New SSH keys {#new-ssh-keys}

Use the Ed25519 key unless your SFTP server cannot accept Ed25519. In
that case, use the ECDSA key.

| File | What it is |
|---|---|
| [`tpastream_sftp_ed25519.pub`](pathname:///keys/tpastream_sftp_ed25519.pub) | Ed25519 key, OpenSSH format. **Recommended.** |
| [`tpastream_sftp_ed25519.ssh2`](pathname:///keys/tpastream_sftp_ed25519.ssh2) | The same Ed25519 key, SSH2 (RFC 4716) format |
| [`tpastream_sftp_ecdsa.pub`](pathname:///keys/tpastream_sftp_ecdsa.pub) | ECDSA key, OpenSSH format. For servers that cannot accept Ed25519. |
| [`tpastream_sftp_ecdsa.ssh2`](pathname:///keys/tpastream_sftp_ecdsa.ssh2) | The same ECDSA key, SSH2 (RFC 4716) format |

**Ed25519 key**

- Type: Ed25519, 256 bits
- Created: 2026-11-28, no expiry
- Fingerprint: `SHA256:VTMgza5inttqJPLm3slSxbMpMRQUQEfsi6+Dq5peJbA`

**ECDSA key**

- Type: ECDSA, NIST P-256 (`ecdsa-sha2-nistp256`)
- Created: 2026-11-28, no expiry
- Fingerprint: `SHA256:SCK5QiHhOYxtHDquoWcAYl64JhKndhCsJ3kf3+WIvvY`

Use the OpenSSH file on Linux and macOS. Use the SSH2 file if your SFTP
software asks for that format, as some Windows and commercial products
do. Both files of a pair hold the same key.

## New PGP keys {#new-pgp-keys}

Use the Ed25519 key unless your software cannot use Curve25519. In
that case, use the NIST P-384 key. Both are OpenPGP version 4 keys with
AES and SHA-2 preferences, and they work with current versions of
GnuPG. Older and commercial OpenPGP products support the NIST P-384 key
more widely.

| File | What it is |
|---|---|
| [`tpastream_pgp_2026.asc`](pathname:///keys/tpastream_pgp_2026.asc) | Ed25519 and Curve25519 key. **Recommended.** |
| [`tpastream_pgp_2026_nistp384.asc`](pathname:///keys/tpastream_pgp_2026_nistp384.asc) | NIST P-384 key. For software that cannot use Curve25519. |

**Ed25519 key**

- User ID: `TPA Stream (2026) <dev@tpastream.com>`
- Type: Ed25519 primary key (signing), Curve25519 encryption subkey
- Created: 2026-11-28, no expiry
- Primary key fingerprint: `326C 7033 372C 2CCB BAE7 E491 8602 BF73 BC4C ACC1`
- Encryption subkey fingerprint: `C472 6923 CE00 8DDD F961 481C 44D6 6BAD 4045 0CDA`

**NIST P-384 key**

- User ID: `TPA Stream (2026, NIST P-384) <dev@tpastream.com>`
- Type: NIST P-384 primary key (signing), NIST P-384 encryption subkey
- Created: 2026-11-28, no expiry
- Primary key fingerprint: `2297 9DAE 29EA A218 B43E CE4A 3146 3809 5309 6D4E`
- Encryption subkey fingerprint: `D5AE 84EB 396D 6ACD CD7D 123F 5B9E A7E6 B381 7FFB`

## RSA keys {#rsa-keys}

These are our original keys. They remain valid and in use.

| File | What it is |
|---|---|
| [`stream_sftp.pub`](https://app.tpastream.com/static/stream_sftp.pub) | RSA SSH key, OpenSSH format |
| [`stream_sftp.ssh2`](https://app.tpastream.com/static/stream_sftp.ssh2) | The same RSA SSH key, SSH2 (RFC 4716) format |
| [`pgp.asc`](https://app.tpastream.com/static/pgp.asc) | RSA PGP key |

**RSA SSH key**

- Type: RSA, 2048 bits
- Fingerprint: `SHA256:JyPGk56B85dTIHl3kwqDCjYEF8f3XJcafmJwWIR72wU`

**RSA PGP key**

- User ID: `TPA Stream <dev@tpastream.com>`
- Type: RSA, 4096 bits
- Created: 2022-08-16
- Primary key fingerprint: `8465 E98E E115 7BF4 85C1 0886 728F 276B F5E1 8BBA`
- Encryption subkey fingerprint: `A1E0 D013 8EEE 457B 8E80 1247 DC79 7235 1776 F9CA`

## Check the files

Compare what you downloaded with the values above before you install
or import anything.

To print the fingerprint of an SSH key file:

```bash
ssh-keygen -lf tpastream_sftp_ed25519.pub
```

To print the fingerprints of a PGP key file:

```bash
gpg --show-keys --with-fingerprint --with-subkey-fingerprint tpastream_pgp_2026.asc
```

Use the name of the file you downloaded.

## Install an SSH key

Add the key to the `authorized_keys` file of the account on your SFTP
server that TPA Stream logs in to:

```bash
cat tpastream_sftp_ed25519.pub >> ~/.ssh/authorized_keys
```

Run this as that account, or edit the file by another method that your
server allows. Some SFTP products manage keys in their own settings
instead. In that case, upload the `.pub` file, or the `.ssh2` file if
the product needs that format.

If our RSA key is already installed, add the new key beside it and
tell us. We switch the connection to the new key and confirm before
you remove the RSA key. See
[We log in to your SFTP server](/elliptic-curve-keys#we-log-in-to-your-sftp-server).

## Encrypt a file for TPA Stream

Import the PGP key once:

```bash
gpg --import tpastream_pgp_2026.asc
```

Then encrypt each file you send us. Name our key by its fingerprint:

```bash
gpg --encrypt --recipient 326C7033372C2CCBBAE7E4918602BF73BC4CACC1 \
  --output members.csv.gpg members.csv
```

For the NIST P-384 key, use `22979DAE29EAA218B43ECE4A3146380953096D4E`.
For the RSA key, use `8465E98EE1157BF485C10886728F276BF5E18BBA`.

Use the fingerprint, not the email address. All of our PGP keys share
the address `dev@tpastream.com`, so `--recipient dev@tpastream.com` can
match more than one key.

We decrypt files encrypted to any of our published keys, old or new.
You can switch keys whenever you want, and you do not need to tell us.

GPG asks you to trust a newly imported key before it encrypts to it.
After you have compared the fingerprints above, mark the key as trusted
with `gpg --edit-key` followed by the fingerprint, and the `trust`
command.

## Check the signature on a file from TPA Stream

If your delivery is set up with signing, each encrypted file we send
you is also signed with one of our PGP keys. The signature is inside
the encrypted file, so there is no separate signature file. GPG checks
it when you decrypt:

```bash
gpg --decrypt --output claims.csv claims.csv.pgp
```

Look for a line like this in the output. It names the key that signed
the file:

```text
gpg: Good signature from "TPA Stream (2026) <dev@tpastream.com>"
```

To have your deliveries signed with a new key, see
[You verify our PGP signature](/elliptic-curve-keys#you-verify-our-signature).

## Our IP addresses

Our outgoing connections come from a fixed set of addresses. See
[Egress IP addresses](/api/security#egress-ip-addresses).

## Questions

Contact TPA Stream support at support@tpastream.com.
