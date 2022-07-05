
To use XCreds with Google as the OIDC provider:

1. Makes sure you use build 1276 or later of XCreds.

1. Create a project or select an existing project in the google cloud console.

2. go to API & Services-> Credentials. Add an OAuth CLient ID by clicking Create Credentials->OAuth Client ID

![](https://twocanoes-app-resources.s3.amazonaws.com/xcreds/wiki/google-oidc/1create%20clientid.jpg)

3. Select the Web Application and the following details:

Application Type: Web Application

Name: XCreds

Redirect URL: https://127.0.0.1/xcreds

![](https://twocanoes-app-resources.s3.amazonaws.com/xcreds/wiki/google-oidc/2add%20details.jpg)

4. copy client id and secret

![](https://twocanoes-app-resources.s3.amazonaws.com/xcreds/wiki/google-oidc/3client%20secret.jpg)

5. Create a profile and make sure to change the scope to not include offline access (scopes should be "profile openid" and to include the special shouldSetGoogleAccessTypeToOffline key.

![](https://twocanoes-app-resources.s3.amazonaws.com/xcreds/wiki/google-oidc/4settings.jpg)