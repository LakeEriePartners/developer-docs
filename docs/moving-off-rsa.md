---
title: Moving off RSA
sidebar_label: Moving off RSA
description: How to move each connection with TPA Stream from RSA keys to elliptic-curve keys, at your own pace.
---

# Moving off RSA

TPA Stream supports elliptic-curve keys everywhere you exchange data
with us. This page tells you how to move each connection from RSA to
elliptic-curve keys. You can move quickly or at your own pace. You can
move one connection at a time, and nothing stops working while you do.

Find your situation in the table, then follow that section.

| Area | We recommend | We also support | Being retired |
|---|---|---|---|
| [Your key for our SFTP server](#you-use-our-sftp-server) | Ed25519 | ECDSA | RSA login keys |
| [Our key for your SFTP server](#we-log-in-to-your-sftp-server) | Ed25519 (new key) | ECDSA NIST P-256 (new key) | RSA 2048 (current key) |
| [Our PGP key for files you encrypt](#you-encrypt-files-for-us) | Ed25519 and Curve25519 (new key) | NIST P-384 (new key) | RSA 4096 (current key) |
| [Our PGP signature on files we send](#you-verify-our-signature) | Ed25519 (new key) | NIST P-384 (new key) | RSA 4096 (current key) |
| [Your key for our API](#you-call-our-api-with-an-ssh-key) | Ed25519 | ECDSA. RSA keys you registered earlier keep working for now. | None |
| [SFTP session encryption](#sftp-encryption-settings) | Curve25519 key exchange today, post-quantum hybrid key exchange once added with the update; AES-GCM ciphers | Other elliptic-curve and larger Diffie-Hellman key exchange, AES-CTR ciphers with SHA-2 message authentication | Diffie-Hellman group 14, ChaCha20-Poly1305, SHA-1 and non-ETM message authentication, UMAC, `ssh-rsa` host key signatures |
| HTTPS | ECDSA certificates, already in place on every TPA Stream hostname | | Nothing to change |

Our current RSA keys stay valid while you move. Download links and
fingerprints for every key are on [Our public keys](/public-keys).

## You upload to or download from our SFTP server {#you-use-our-sftp-server}

Our SFTP server is `sftp.data.tpastream.com`, port 22. It accepts
Ed25519 and ECDSA login keys today.

1. Create an Ed25519 key on the system that connects to us:

   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/tpastream_ed25519
   ```

   If your software cannot use Ed25519, create an ECDSA key instead:

   ```bash
   ssh-keygen -t ecdsa -b 256 -f ~/.ssh/tpastream_ecdsa
   ```

   If your SFTP software creates keys itself, choose Ed25519 in its key
   settings, or ECDSA if it does not offer Ed25519.

2. Send the **public** key to support@tpastream.com, with the login
   name you use on our server. The public key is the `.pub` file, one
   line that starts with `ssh-ed25519` or `ecdsa-sha2-nistp256`. Never
   send the private key.
3. We add the new key beside your current key and tell you when it is
   in place. Your current key keeps working.
4. Switch your software to the new key and connect.
5. Tell us that the new key works.
6. We remove your old key from your login and confirm.

### Encryption settings {#sftp-encryption-settings}

We are updating the encryption settings on our SFTP server. We contact
each partner before the change. Your client needs at least one option
from each group below. You can ask us at any time to check your
connection.

**Options we support and will keep:**

| Group | Options |
|---|---|
| Key exchange, added with the update (post-quantum hybrids) | `mlkem768x25519-sha256`, `mlkem768nistp256-sha256`, `mlkem1024nistp384-sha384` |
| Key exchange, available today | `curve25519-sha256`, `curve25519-sha256@libssh.org`, `ecdh-sha2-nistp256`, `ecdh-sha2-nistp384`, `ecdh-sha2-nistp521`, `diffie-hellman-group16-sha512`, `diffie-hellman-group18-sha512`, `diffie-hellman-group-exchange-sha256` |
| Ciphers | `aes128-gcm@openssh.com`, `aes256-gcm@openssh.com`, `aes128-ctr`, `aes192-ctr`, `aes256-ctr` |
| Message authentication | `hmac-sha2-256-etm@openssh.com`, `hmac-sha2-512-etm@openssh.com` |

Message authentication applies only to the CTR ciphers. The GCM
ciphers do not use a separate message authentication option.

**Options being retired with the update:**

| Group | Options |
|---|---|
| Key exchange | `diffie-hellman-group14-sha256`, `diffie-hellman-group14-sha1` |
| Ciphers | `chacha20-poly1305@openssh.com` |
| Message authentication | `hmac-sha1`, `hmac-sha1-etm@openssh.com`, `hmac-sha2-256`, `hmac-sha2-512` (the forms without `etm`), and all `umac-*` options |
| Host key signature | `ssh-rsa` (SHA-1). After the update, our server offers its host key with `rsa-sha2-256` and `rsa-sha2-512` signatures only. |

Host key changes, if any, will be announced on this page and to each
partner in advance.

### Test your connection

With the OpenSSH command-line client, connect with verbose output:

```bash
sftp -v -i ~/.ssh/tpastream_ed25519 your-login@sftp.data.tpastream.com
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
sftp -v -i ~/.ssh/tpastream_ed25519 \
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
| [`tpastream_sftp_ed25519.pub`](pathname:///keys/tpastream_sftp_ed25519.pub) | Recommended | `SHA256:VTMgza5inttqJPLm3slSxbMpMRQUQEfsi6+Dq5peJbA` |
| [`tpastream_sftp_ecdsa.pub`](pathname:///keys/tpastream_sftp_ecdsa.pub) | If your server cannot accept Ed25519 | `SHA256:SCK5QiHhOYxtHDquoWcAYl64JhKndhCsJ3kf3+WIvvY` |

Each key is also available in SSH2 (RFC 4716) format for software that
needs it. See [Our public keys](/public-keys#new-ssh-keys).

1. Download the key you chose and check its fingerprint:

   ```bash
   ssh-keygen -lf tpastream_sftp_ed25519.pub
   ```

2. Add it to the account we log in to, **beside** our current RSA key.
   Do not remove the RSA key yet.

   ```bash
   cat tpastream_sftp_ed25519.pub >> ~/.ssh/authorized_keys
   ```

   If your SFTP product manages keys in its own settings, add the new
   key there as a second key for the same account.

3. Tell support@tpastream.com which key you installed, and the host
   name and login of the connection.
4. We switch that connection to the new key, run a transfer, and
   confirm with you. If we have more than one connection to you, we can
   switch them one at a time.
5. After we confirm, remove our RSA key. In `authorized_keys` it is
   the line that starts with `ssh-rsa` and has the fingerprint
   `SHA256:JyPGk56B85dTIHl3kwqDCjYEF8f3XJcafmJwWIR72wU`. To print the
   fingerprint of every line in the file:

   ```bash
   ssh-keygen -lf ~/.ssh/authorized_keys
   ```

We never need you to remove the old key first. If your firewall limits
who can connect, our addresses are listed under
[Egress IP addresses](/api/security#egress-ip-addresses). They do not
change when the key changes.

## You encrypt files for us with PGP {#you-encrypt-files-for-us}

We have two new PGP keys:

| Key | When to use it | Primary key fingerprint |
|---|---|---|
| [`tpastream_pgp_2026.asc`](pathname:///keys/tpastream_pgp_2026.asc) | Recommended | `326C 7033 372C 2CCB BAE7 E491 8602 BF73 BC4C ACC1` |
| [`tpastream_pgp_2026_nistp384.asc`](pathname:///keys/tpastream_pgp_2026_nistp384.asc) | If your software cannot use Curve25519 | `2297 9DAE 29EA A218 B43E CE4A 3146 3809 5309 6D4E` |

Both are OpenPGP version 4 keys with AES and SHA-2 preferences, and
they work with current versions of GnuPG. If your software cannot read
the recommended key, use the NIST P-384 key, which older and commercial
OpenPGP products support more widely.

1. Import the key you chose:

   ```bash
   gpg --import tpastream_pgp_2026.asc
   ```

2. Check its fingerprints against [Our public keys](/public-keys#new-pgp-keys):

   ```bash
   gpg --show-keys --with-fingerprint --with-subkey-fingerprint tpastream_pgp_2026.asc
   ```

3. Encrypt to the new key by its fingerprint:

   ```bash
   gpg --encrypt --recipient 326C7033372C2CCBBAE7E4918602BF73BC4CACC1 \
     --output members.csv.gpg members.csv
   ```

   For the NIST P-384 key, use
   `22979DAE29EAA218B43ECE4A3146380953096D4E`.

Use the fingerprint, not the email address. Our old and new keys share
the address `dev@tpastream.com`, so `--recipient dev@tpastream.com` can
match more than one key.

No coordination is needed. We decrypt files encrypted to any of our
published keys, old or new. You can switch whenever you want, and you
do not need to tell us.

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

Our API accepts Ed25519 and ECDSA keys for signed requests. RSA keys
you registered earlier keep working for now. To create a new key and
replace an RSA key, see
[Generating an SSH Key](/api/ssh-keys#replacing-an-rsa-key).

## Why elliptic-curve keys {#why-elliptic-curve-keys}

Elliptic-curve keys are the default for new keys in current versions
of OpenSSH and GnuPG. They are much smaller than RSA keys of the same
strength, so keys and signatures are shorter. They rest on
a different mathematical problem from RSA: elliptic-curve discrete
logarithms rather than factoring large numbers.

Elliptic-curve keys are not post-quantum. The post-quantum key
exchange options that come with the SFTP update protect the SFTP
session itself.

## If you cannot change yet {#if-you-cannot-change-yet}

Tell us at support@tpastream.com, and we plan around your schedule.
Our RSA keys stay available while a partner still depends on them.

## Questions

Contact TPA Stream support at support@tpastream.com. We can check a
connection with you, or switch one at a time.
