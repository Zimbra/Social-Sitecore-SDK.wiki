Be sure to start with the [Installation and Configuration Guide](https://github.com/Zimbra/Social-Sitecore-SDK/wiki/Installation-and-Configuration)

The SDK relies heavily on [dynamic](http://msdn.microsoft.com/en-us/library/dd264736.aspx) objects.  Basically dynamic objects are objects that bypass normal type checking and are assumed to support any operation.  This allows us to create a facade around our in-process API types remotely without actually having to create strongly typed versions of those entities.  So when you get a blog post for example, you can interact it with it like it was a strongly typed blog post even though its not.  It also means as we add properties to the entities on the Zimbra Social side, they are available without any change remotely.  The downside is you do not get intellisense as you would with a strongly typed object.  This SDK also still allows you to interact with REST XML and or JSON responses if you wish.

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
>###NOTICE:  The following information is no longer accurate and will be updated soon

###Making API Calls

When you are excuting against the API, you are actually remotely executing the widget API, so you should refer to the widget API documentation in the Zimbra Social developer documentation for a reference.

Every API call begins with getting a host:
```c#
var host = Zimbra.Social.RemotingSDK.Sitecore.Api.GetHost("website")
```


####Executing Remote Methods
To execute a remote method you use the *Host.ExecuteMethod(string api,string method,params[] object arguments)* member.

So lets break it down.   Remember this is executing the [widget API](http://community.zimbra.com/developers/w/developer85/45496.widget-api-documentation) remotely so you need to be somewhat familiar with how that worked.  Widget APIs were identified by a name becasue it was how a widget knew what class to invoke.  The same name applies here.

Example: $core_v2_Blog.Get(guid applicationId)

In that case the name of the API is "core_v2_Blog" and the method name is "Get".  This would encompass the first 2 arguments.  Since the method accepts a Guid as an argument, that would be the third parameter.
```c#
var host = Zimbra.Social.RemotingSDK.Sitecore.Api.GetHost("website");
dynamic blog = host.ExecuteMethod("core_v2_blog","Get",Guid.Parse("aaa24f61-2ed9-4627-8708-85d6b0429bc0"));
```

Now lets assume that *core_v2_blog.Get()* accepted 2 arguments.  So for example sake lets say:

$core_v2_blog.Get(guid applicationId,int somethingElse)

IN this case becasue the third argument is *params[] object*, you add it like a fourth argument. The only thing that is important is that the are in the same order the method accepts them.  
```c#
var host = Zimbra.Social.RemotingSDK.Sitecore.Api.GetHost("website");
dynamic blog = host.ExecuteMethod("core_v2_blog","Get",Guid.Parse("aaa24f61-2ed9-4627-8708-85d6b0429bc0"),1234);
```
####Options Parameters
The way the API handles optional arguments to pass in an "Options" argument.  An example is the core_v2_groups.List(Dictionary options).  So while the options in essence many parameters, it is collapsed into a dictionary.  To make these calls you simply create a Dictionary type object as the argument.  You add the options you want from the options to the dictionary.
```c#
var host = Zimbra.Social.RemotingSDK.Sitecore.Api.GetHost("website");
Hashtable options = new HashTable();
options.Add("PageSize",20);
dynamic blog = host.ExecuteMethod("core_v2_group","List",options);
```

####Executing Remote Properties
Properties are the easiest calls becasue they contain no arguments.  To execute a remote property you use the *Host.GetProperty(string api,string propertyName)* member.
```c#
var host = Zimbra.Social.RemotingSDK.Sitecore.Api.GetHost("website");
dynamic user = host.GetProperty("core_v2_user","Accessing");
```
