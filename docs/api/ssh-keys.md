---
title: Generating an SSH Key
sidebar_label: Generating an SSH Key
---

{/* The heading anchors on this page are linked from the TPA Stream app. Keep them stable. */}

# Generating an SSH Key

This page is about your own key for API access. To install TPA Stream's
key on your SFTP server, see [Our public keys](/public-keys).

To generate an SSH keypair:

1. Open your Terminal (Linux / macOS) or Git Bash (Windows).
2. Create an RSA 4096 key. We suggest it for a new key:

   ```bash
   ssh-keygen -t rsa -b 4096
   ```

   If you prefer an elliptic-curve key, Ed25519 is also supported:

   ```bash
   ssh-keygen -t ed25519
   ```

   If your software cannot use Ed25519, create an ECDSA key instead:

   ```bash
   ssh-keygen -t ecdsa -b 256
   ```

   Each command creates a new SSH keypair. We also accept ECDSA keys on
   the NIST P-384 and P-521 curves (`-b 384` or `-b 521`). Later steps
   on this page and in [Authentication](/api/authentication) work the
   same for every key type; use the file names of the key you created,
   such as `~/.ssh/id_rsa` for RSA or `~/.ssh/id_ed25519` for Ed25519.

   a. When prompted to "Enter a file in which to save the key," press
      Enter to accept the default location:

      ```
      Enter a file in which to save the key (/home/you/.ssh/id_<type>): [Press enter]
      ```

   b. At the prompt, you may enter a secure passphrase (optional):

      ```
      Enter passphrase (empty for no passphrase): [Type a passphrase]
      Enter same passphrase again: [Type passphrase again]
      ```

Once the keypair is created, upload the **public** half on the
[API access](https://app.tpastream.com/d/account/access) page (avatar
menu → **SSH keys & API access** → **New SSH key**). For a key that
belongs to an integration rather than a person, an administrator adds
it to a [service account](/api/service-accounts) instead.
See [Authentication](/api/authentication#2-add-your-public-key-to-your-tpa-stream-account)
for the rest of the setup, including the **required** step of adding
at least one allowed IP address on the same page. Until you do, every
request is refused with a `401`.

## Fingerprints {#fingerprints}

The keys table on the API access page shows each key's **SHA256
fingerprint**: a short hash of the public key, such as
`SHA256:3x4mpl3...`. It identifies the key without showing the key
itself.

To print the fingerprint of a key you hold, run:

```bash
ssh-keygen -lf ~/.ssh/id_rsa.pub
```

Use the path to your own `.pub` file. If the `SHA256:` value printed
matches the one shown in the app, the key you uploaded is the key you
are signing with. If they differ, you uploaded a different key, and
your requests will fail with `401 — JWT could not be verified`.

## Switching from an RSA key {#replacing-an-rsa-key}

RSA keys you registered earlier keep working. If you would like to
switch to a new key, such as an RSA 4096 or Ed25519 key, add the new
key first and remove the old one last, so your requests never stop:

1. Create a new key as described at the top of this page.
2. Upload its public half on the
   [API access](https://app.tpastream.com/d/account/access) page with
   **New SSH key**, beside your RSA key. For a service account, an
   administrator adds it on the account's **API access** tab.
3. Change your client to sign requests with the new private key.
4. Check that the new key's **Last used** date on the API access page
   shows your recent requests.
5. Delete the RSA key on the same page.

For our other keys and file exchange, see
[Choosing SSH and PGP keys](/upgrading-keys).
