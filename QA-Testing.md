# Testing XCreds

Start with a new install of the current release of macOS.  Use [Virtual Buddy](https://www.macupdate.com/app/mac/64005/virtualbuddy) to create a VM for this or a new macOS install on hardware if available.  

Create an admin account named "tcadmin" on macOS and install the [target build of XCreds](https://github.com/twocanoes/xcreds/releases/tag/prebeta).

Install the mobileconfig file for the example Azure account:  [xcreds_example_azure.mobileconfig](https://github.com/twocanoes/xcreds/releases/tag/prebeta)

Restart macOS and sign in using XCreds as the cloud provider user account "fred@twocanoes.com". Use the Azure user password provided separately.  Confirm a macOS user account is created for the Azure user account.

Check about the dialog content.

Check refresh from menubar.

Sign out and sign in from the XCreds login window.

Sign out and sign in from the macOS login window.

Try sign in from XCreds login window with no wifi, then log in from macOS login window.

Check trial message shown at XCreds login window.

Install license file and retest sign in from XCreds login window.

Remove license from macOS settings > profiles, then update macOS system time to simulate license expiration and retest XCreds menubar app refresh and XCreds login window sign in.

## Admin Guide
Review the [admin guide](https://twocanoes.com/knowledge-base/xcreds-admin-guide/) and test items described there.

## Optional

Change settings using Profile Creator to show/hide XCreds login window and menubar app components.

To reset password, go to: login.live.com

## Other

1. Download profile creator at : [https://github.com/ProfileCreator/ProfileCreator](https://github.com/ProfileCreator/ProfileCreator)
2. Turn on developer menu in prefs->advanced
3. Install the manifest from [https://github.com/twocanoes/xcreds/releases/tag/prebeta](https://github.com/twocanoes/xcreds/releases/tag/prebeta) into `~/Library/Application Support/ProfilePayloads/Manifests/ManagedPreferencesApplications`
