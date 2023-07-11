# Testing XCreds

## Basic Testing

1. Start with a new install of the current release of macOS.  Use [Virtual Buddy](https://www.macupdate.com/app/mac/64005/virtualbuddy) to create a VM for this or a new macOS install on hardware if available.  

1. Create an admin account named "tcadmin" on macOS and install the [target build of XCreds](https://github.com/twocanoes/xcreds/releases/tag/prebeta).

1. Install the mobileconfig file for the example Azure account:  [xcreds_example_azure.mobileconfig](https://github.com/twocanoes/xcreds/releases/tag/prebeta).  (OIDC testing is not currently done for Google or Okta.)

1. Restart macOS and sign in using XCreds with the cloud provider user credentials provided separately.  Confirm a macOS user account is created for the Azure user account.

1. When signed in to macOS using cloud user credentials, launch XCreds from the Applications folder in Finder.  Confirm the XCreds menubar item is shown and that after a moment it shows a green indicator.

1. Click the menubar item, then check the About the dialog content.

1. Click the menubar item, then click "Refresh" and confirm re-entering cloud credentials shows no indication of failure.

1. Sign out of macOS and note the macOS username shown when signing out.  Then from the XCreds cloud login window click "Switch Login Window" and confirm signing in using the macOS username for this account along with the same password entered earlier.  

1. Turn off WiFi (if using Virtual Buddy, go to `macOS settings > Network > Ethernet` and click `Make Inactive`). While network access is disabled, sign out of macOS, then from the XCreds cloud login window click "Switch Login Window" and try signing in using an existing macOS username and password.

1. Confirm that a trial status message is shown on the XCreds login window.

1. Install an XCreds license file, then sign out of macOS and confirm the trial status message is no longer shown and that the user can sign in again from the XCreds cloud login window.

1. Remove license from macOS settings > profiles.  Confirm the trial status message is shown again and note the trial time duration it states.  Update the macOS system time to simulate going beyond the expected trial end date. Retest XCreds menubar item refresh and XCreds login window sign in and confirm expected result.

## Troubleshooting

### Client ID

It may be necessary to update the Azure mobileconfig file value for `clientID` to match the value for the example Azure account.  The clientID can be found from the [Azure Portal](https://portal.azure.com) by searching for `App Registrations`, then clicking `All applications` and finding the record for `xcreds`.  This will show the value to use for XCreds for `Application (client) ID`.

### Redirect URI

It may be necessary to verify the Azure mobileconfig file value for `redirectURI`.  This can be any value but must match configuration in Azure Portal.  Go to [Azure Portal](https://portal.azure.com) > `App Registrations` > `All applications` > `xcreds`.  Click on `Redirect URIs` and verify the correct value to use in the mobileconfig file or add a new redirect URI in Azure Portal for this.

## Advanced Settings Testing

See the [Admin Guide preferences section](https://twocanoes.com/knowledge-base/xcreds-admin-guide#preferences) to set up Profile Creator.  Profile Creator is used to prepare a mobileconfig file that will change the default XCreds settings.  

### Update Profile Creator Manifest

When testing unreleased builds of XCreds it is necessary to update Profile Creator with a manifest file that contains information on what is new in XCreds.  To get the manifest file for the current build, install XCreds and find the app file in Finder > Applications.  Control-click the app file and choose `Show Package Contents`.  Go to `Contents > Resources > com.twocanoes.xcreds.plist` and copy this plist file.  After installing and launching Profile Creator, go to Profile Creator settings > Payloads.  Uncheck the two items near the bottom under `Payload Manifests` that says `Automatically check for updates (on launch)` and `Automatically download available updates`.  These must be disabled to allow overriding the manifest file for testing.  Next go to Finder and press Ctrl-Shift-G and enter the following file path: `~/Library/Application Support/ProfilePayloads/Manifests/ManagedPreferencesApplications`.  Press enter to go to this location and paste the manifest plist file copied from the Applications folder.  The copied file should replace the corresponding file in `~/Library/...`.  Relaunch Profile Creator after updating the manifest plist file.

### Create A Profile

In Profile Creator click the plus button to create a new profile.  Give it a name such as `XCreds simple`.  Next a few lines below the box for profile name find `Payload Scope` and select `System`.  Then from the toolbar at the left side find where it says `General 1 Payload` and below this find where there is a row with a checkmark, an Apple logo, and an App Store logo.  Click the App Store logo, then below this scroll to the bottom and find the item named XCreds.  Drag the XCreds item up to just under where is says `General 1 Payload`.

There should now be one item that says `General 1 Payload` and one that says `XCreds 1 Payload`.  Click on the XCreds one and confirm that the current XCreds version and build numbers are shown near the top of the window.  

The profile window will then show a list of Disabled Keys with a description and a plus button for each to add them to the profile.  Start with creating the simplest profile for Azure authentication by adding the keys for: Client ID, Discovery URL, and Redirect URI.  Set Client ID to the corresponding value for the Azure account used.  The value for Discovery URL can be left at the default value.  The value for Redirect URI should be set to `https://127.0.0.1/xcreds` (the current value configured for this in the Azure account for testing).

After adding keys and values to the profile, press Command-s to save, then Command-e to export.  Choose a Finder location and confirm the file name used before clicking Save.  Before applying the profile, go to macOS settings > Profiles.  Remove any other profiles added for XCreds other than the license file.  Then go back to the new profile in Finder and double click the file.  Then go back to macOS settings and click on the new profile to install it.  The profile should display the keys and values entered when installing it.  

Test the profile by signing out of macOS and signing back in with Azure user account credentials.  If unable to sign in, first check network access, then if necessary use the button to switch the login window and sign in with a local user account.  Open Profile Creator again and verify that the profile created was set to have the section for `General 1 Payload` be set to have `Payload Scope` set as `System`.  

Review information for the current build and use Profile Creator to test changing any settings that have been added, removed, or changed.  

## Azure User Account Management

Use [Azure Portal](https://portal.azure.com) User section to manage user accounts for testing.  Use for creating new user accounts, adding users to a group, and to reset passwords as needed for testing corresponding features of XCreds.  

## Version 3.1

See [what's new page](https://twocanoes.com/knowledge-base/whats-new-in-xcreds-3-1/) ([temporary link](https://twocanoes.com/?post_type=epkb_post_type_1&p=13402))

### Keys that will not be tested

1. shouldSetGoogleAccessTypeToOffline
1. idpHostName
1. idpHostNames
1. map_firstname
1. map_lastname
1. map_fullname
1. map_username
1. redirectURI
1. passwordElementID
1. EnableFDE
1. EnableFDERecoveryKey
1. EnableFDERecoveryKeyPath
1. EnableFDERekey
1. shouldShowPreferencesOnStart
1. KeychainReset
1. shouldFindPasswordElement
