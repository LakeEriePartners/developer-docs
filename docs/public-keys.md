---
title: Our public keys
sidebar_label: Our public keys
---

# Our public keys

TPA Stream publishes two public keys for file exchange: an SSH key and
a PGP key. This page says what each one is for, where to download it,
and how to check that you have the right file.

These are **our** keys. To create a key for your own API access, see
[Generating an SSH Key](/api/ssh-keys).

## What the keys are for

**SSH key.** When TPA Stream logs in to your SFTP server to deliver or
collect files, it uses this key. You install the public key for the
login that we use on your server.

**PGP key.** You encrypt the files you send us with this key. You can
also use it to verify the signature on files we send you.

## Downloads

| File | What it is |
|---|---|
| [`pgp.asc`](https://app.tpastream.com/static/pgp.asc) | PGP public key |
| [`stream_sftp.pub`](https://app.tpastream.com/static/stream_sftp.pub) | SSH public key, OpenSSH format |
| [`stream_sftp.ssh2`](https://app.tpastream.com/static/stream_sftp.ssh2) | The same SSH public key, SSH2 (RFC 4716) format |

Use the OpenSSH file on Linux and macOS. Use the SSH2 file if your SFTP
software asks for that format, as some Windows and commercial products
do. Both files hold the same key.

## Check the files

Compare what you downloaded with the values below before you install
or import anything.

### SSH key

- Type: RSA, 2048 bits
- Fingerprint: `SHA256:JyPGk56B85dTIHl3kwqDCjYEF8f3XJcafmJwWIR72wU`

To print the fingerprint of the file you downloaded:

```bash
ssh-keygen -lf stream_sftp.pub
```

### PGP key

- User ID: `TPA Stream <dev@tpastream.com>`
- Type: RSA, 4096 bits
- Created: 2022-08-16
- Primary key fingerprint: `8465 E98E E115 7BF4 85C1 0886 728F 276B F5E1 8BBA`
- Encryption subkey fingerprint: `A1E0 D013 8EEE 457B 8E80 1247 DC79 7235 1776 F9CA`

To print the fingerprints of the file you downloaded:

```bash
gpg --show-keys --with-fingerprint --with-subkey-fingerprint pgp.asc
```

## Install the SSH key

Add the key to the `authorized_keys` file of the account on your SFTP
server that TPA Stream logs in to:

```bash
cat stream_sftp.pub >> ~/.ssh/authorized_keys
```

Run this as that account, or edit the file by another method that your
server allows. Some SFTP products manage keys in their own settings
instead. In that case, upload `stream_sftp.pub`, or `stream_sftp.ssh2`
if the product needs that format.

## Encrypt a file for TPA Stream

Import the PGP key once:

```bash
gpg --import pgp.asc
```

Then encrypt each file you send us:

```bash
gpg --encrypt --recipient dev@tpastream.com --output members.csv.gpg members.csv
```

GPG asks you to trust a newly imported key before it encrypts to it.
After you have compared the fingerprints above, mark the key as trusted
with `gpg --edit-key dev@tpastream.com` and the `trust` command.

## Check the signature on a file from TPA Stream

If your delivery is set up with signing, each encrypted file we send
you is also signed with this key. The signature is inside the encrypted
file, so there is no separate signature file. GPG checks it when you
decrypt:

```bash
gpg --decrypt --output claims.csv claims.csv.pgp
```

Look for this line in the output:

```text
gpg: Good signature from "TPA Stream <dev@tpastream.com>"
```

## Our IP addresses

Our outgoing connections come from a fixed set of addresses. See
[Egress IP addresses](/api/security#egress-ip-addresses).

## Questions

Contact TPA Stream support at support@tpastream.com.
