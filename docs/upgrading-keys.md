---
title: Choosing SSH and PGP keys
sidebar_label: Connection hardening
description: The key types TPA Stream supports on every connection (RSA, Ed25519 and ECDSA), and how to add or switch a key.
keywords: [RSA, RSA 4096, Ed25519, ECDSA, SSH keys, PGP keys, SFTP, key rotation, post-quantum]
---

# Choosing SSH and PGP keys

This is our guide to the key types TPA Stream supports on every
connection, and how to add or switch a key. It covers every kind of
connection: SFTP in both directions, PGP, webhooks, and our API. Each
section gives the exact steps and the keys you need.

We support RSA, Ed25519 and ECDSA keys. For a new SSH login key we
suggest RSA 4096, which every SFTP product supports. Ed25519 and ECDSA
P-384 are also fully supported. If you choose to switch
a key, you can move one connection at a time, nothing stops working
while you do, and we contact you directly before anything changes for
a connection of yours.

Find your situation in the table, then follow that section.

| Area | Our suggestion | Also supported |
|---|---|---|
| [Your key for our SFTP server](#you-use-our-sftp-server) | RSA 4096 | Ed25519, ECDSA P-384, RSA 3072 or more |
| [Our key for your SFTP server](#we-log-in-to-your-sftp-server) | RSA 4096 | Ed25519, RSA 2048 (our original key) |
| [Our PGP key for files you encrypt](#you-encrypt-files-for-us) | RSA 4096 (our original key) | NIST P-384, Ed25519 with Curve25519 |
| [Our PGP signature on files we send](#you-verify-our-signature) | RSA 4096 (our original key) | NIST P-384, Ed25519 |
| [Your key for our API](#you-call-our-api-with-an-ssh-key) | RSA 4096 | Ed25519, ECDSA |
| [Our signature on webhooks](#you-verify-our-webhook-signature) | RSA 4096 (`TPAStream-Signature-RSA4096` header) | Ed25519 (`TPAStream-Signature-Ed25519` header), original RSA key (`TPAStream-Signature` header). All three are sent on every webhook. |
| [SFTP session encryption](#sftp-encryption-settings) | NIST P-384 or Curve25519 key exchange with AES-GCM ciphers | See the [full list](#sftp-encryption-settings), which also covers a few older options we are phasing out |
| HTTPS | ECDSA P-384 certificates on our customer-facing hostnames | |

Download links and fingerprints for every key are on
[Our public keys](/public-keys).

## You upload to or download from our SFTP server {#you-use-our-sftp-server}

Our SFTP server is `sftp.data.tpastream.com`, port 22. It accepts
RSA, Ed25519 and ECDSA login keys. To add a new key or switch keys:

1. Create an RSA 4096 key on the system that connects to us:

   ```bash
   ssh-keygen -t rsa -b 4096 -f ~/.ssh/tpastream_rsa4096
   ```

   If you prefer an elliptic-curve key, Ed25519 and ECDSA P-384 are
   also supported:

   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/tpastream_ed25519
   ```

   ```bash
   ssh-keygen -t ecdsa -b 384 -f ~/.ssh/tpastream_ecdsa
   ```

   If your SFTP software creates keys itself, choose RSA with 4096 bits
   in its key settings.

   New RSA keys should be 3072 bits or more. RSA keys of 2048 bits keep
   working. We are retiring 1024-bit RSA keys, which are below the
   current recommended minimum, and we contact each partner that has
   one before anything changes.

2. Send the **public** key to support@tpastream.com, with the login
   name you use on our server. The public key is the `.pub` file, one
   line that starts with `ssh-rsa`, `ssh-ed25519` or
   `ecdsa-sha2-nistp384`. Never send the private key.
3. We add the new key beside your current key and tell you when it is
   in place. Your current key keeps working.
4. Switch your software to the new key and connect.
5. Tell us that the new key works.
6. We remove your old key from your login and confirm.

### Encryption settings {#sftp-encryption-settings}

We are updating the encryption settings on our SFTP server, in line
with our hosting provider's current recommended list. We contact each
partner before the change. Your client needs at least one option from
each group below, and current SFTP software already has them. You can
ask us at any time to check your connection.

**Options we support and will keep:**

| Group | Options |
|---|---|
| Key exchange, added with the update (post-quantum hybrids) | `mlkem768x25519-sha256`, `mlkem768nistp256-sha256`, `mlkem1024nistp384-sha384` |
| Key exchange, available today | `curve25519-sha256`, `curve25519-sha256@libssh.org`, `ecdh-sha2-nistp256`, `ecdh-sha2-nistp384`, `ecdh-sha2-nistp521`, `diffie-hellman-group16-sha512`, `diffie-hellman-group18-sha512`, `diffie-hellman-group-exchange-sha256` |
| Ciphers | `aes128-gcm@openssh.com`, `aes256-gcm@openssh.com`, `aes128-ctr`, `aes192-ctr`, `aes256-ctr` |
| Message authentication | `hmac-sha2-256-etm@openssh.com`, `hmac-sha2-512-etm@openssh.com` |

Message authentication applies only to the CTR ciphers. The GCM
ciphers do not use a separate message authentication option.

Each post-quantum hybrid option combines a newer method with an
established elliptic-curve method, and the connection stays secure as
long as either one holds. Your client does not need them: any option
from the "available today" row works.

**Older options that the update phases out:**

| Group | Options |
|---|---|
| Key exchange | `diffie-hellman-group14-sha256`, `diffie-hellman-group14-sha1` |
| Ciphers | `chacha20-poly1305@openssh.com` |
| Message authentication | `hmac-sha1`, `hmac-sha1-etm@openssh.com`, `hmac-sha2-256`, `hmac-sha2-512` (the forms without `etm`), and all `umac-*` options |
| Host key signature | `ssh-rsa` (SHA-1). After the update, our server offers its host key with `rsa-sha2-256` and `rsa-sha2-512` signatures only. |

This list concerns older connection settings, most of them based on
SHA-1. It does not affect RSA keys: RSA login keys keep working, and
our server keeps its RSA host key.

Host key changes, if any, will be announced on this page and to each
partner in advance.

### Test your connection

With the OpenSSH command-line client, connect with verbose output:

```bash
sftp -v -i ~/.ssh/tpastream_rsa4096 your-login@sftp.data.tpastream.com
```

Look for the lines that name what your client and our server agreed
on, for example:

```text
debug1: kex: algorithm: curve25519-sha256
debug1: kex: host key algorithm: rsa-sha2-512
debug1: kex: server->client cipher: aes128-gcm@openssh.com MAC: <implicit> compression: none
debug1: kex: client->server cipher: aes128-gcm@openssh.com MAC: <implicit> compression: none
```

Check each value against the tables above. To check that a connection
works with only the options we keep, limit the client to them:

```bash
sftp -v -i ~/.ssh/tpastream_rsa4096 \
  -o KexAlgorithms=curve25519-sha256,curve25519-sha256@libssh.org,ecdh-sha2-nistp256,ecdh-sha2-nistp384,ecdh-sha2-nistp521,diffie-hellman-group16-sha512,diffie-hellman-group18-sha512,diffie-hellman-group-exchange-sha256 \
  -o Ciphers=aes128-gcm@openssh.com,aes256-gcm@openssh.com,aes128-ctr,aes192-ctr,aes256-ctr \
  -o MACs=hmac-sha2-256-etm@openssh.com,hmac-sha2-512-etm@openssh.com \
  -o HostKeyAlgorithms=rsa-sha2-512,rsa-sha2-256 \
  your-login@sftp.data.tpastream.com
```

If the client and server have no option in common, OpenSSH stops with
a message such as `no matching key exchange method found` or
`no matching cipher found`.

### Notes for SFTP software

- Current versions of OpenSSH, and of most SFTP clients and managed
  file transfer products, support these options. If your connection
  runs on an older version, update to a current version.
- If your software lets you choose algorithms, make sure at least one
  option from each group in the first table is turned on.
- If your software logs the algorithms it negotiates, that log shows
  the same information as the OpenSSH test above.

## We log in to your SFTP server {#we-log-in-to-your-sftp-server}

When TPA Stream delivers or collects files on your SFTP server, we log
in with our SSH key. We have two new keys:

| Key | When to use it | Fingerprint |
|---|---|---|
| [`tpastream_sftp_rsa4096.pub`](pathname:///keys/tpastream_sftp_rsa4096.pub) | Suggested | `SHA256:ZbZmvd1bBaIOO3b6+SXSU3cTpTx1ZEheimX1+WCqAks` |
| [`tpastream_sftp_ed25519.pub`](pathname:///keys/tpastream_sftp_ed25519.pub) | If you prefer an elliptic-curve key | `SHA256:VTMgza5inttqJPLm3slSxbMpMRQUQEfsi6+Dq5peJbA` |

Each key is also available in SSH2 (RFC 4716) format for software that
needs it. See [Our public keys](/public-keys#new-ssh-keys).

1. Download the key you chose and check its fingerprint:

   ```bash
   ssh-keygen -lf tpastream_sftp_rsa4096.pub
   ```

2. Add it to the account we log in to. If our RSA key is already
   installed there, add the new key **beside** it and leave the RSA
   key in place for now.

   ```bash
   cat tpastream_sftp_rsa4096.pub >> ~/.ssh/authorized_keys
   ```

   If your SFTP product manages keys in its own settings, add the new
   key there as a second key for the same account.

3. Tell support@tpastream.com which key you installed, and the host
   name and login of the connection.
4. We switch that connection to the new key, run a transfer, and
   confirm with you. If we have more than one connection to you, we can
   switch them one at a time.
5. After we confirm, you can remove our RSA key. In `authorized_keys` it is
   the line that starts with `ssh-rsa` and has the fingerprint
   `SHA256:JyPGk56B85dTIHl3kwqDCjYEF8f3XJcafmJwWIR72wU`. Our new RSA
   4096 key also starts with `ssh-rsa`, so go by the fingerprint: the
   new key has the fingerprint
   `SHA256:ZbZmvd1bBaIOO3b6+SXSU3cTpTx1ZEheimX1+WCqAks` and stays. To
   print the fingerprint of every line in the file:

   ```bash
   ssh-keygen -lf ~/.ssh/authorized_keys
   ```

We never need you to remove the old key first. If your firewall limits
who can connect, our addresses are listed under
[Egress IP addresses](/api/security#egress-ip-addresses). They do not
change when the key changes.

## You encrypt files for us with PGP {#you-encrypt-files-for-us}

Our original RSA 4096 PGP key remains fully supported, and you do not
need to switch. If you prefer an elliptic-curve key, we have two:

| Key | When to use it | Primary key fingerprint |
|---|---|---|
| [`tpastream_pgp_2026_nistp384.asc`](pathname:///keys/tpastream_pgp_2026_nistp384.asc) | NIST P-384. Older and commercial OpenPGP products support it widely. | `2297 9DAE 29EA A218 B43E CE4A 3146 3809 5309 6D4E` |
| [`tpastream_pgp_2026.asc`](pathname:///keys/tpastream_pgp_2026.asc) | Ed25519 with Curve25519, if your software prefers it | `326C 7033 372C 2CCB BAE7 E491 8602 BF73 BC4C ACC1` |

Both are OpenPGP version 4 keys with AES and SHA-2 preferences, and
they work with current versions of GnuPG.

1. Import the key you chose:

   ```bash
   gpg --import tpastream_pgp_2026_nistp384.asc
   ```

2. Check its fingerprints against [Our public keys](/public-keys#new-pgp-keys):

   ```bash
   gpg --show-keys --with-fingerprint --with-subkey-fingerprint tpastream_pgp_2026_nistp384.asc
   ```

3. Encrypt to the new key by its fingerprint:

   ```bash
   gpg --encrypt --recipient 22979DAE29EAA218B43ECE4A3146380953096D4E \
     --output members.csv.gpg members.csv
   ```

   For the Ed25519 key, use
   `326C7033372C2CCBBAE7E4918602BF73BC4CACC1`.

Use the fingerprint, not the email address. Our keys share
the address `dev@tpastream.com`, so `--recipient dev@tpastream.com` can
match more than one key.

No coordination is needed. We decrypt files encrypted to any of our
published keys. You can switch whenever you want, and you do not need
to tell us.

## You verify our PGP signature {#you-verify-our-signature}

If your deliveries from us are signed, your software checks the
signature with our public key.

1. Import the new key you want us to sign with, as in the section
   above. Keep our current key imported.
2. Tell support@tpastream.com which new key you imported.
3. We switch the signing key for your deliveries and tell you when.
4. Check the next file. When you decrypt it, GPG names the new key:

   ```text
   gpg: Good signature from "TPA Stream (2026) <dev@tpastream.com>"
   ```

   For the NIST P-384 key, the name is
   `TPA Stream (2026, NIST P-384)`.

## You call our API with an SSH key {#you-call-our-api-with-an-ssh-key}

Our API accepts RSA, Ed25519 and ECDSA keys for signed requests. For a
new key we suggest RSA 4096. To create a key, or to switch from an RSA key,
see
[Generating an SSH Key](/api/ssh-keys#replacing-an-rsa-key).

## You verify our webhook signature {#you-verify-our-webhook-signature}

Every webhook we send carries three signatures, in three headers:

- `TPAStream-Signature-RSA4096` is signed with our RSA 4096 key. It is
  our suggestion.
- `TPAStream-Signature-Ed25519` is signed with our Ed25519 key.
- `TPAStream-Signature` is signed with our original RSA key. It remains
  valid and continues to be sent, exactly as before.

All three headers are sent on every webhook, so you can verify any one
of them. To use the RSA 4096 signature:

1. Download `tpastream_sftp_rsa4096.pub` from
   [Our public keys](/public-keys#new-ssh-keys) and check its
   fingerprint.
2. Verify the JWT in the `TPAStream-Signature-RSA4096` header with that
   key, using the `RS256` algorithm. A Python example is on
   [Webhook Security](/connect/webhook-security).

To use the Ed25519 signature instead:

1. Download `tpastream_sftp_ed25519.pub` from
   [Our public keys](/public-keys#new-ssh-keys) and check its
   fingerprint.
2. Verify the JWT in the `TPAStream-Signature-Ed25519` header with that
   key, using the `EdDSA` algorithm. A Python example is on
   [Webhook Security](/connect/webhook-security).

No coordination is needed. You can switch whenever you want, with no
downtime, and you do not need to tell us.

## Why we offer more than one key type {#why-modern-keys}

RSA, Ed25519 and ECDSA are all in wide use, and SFTP products differ in
which of them they support. Supporting all three lets each partner use
what their own security policy and software prefer. Supporting several
key types also means a connection never depends on a single algorithm,
so a partner who wants to change key type can do so without changing
anything else.

## Post-quantum cryptography {#post-quantum}

The updated SFTP encryption settings add post-quantum hybrid key
exchange, listed under [Encryption settings](#sftp-encryption-settings).
A hybrid combines a newer method with an established one, and the
session stays protected as long as either holds. Login keys, host keys
and certificates use established algorithms, as they do across the
industry today. We will add post-quantum key types here as they become
standard in SFTP and TLS software.

## Timing {#timing}

This page sets no deadline. Switch when it suits you. If we plan a
change that affects one of your connections, we tell you directly and
work around your schedule. Our RSA keys remain supported, and we have
no plan to withdraw them.

## Questions

Contact TPA Stream support at support@tpastream.com. We can check a
connection with you, or switch one at a time.
