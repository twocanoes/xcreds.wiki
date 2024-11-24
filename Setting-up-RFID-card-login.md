## Requirements:
* Apple Silicon or Intel Mac
* CCID Compliant RFID Reader
* RFID Card

## Overview
The RFID reader support in XCreds supports any CCID reader supports reading in RFID cards and tags. When a card is tapped, the reader passes the RFID UID to XCreds at the login window. XCreds then looks up a user name and password associated with the RFID ID in the secure user database that has been set up before login. If the RFID UID is associated with a user and password, that username and password is used to log in to the Mac. If it is a new account, the user account will be created and the user will log in. If the account exists and the password is valid, the user will be logged in with the password and the user keychain is unlocked.

## Secure User Database
To login to XCreds with an RFID, the user account information must be imported to XCreds ahead of the login. Since the username and password is sensitive information, it is encrypted. An ECC private key is created in the System keychain and it used to encrypt the user information and saved to a file on the disk, accessible only by an administrator. In order to decrypt the secure user data, only the XCreds process and administrators have access to the key.

## Installation Instructions 
1. Install fresh copy of macOS Sequoia on a Mac. 
1. Setup the mac with setup assistant.
1. At the desktop, Install xcreds, selecting a build that is version 5.1, build 7205 or later, from the [prebeta builds](https://github.com/twocanoes/xcreds/releases/tag/prebeta).
1. Install [configuration profile](https://twocanoes-app-resources.s3.amazonaws.com/xcreds/xcreds_profile_rfid.configprofile) and approve in system settings.
1. Plug in CCID reader and approve access to the accessory. Allowing accessory access can also be set in System Settings or via MDM.

## Creating RFID Users

Open Terminal and add RFID users by running the command below. Adjust fullname, username, password, and rfiduid for as appropriate for each user. If a RFID UID is not recognized, it is logged to the log in /tmp (see the Logging section).

`sudo /Applications/XCreds.app/Contents/MacOS/XCreds import-user --fullname "Timothy Perfitt" --username "tperfitt" --password "twocanoes" --rfiduid "048d77c2cb7a80"`

Repeat this command for any additional users that are associated with RFID cards will be used to log in. There are options to import a list of users and manage the user database. Run `/Applications/XCreds.app/Contents/MacOS/XCreds -h` to see the options.

## Testing
1. Restart the Mac.
1. At the login window, tap the RFID card to the RFID card reader.
1. Once logged in, launch the XCreds app and set to launch at login. 
1. Put the mac to sleep or lock the screen, and the mac should fast user switch back to the XCreds login window. 
1. Tap the RFID card to log back in to the account.

## Important Configuration Profile Settings

* shouldSuppressLocalPasswordPrompt:true. XCreds normally prompts for a local password. This is not needed and this key prevents it.
* ccidSlotName: Feitian R502 Contactless Reader. This is the name of the reader. Since multiple readers or readers with multiple slots can be attached, the name of the reader must be specified. The name of the reader can be found in System Information under SmartCards in the top "Readers:" section. The name of any available readers is in the XCreds log as well (see the Logging section).
* shouldSwitchToLoginWindowWhenLocked:true. This setting will switch make the mac switch to the login window from the lock screen. The XCreds app must be running in userspace to activate the switching.

## Logging
The sample configuration profile sets up debug logging. The XCreds login window logs to /tmp/xcreds/xcreds.log. It is helpful to turn on Remote Login in System Settings->Sharing and ssh into the test mac. Look at the log with `tail -F /tmp/xcreds/xcreds.log` to see live output. Otherwise, the log can be viewed after logging in. The log in /tmp is deleted on each reboot.

There is also a user log in ~/Library/Logs/xcreds.log.



