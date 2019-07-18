***
Welcome to the Pass for iOS wiki! 
***

***Table of Contents***

- [Quick-start guide for Pass for iOS](#quick-start-guide-for-pass-for-ios)
  * [Setting up password repository](#setting-up-password-repository)
    + [HTTPS URL example](#https-url-example)
    + [SSH URL example](#ssh-url-example)
    + [Importing ASCII-armor encrypted SSH key](#importing-ascii-armor-encrypted-ssh-key)
    + [Using SSH keys uploaded via iTunes file sharing](#using-ssh-keys-uploaded-via-itunes-file-sharing)
  * [Setting up PGP key](#setting-up-pgp-key)
    + [Downloading from URL](#downloading-from-url)
    + [Importing ASCII-armor encrypted PGP key](#importing-ascii-armor-encrypted-pgp-key)
    + [Using PGP keys uploaded via iTunes file sharing](#using-pgp-keys-uploaded-via-itunes-file-sharing)
  * [Synchronizing your password store](#synchronizing-your-password-store)
- [Data organization](#data-organization)
  * [YAML support](#yaml-support)
- [Two-factor authentication support](#two-factor-authentication-support)
  * [OTPAuth Uri](#otpauth-uri)
  * [Inserting new TOTP/HOTP entries](#inserting-new-totp-hotp-entries)
- [Use the Pass extension to fill in Safari and apps](#use-the-pass-extension-to-fill-in-safari-and-apps)
  * [Setup the Pass extension](#setup-the-pass-extension)
  * [Use the Pass extension](#use-the-pass-extension)

<hr>

# Quick-start guide for Pass for iOS

Before using Pass for iOS, please make sure that you have your "password store" set up properly. To set up your "password store", please refer to the official [Password Store homepage](https://www.passwordstore.org), or our [Quick-start guide for pass](https://github.com/mssun/passforios/wiki/Quick-start-guide-for-pass).

## Setting up password repository

### HTTPS URL example
- Git repository URL: `https://gitlab.com/passforios-demo/demo.git`
- Username: `passforios-demo`
- Supported authentication Method: Password, SSH Keys
- Remarks: `https` is a must

### SSH URL example
- Git repository URL: `ssh://git@gitlab.com/passforios-demo/demo.git` (original is `git@gitlab.com:passforios-demo/demo.git`)
  - remember to include username in the url
  - remember to change ":" to "/"
- Username: `git`
- Supported authentication Method: SSH Keys, Password (only for self-built Git server, but note that GitHub, GitLab, etc. don't support password authentication.)
- Remarks: Username should be specified *both* in the "Git repository URL" field and in the "username" field

### Importing ASCII-armor encrypted SSH key

Adding SSH key in ASCII armored format is supported. Use something like `cat ~/.ssh/id_rsa` to get the key in this specific format.

### Using SSH keys uploaded via iTunes file sharing

You may also use iTunes file sharing function to upload your SSH private key with the name `ssh_key` to the document root directory. Then, click "Settings->PGP Key->iTunes File Sharing" to import your keys. Your uploaded files will be imported and removed from the document root directory.

### Remarks

Pass supports push/push from/to the master branch. We don't support password-store stored in non-master branches yet.

## Setting up PGP key 

There are various ways to set up PGP keys.

### Downloading from URL

Make sure that your keys can be accessed by https connection (e.g., test via `wget`). Then, fill in URLs for your public and private keys, tap "Save" and fill in your passphrase. 

- **[More secure]** A wonderful script that allows to transfer public/private keys from a server to Pass for iOS over https: [goerz/gpg-serve-key](https://github.com/goerz/gpg-serve-key)
- One quick example for uploading your keys to a temporary server manually. Remember to remove the keys from the server in time.
```
$ gpg --export -a D4763C61 > key.pub
$ gpg --export-secret-keys -a D4763C61 > key
$ scp key.pub key yourtemporaryserver
$ wget https://...yourtemporaryserver.../key    # make sure the key can be accessed by https connection
$ wget https://...yourtemporaryserver.../key.pub
```

### Importing ASCII-armor encrypted PGP key

Adding PGP key in ASCII armored format is supported. Here are some example codes to generate the ASCII-armored key. You could just copy and paste your keys. You could also [convert your ASCII-armored keys to a single or multiple QR codes](https://github.com/yishilin14/asc-key-to-qr-code-gif), and scan them using Pass for iOS.

```
$ gpg --export -a D4763C61               # copy to the app
$ gpg --export-secret-keys -a D4763C61   # copy to the app
```

### Using PGP keys uploaded via iTunes file sharing

You may also use iTunes file sharing function to upload your keys with names `gpg_key.pub` and `gpg_key` to the document root directory. Then, click "Settings->PGP Key->iTunes File Sharing" to import your keys. Your uploaded files will be imported and removed from the document root directory.

## Synchronizing your password store

Go to the "Passwords" tab in Pass for iOS, pull down to sync your passwords with the remote git (`git pull` and `git push`).

# Data organization

> "The password store does not impose any particular schema or type of organization of your data, as it is simply a flat text file, which can contain arbitrary data." From [https://www.passwordstore.org/](https://www.passwordstore.org/)

## YAML support

Pass provides YAML support. After removing the password line from the beginning of a file, the remaining lines are initially interpreted by the new YAML parser. In case it fails, the former implementation for "key: value" pairs is used.

An example data organization is as follows. 

```
1234abcd
url: https://test.test
login: test
e-mail: test@test.test
comment: |-
 this is a comment
 that covers
 multiple
 lines
notes:
 some
 notes
```

Pass displays the above entry as follows.

![](https://user-images.githubusercontent.com/16365760/36681907-26eac9ce-1b1a-11e8-80ff-49dcccea1717.png)

# Two-factor authentication support

Pass for iOS provides support for Time-based One-time password (TOTP) and HMAC-based one-time password (HOTP). It is compatible with password entries (files) generated by [pass-otp](https://github.com/tadfisher/pass-otp), a pass extension for managing one-time-password (OTP) tokens. 

Pass for iOS generates TOTP/HOTP for a password entry if there is enough information to construct a valid OTP token.
- First, a valid OTPAuth URL (if existed) will be used to construct the OTP token.
- If the first step failed, OTP-related fields (if any) will be used to construct the OTP token.

## OTPAuth Uri

For what is a "valid OTPAuth Uri", please refer to [Key Uri Format](https://github.com/google/google-authenticator/wiki/Key-Uri-Format). Here is just a quick example:
```
otpauth://totp/Example:alice@google.com?secret=JBSWY3DPEHPK3PXP&issuer=Example
```

## Inserting new TOTP/HOTP entries

To insert a new TOTP/HOTP entry via Pass for iOS, you could scan the QR code of OTPAuth URL or manually type the OTPAuth URL.

# Use the Pass extension to fill in Safari and apps

Basically, our app works in the same way as the [1Password extension](https://support.1password.com/1password-extension-ios/). And we are also trying to be compatible with [Browserpass](https://github.com/dannyvankooten/browserpass). To make sure that your passwords could be filled automatically, the first line of your file should be your password, and your file must have a line starting with `username:` or `Username:` or `login:`, followed by your username. For example

```
$ pass website.com
your-super-secret-password
username: johndoe
```

## Setup the Pass extension

- Open Safari/Chrome and tap the Share icon.
- Swipe left on the bottom row of icons and tap More. 
- Turn on Pass. Move Pass to the top of the list, if you like.

## Use the Pass extension

**Safari/Chrome**
Visit the web page where you want to use the Pass extension to fill in your username and password. Tap the Share icon, select Pass, and then select the correct entry.

**Supported apps**
In the login page of a supported app, your will see a 1Password icon <img src="https://i.1pw.ca/media/buttons-and-icons/ios-extension-icon.png" width="15"> or a LastPass icon (what icon you will see depends on developers of the app). Click the icon and select Pass.

# F&Q about Pass Settings

Note that not all key algorithms are supported by the upstream packages we use. Here goes a list of [Supported/Unsupported Key Algorithms](Supported/Unsupported Key Algorithms).