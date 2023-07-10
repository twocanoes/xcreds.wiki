# Testing XCreds

## Basic Testing

1. Start with a new install of the current release of macOS.  Use [Virtual Buddy](https://www.macupdate.com/app/mac/64005/virtualbuddy) to create a VM for this or a new macOS install on hardware if available.  

1. Create an admin account named "tcadmin" on macOS and install the [target build of XCreds](https://github.com/twocanoes/xcreds/releases/tag/prebeta).

1. Install the mobileconfig file for the example Azure account:  [xcreds_example_azure.mobileconfig](https://github.com/twocanoes/xcreds/releases/tag/prebeta)

1. Restart macOS and sign in using XCreds with the cloud provider user credentials provided separately.  Confirm a macOS user account is created for the Azure user account.

1. When signed in to macOS using cloud user credentials, launch XCreds from the Applications folder in Finder.  Confirm the XCreds menubar item is shown and that after a moment it shows a green indicator.

1. Click the menubar item, then check the About the dialog content.

1. Click the menubar item, then click "Refresh" and confirm re-entering cloud credentials shows no indication of failure.

1. Sign out of macOS and note the macOS username shown when signing out.  Then from the XCreds cloud login window click "Switch Login Window" and confirm signing in using the macOS username for this account along with the same password entered earlier.  

1. Turn off WiFi (if using Virtual Buddy, turn off WiFi from the main macOS desktop). While network access is disabled, sign out of macOS, then from the XCreds cloud login window click "Switch Login Window" and try signing in using an existing macOS username and password.

1. Confirm that a trial status message is shown on the XCreds login window.

1. Install an XCreds license file, then sign out of macOS and confirm the trial status message is no longer shown and that the user can sign in again from the XCreds cloud login window.

1. Remove license from macOS settings > profiles.  Confirm the trial status message is shown again and note the trial time duration it states.  Update the macOS system time to simulate going beyond the expected trial end date. Retest XCreds menubar item refresh and XCreds login window sign in and confirm expected result.

## Advanced Settings Testing

See the [Admin Guide preferences section](https://twocanoes.com/knowledge-base/xcreds-admin-guide#preferences) to set up Profile Creator.  Profile Creator will be used to prepare a mobileconfig file that will change the default XCreds settings.  

Review release notes for the current build and use Profile Creator to test changing any settings that have been added, removed, or changed.  

To reset password, go to: login.live.com

## Other

1. Download profile creator at : [https://github.com/ProfileCreator/ProfileCreator](https://github.com/ProfileCreator/ProfileCreator)
2. Turn on developer menu in prefs->advanced
3. Install the manifest from [https://github.com/twocanoes/xcreds/releases/tag/prebeta](https://github.com/twocanoes/xcreds/releases/tag/prebeta) into `~/Library/Application Support/ProfilePayloads/Manifests/ManagedPreferencesApplications`
