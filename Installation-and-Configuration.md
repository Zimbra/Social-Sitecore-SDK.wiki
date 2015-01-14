## Base Installation into Sitecore
These steps assume you have successfully installed both Sitecore site and a Zimbra Social site.  If you plan on using the SSO feature they must be on the same domain.

Step 1: **Clone** the Repository.

Step 2: **Build** the SDK.  To compile the SDK you will need to obtain some dlls from your installation of Sitecore and add them to the /lib folder.  We recommend *Sitecore 7.5+*.
- Sitecore.Client.dll
- Sitecore.Kernel.dll

Step 3: **Copy** files to Sitecore
- *.dll -> Sitecore's Website/bin folder.  Be sure that you used the same Sitecore dlls when you built the SDK as the site you are deploying to.
- [SDK Root]/src/Web/App_Config/zimbra.config -> [Sitecore Web]/App_Config/Include. **NOTE:** You will want to backup this file and merge it if you had a previous installation
- [SDK Root]/src/Web/rsw.ashx|oauth.ashx -> [Sitecore Web] root. These can be changed in the zimbra.config if needed.
Step 4: **Create** and OAuth Client in Zimbra Social
You can follow the instructions here:[http://community.zimbra.com/developers/w/developer85/45135.how-to-configure-zimbra-social-for-oauth-client-applications](http://community.zimbra.com/developers/w/developer85/45135.how-to-configure-zimbra-social-for-oauth-client-applications) to learn how to do this. For the SDK specifically you need to make sure to set the following:
- **Client Type**:Confidential
- **Callback Url**: The fully qualified path to the oauth.ashx file in the Sitecore site from step 3.
- **Grant Types**:Authorization code AND Client Credentials
- Make the client a **Trusted Client** which suppresses the request permission window.
- **Record** the client Id and client secret for later use.

Step 5: **Modify** the zimbra.config file as needed

```xml
 <hosts 
		    callbackUrl="~/rsw.ashx"
		    cookieName="evoUser"
		    defaultLanguageKey="en-US" 
		    defaultUsername="Anonymous"  
		    useLocalAuthenticatedUser="true"
		    enableLocalUserSynchronization="true"
                    userSynchronizationCookieName="EvolutionSync"
                    stripLocalUserDomain="false"
		    socialSiteUrl="[Full Url of your Zimbra Social Site( e.g. http://community.mysite.com/)]" 
		    socialMembershipAdministrationUsername="admin" 
		    networkDomain=""  
		    networkPassword="" 
		    networkUsername="" 
		    oauthCallbackHandler="~/oauth.ashx"
		    oauthClientId="[Oauth Client Id From Zimbra Social]"
		    oauthSecret="[Oauth Client From Zimbra Social]">
        
          <host name="website" id="a97afd68520f42f925619623aa2dbf21"  /> 
         
      </hosts>
```
- **callbackUrl**:The relative path to the rsw.ashx file
- **cookieName**: The name of the cookie used to store authenticated user information
- **defaultLanguageKey**: The default language used by the connector
- **defaultUsername**: When no user is authenticated this user is used
- **useLocalAuthenticatedUser**: This means the SDK will check the Sitecore logged in user and use the username email to first create a matching Zimbra social account and then use it for API calls
- **enableLocalUserSynchronization**: - This turns on SSO. It requires that Sitecore and Zimbra Social are on the same domain(sub-domains are ok).  This enables the feature but you still must build an authentication process in Sitecore and then customize Zimbra Social to use your authentication process.
- **userSynchronizationCookieName**: The cookie used to track the user for SSO. It must match the same setting in Zimbra Social [Link Needed]
- **stripLocalUserDomain**: Setting to true will remove the Sitecore domain from the user account before trying to create it in Zimbra Social or match it.
- **socialSiteUrl**: The FQDN of your Zimbra Social site
- **socialMembershipAdministrationUsername**: This is a user in Zimbra Social that can impersonate and create users. It is used when sync'ing Sitecore users.
- **networkDomain**: If your Zimbra social install is behind a windows challenge, this is the domain used to authenticate
- **networkPassword**: If your Zimbra social install is behind a windows challenge, this is the password used to authenticate
- **networkUsername**: If your Zimbra social install is behind a windows challenge, this is the user used to authenticate
- **oauthCallbackHandler**: The realtive path to the oauth.ashx path.
- **oauthClientId**: The client id from the oauth client you previously set up in Zimbra Social
- **oauthSecret**: This is the client secret from the Zimbra social Oauth client setup.

####The Host node
This is the definition for an SDK Remote host.  Generally you only need one and can use the one specified though we recommend altering the Guid id.  You can have multiple and would do so by adding additional host nodes with a unique name and unique guid id.  A scenario where you may want this is if your Sitecore install has multiple sites and you want to use different configuration for each.  a <host /> node inherits all the settings from the <hosts /> node but can be set individually on the host node for a value specific to that host.

##Important Considerations

**You may have to alter the membership node in the Sitecore web.config.**  The SDK attempts to autogenerate users on the Zimbra Social and uses the minPasswordLength property currently to do that if its specified.  In Sitecore if its set it must be set to a value greater than or equal to the setting fro Zimbra social which is generally 6 or more.

**If you use domains in your username, double check the username pattern in Zimbra Social**.  The username regualr expression pattern for Zimbra Social may not like the \ for domain enabled accounts.  You can alter this in the Integrated Forms Authentication Plugin configuration in Zimbra social.

**Admin is not allowed in Zimbra Social By default**.  The SDK cannot create accounts named admin automatically because that username is reserved and banned.  Avoid this user if possible or for development remove it from the Zimbra social banned user names.

**Accounts must be unique and have an email address.** If your users do not have an email address they cannot be sync'd to Zimbra social.  Also if that email is not unique or the username is not unique it will also fail.