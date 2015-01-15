Be sure to start with the [Installation and Configuration Guide](https://github.com/Zimbra/Social-Sitecore-SDK/wiki/Installation-and-Configuration)

The SDK relies heavily on [dynamic](http://msdn.microsoft.com/en-us/library/dd264736.aspx) objects.  Basically dynamic objects are objects that bypass normal type checking and are assumed to support any operation.  This allows us to create a facade around our in-process API types remotely without actually having to create strongly typed versions of those entities.  So when you get a blog post for example, you can interact it with it like it was a strongly typed blog post even though its not.  It also means as we add properties to the entities on the Zimbra Social side, they are available without any change remotely.  The downside is you do not get intellisense as you would with a strongly typed object.

###First Things First: Creating and Getting a Host
The host, in the SDK is type SitecoreHost is the primary point of interaction in the SDK.  It is responsible for all the work going on behind the scenes and it is through it you will interact with the Remoting API.

First all hosts must have an entry in the zimbra.config file in Sitecore:
```xml
 <host name="website" id="a97afd68520f42f925619623aa2dbf21"  /> 
```

The id is used internally, you will mostly be using the name.  If you request a host not defined here an exception will be thrown.  The name is only relevant to you and your use case.  In the scenario above it matches a Site in Sitecore that way you could retrieve it using the current site if needed.

There are 2 ways to create and register a host, directly or on the first request.
####Loading The Host
The preferred way of loading a host is directly which should be done early in the process, such as on application start or an equivalent.  It is done by instantiating and registering the host.

```c#
Zimbra.Social.RemotingSDK.Sitecore.Api.Register(new SitecoreHost("website"));
```
####Getting the Host
You can force the framework to load a host that has not yet been loaded the first time you request it:

```c#
var host = Zimbra.Social.RemotingSDK.Sitecore.Api.GetHost("website",true)
```

The **'true'** parameter tells the get process to look and load if it doesn't exist.  It is optional and is **false** by default
