**NOTE:** This only applies when your host is configured to useLocalAuthenticatedUser AND enableUserSynchronization.

###Requirements
This method uses cookies so Sitecore and Zimbra Social must be on the same domain.

###How it Works
The SDK has a built in SSO mechanism that uses a shared cookie to identify the last logged in user.  It works by doing a behind the scenes redirect to the Zimbra Social site where the user is silently authenticated against this cookie.

###Configuring in Zimbra Social
Step 1: Log in to Zimbra Social as an administrator and navigate to /controlpanel/membership/Options/SecurityOptions.aspx.

Step 2: Under User Synchronization:
- Enable User Synchronization set to 'Yes'
- Cookie Domain to your domain.  E.g. If your site is mysite.com and Zimbra social is is community.mysite.com, set it to .mysite.com.
-Cookie Name: Set to a value that is equal to the userSynchronizationCookieName in the zimbra.config in Sitecore.

Step 3: Ensure the correct values in the Sitecore zimbra.config are set
- useLocalAuthenticatedUser="true"
- enableLocalUserSynchronization="true"
- userSynchronizationCookieName="[Value from Step 2 Cookie Name]"

###Initiating The Login Process
Since this is tied to the SDK, you will not actually initiate the process until your first API call.  This may or may not be desireable.  If you want to initiate the process you can add a call to do so in your authentication flow.

After your code to successfully log in a user runs but before you return the user to your return url you can add this code:

```c#
var host = Zimbra.Social.RemotingSDK.Sitecore.Api.GetHost("YourHostName")
var new returnUrl = host.InitiateLogin("yourReturnUrl")
//redirect to returnUrl
```

"YourHostName" is the name of the host you are using, if you are using only one the default is "website".  Otherwise refer to your host entries in zimbra.config."yourReturnUrl" is the return url you would have normally redirected to.  You will get back a return url that you can redirect to.

####Logging Out
The same applies to logging out, it does not happen immediately.  The process is the same as logging in but instead you will inject it into your logout logic after a user is logged out:

```c#
var host = Zimbra.Social.RemotingSDK.Sitecore.Api.GetHost("YourHostName")
var returnUrl = host.InitiateLogout("yourReturnUrl")
//redirect to returnUrl
```

**Note:** Because this requires redirection, a login or logout process that is executing asynchronously will not work with this form of SSO unless you can inject this code in a place that would allow for a redirect to happen.
