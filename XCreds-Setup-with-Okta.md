# XCreds Setup with Okta

okta example mobile config [here](https://twocanoes-app-resources.s3.amazonaws.com/xcreds/okta/XCredsOktaTest.mobileconfig)
1. Select Create App Integration:
![](https://twocanoes-app-resources.s3.amazonaws.com/xcreds/okta/1.png)

2. Select OIDC - OpenID Connect and Web Application:
![](https://twocanoes-app-resources.s3.amazonaws.com/xcreds/okta/2.png)
3. Give the App a name and select Authorization Code and refresh token:
![](https://twocanoes-app-resources.s3.amazonaws.com/xcreds/okta/3.png)
4. Set the Sign-in redirect URI to http://127.0.0.1/xcreds as shown:
![](https://twocanoes-app-resources.s3.amazonaws.com/xcreds/okta/4.png)
5. Skip group assignment:
![](https://twocanoes-app-resources.s3.amazonaws.com/xcreds/okta/5.png)
6. Assign the app to a users who will be logging via Okta with XCreds:
![](https://twocanoes-app-resources.s3.amazonaws.com/xcreds/okta/8.png)
7. Copy the Client Credentials and Client Secret:
![](https://twocanoes-app-resources.s3.amazonaws.com/xcreds/okta/6.png)

8.  In the ProfileCreator, add these settings:
	client id: from config above
	client secret: from above
	Discovery URL: https://\<yourdomain.okta.com\>/.well-known/openid-configuration
	Redirect URI: http://127.0.0.1/xcreds
	Password Element ID: okta-signin-password

![](https://twocanoes-app-resources.s3.amazonaws.com/xcreds/okta/9.png)
