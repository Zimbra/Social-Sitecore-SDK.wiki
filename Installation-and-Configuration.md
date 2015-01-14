## Base Installation into Sitecore
These steps assume you have successfully installed both Sitecore site and a Zimbra Social site.

Step 1: **Clone** the Repository.

Step 2: **Build** the SDK.  To compile the SDK you will need to obtain some dlls from your installation of Sitecore and add them to the /lib folder.  We recommend *Sitecore 7.5+*.
- Sitecore.Client.dll
- Sitecore.Kernel.dll

Step 3: **Copy** files to Sitecore
- *.dll -> Sitecore's Website/bin folder.  Be sure that you used the same Sitecore dlls when you built the SDK as the site you are deploying to.
- [SDK Root]/src/Web/App_Config/zimbra.config -> [Sitecore Web]/App_Config/Include. **NOTE:** You will want to backup this file and merge it if you had a previous installation

Step 4: **Modify** the zimbra.config file as needed