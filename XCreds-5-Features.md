## Major Features

### Credential Provider 
Autofill with cached cloud password for login

### Enhancements

*  migration changed to include admin user [View](https://github.com/twocanoes/xcreds/commit/7fcc359648de23b1f3791b4039f93cdc04eece3b)
*  Update login window when resolution changes #187 [View](https://github.com/twocanoes/xcreds/commit/1d787bad242af35c9641785980fd1510afb15a90)
*  [Feature Request] AD User Account Creation Name Mapping #172 [View](https://github.com/twocanoes/xcreds/commit/01ce07dcf0fce9f293b6503d487f72ef0f72de83)
*  updated mapping and removed menu bar date [View](https://github.com/twocanoes/xcreds/commit/f2dd672911e16c680079830d907cfe3813b84e89)
*  Enhancement request: Group Membership Zendesk Ticket 69193 #209 [View](https://github.com/twocanoes/xcreds/commit/25bed7fe823cd769306480868aca1b3eb419fdc1)
*  XCreds Login Window Overlay Wallpaper not caching? #247 [View](https://github.com/twocanoes/xcreds/commit/a566de45b7bed7107f709b302bbf51759eacc538)
*  added build file instructions [View](https://github.com/twocanoes/xcreds/commit/c0910425056906c6c45c5b547247b03d0abe7116)
*  Enhancement Request "Mechanism to force xCreds to reevaluate Login Window Background Image" #227 [View](https://github.com/twocanoes/xcreds/commit/ad1b403b4deb2d8e0cb52a1e5fc4c595e2897744)
*  Add LocalFallback to manifest #229 [View](https://github.com/twocanoes/xcreds/commit/390e36a0993d2c51f38dabc223b926b4ecc99037)
*  Customize menu bar app icon #189 [View](https://github.com/twocanoes/xcreds/commit/7f8ee246d25d714671bcbba1556d11e1ea535a4e)
*  improved login animation [View](https://github.com/twocanoes/xcreds/commit/77bd03ce4c06b45add40f421c0ba18f8ddb8770a)
*  Feature Request: HideExpiration key #198 [View](https://github.com/twocanoes/xcreds/commit/94be9ce97b9348230bfbecddfdcbe664a09a24f1)
*  Allow user to use full name to sign in at XCreds username/password screen #178 [View](https://github.com/twocanoes/xcreds/commit/1f66e9cba9ef73d5fbf566a7a4ae1c435c4b2091)
*  "Change Password" menuitem is now greyed out #239 [View](https://github.com/twocanoes/xcreds/commit/8252c5f9505ea187207a36e1f445e39bdb0a0964)
*  implemented Feature Request - Change the wording of the password change pop-up #202 [View](https://github.com/twocanoes/xcreds/commit/c5e672199726bf5331f39d88d61e290e17c5c759)
*  System Info on XCreds Login Window #154 [View](https://github.com/twocanoes/xcreds/commit/af63d9f32f4f19bd37d2887de38c57ca6cc16b33)
*  added option for system info button title #154 [View](https://github.com/twocanoes/xcreds/commit/f04ee39d4c813b0cbbafe817b96fc7d4564ac09a)
*  Allow override of killall loginwindow in xcreds postinstall script #181 [View](https://github.com/twocanoes/xcreds/commit/3a0057a18f3c3ab77de180c30d8b059565f087aa)
*  added new preference to manage more buttons on login screen: shouldShowShutdownButton, shouldShowRestartButton, shouldShowSystemInfoButton. Feature Request - Add key to disable showing shutdown and/or restart on login overlay #203 [View](https://github.com/twocanoes/xcreds/commit/7304170591be5e9848dcd4d496c1bd54ab5f07cf)
*  Feature Request: EnforceSignIn #199 [View](https://github.com/twocanoes/xcreds/commit/7ef5ac3262fe9b2a905077cd96895ed47a68c033)
*  [Feature Request] Add option to customize the Refresh Banner text #176 [View](https://github.com/twocanoes/xcreds/commit/baab351ec2de975b2c4f9942941d5c173ecfde4e)
*  AD attributes #166 [View](https://github.com/twocanoes/xcreds/commit/c2fa08ed471fdcd16563e835dfb1ffb160732569)
*  [Feature Request] AD User Account Creation Name Mapping #172 [View](https://github.com/twocanoes/xcreds/commit/46415fde1ece8c3eb308fd7f30a8b917d6129997)
*  [Feature Request] Customize the XCReds app's native login dialog box #179 [View](https://github.com/twocanoes/xcreds/commit/77561251ef95717253ca8bafe7cc5fe6cfab921b)
*  Map UID #186 [View](https://github.com/twocanoes/xcreds/commit/1f107437dc5447f97112780c898ceace221a78f5)
*  Setting HomeMountEnabled to false removes the home folder from the XCreds menuitems #213 [View](https://github.com/twocanoes/xcreds/commit/8e2afaf513e2453ae0b03e4581a26ba22207ed70)
*  Enhancement request: Group Membership Zendesk Ticket 69193 #209 [View](https://github.com/twocanoes/xcreds/commit/a611f2e23ff3c4af44d03b8ee1f642a207c03c01)
*  Custom Mac login window key combo #206 [View](https://github.com/twocanoes/xcreds/commit/b148e494644ea9c7266a3ffac18d4bc966a945fb)
*  [Feature Request] Add a Password Expire date or Days for OIDC users and more #165. To test, set map_password_expiry to a claim in Azure (like street address) with a value in seconds from token issue (like 300 seconds) and verify that menu shows the correct date [View](https://github.com/twocanoes/xcreds/commit/5983f9320c4e792f40ba06b43276847013d2a1c7)


### Bug Fixes
*  allowLoginIfMemberOfGroup causes screen rendering issue after blocking sign in #233 [View](https://github.com/twocanoes/xcreds/commit/ea51cd295018d3b2c777914106567b0560f61afe)
*  Local login window dims and gets stuck after failed login attempt #242 [View](https://github.com/twocanoes/xcreds/commit/2863934334eeb86af7ef28359d0d1c91494c6de3)
*  Issue with HomeMountEnabled #236 [View](https://github.com/twocanoes/xcreds/commit/e98fab1e44f012f6806d42d718d1d89106a7c9f9)
*  fixed HideExpiration in manifest [View](https://github.com/twocanoes/xcreds/commit/a59caeb19edabfbfa4942036363bb016af218522)
*  Menubar sign in does not follow shouldUseROPGForMenuLogin #184 [View](https://github.com/twocanoes/xcreds/commit/fc111b579ec9a64b5dafdc1a3bb8ef9b6a48df92)
* Expected AD field values not shown in XCreds log #237 [View](https://github.com/twocanoes/xcreds/commit/498d0f563a1d9d7cfd9991994152b3f3faa04cf6)
* fixed fixed size image [View](https://github.com/twocanoes/xcreds/commit/f1a2e7217811677734ad94c9cf692fb10a262fe2)
*  fixed issue with google redirect [View](https://github.com/twocanoes/xcreds/commit/e2daed192268a7e41a68b1c65e40526d37647bff)
* fixed issue with google redirect
*  fixed Fix manifest title for ROPG pref #183 [View](https://github.com/twocanoes/xcreds/commit/86ac4201a1b282166c5a94a222d5cf3e2307d7c6)
*  Hang at login after password reset #223 [View](https://github.com/twocanoes/xcreds/commit/a4b4d30008346e7aa57e8aea30e7f68c409ccc77)
*  Fix formatting for systemInfoButtonTitle #221 [View](https://github.com/twocanoes/xcreds/commit/dbbb158ac7099010eae570d6190e723c2aca404d)
*  Menubar refresh is delayed when setting shouldPromptForADPasswordChange #195 [View](https://github.com/twocanoes/xcreds/commit/89c81d527962b821213f8346a8f1104d1da9c047)
