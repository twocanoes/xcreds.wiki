## Requirements:
Apple Silicon or Intel Mac

## Overview
The RFID reader support in XCreds supports any CCID reader supports reading in RFID cards and tags. When a card is tapped, the reader passes the RFID UID to XCreds at the login window. XCreds then looks up a user name and password associated with the RFID ID in the secure user database that has been set up before login. If the RFID UID is associated with a user and password, that username and password is used to log in to the Mac. If it is a new account, the user account will be created and the user will log in. If the account exists and the password is valid, the user will be logged in with the password and the user keychain is unlocked.

## Secure User Database
To login to XCreds with an RFID, the user account information must be imported to XCreds ahead of the login. Since the username and password is sensitive information, it is encrypted. An ECC private key is created in the System keychain and it used to encrypt the user information and saved to a file on the disk, accessible only by an administrator. In order to decrypt the secure user data, only the XCreds process and administrators have access to the key.

## Installation Instructions 
1. Install fresh copy of macOS Sequoia on a Mac. 
1. Setup the mac with setup assistant.
1. At the desktop, Install xcreds, selecting a build that is version 5.1, build 7205 or later, from the [prebeta builds](https://github.com/twocanoes/xcreds/releases/tag/prebeta),.
1. Install configuration profile from and approve in system settings
1. Plug in reader and allow access to accessory
1. open terminal and add tap rfid users:

`sudo /Applications/XCreds.app/Contents/MacOS/XCreds import-user --fullname "Timothy Perfitt" --username "tperfitt" --password "twocanoes" --rfiduid "048d77c2cb7a80"`

7. Reboot


