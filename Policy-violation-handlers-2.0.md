# Policy violation handlers 2.0
*(Some of the features described in this document will be introduced in v.2.0)*

When a policy is violated, FluentSecurity will by default throw a *PolicyViolationException*. The PolicyViolationException contains a message, the type of policy that was violated as well as the PolicyResult returned by the policy. While it is possible to catch the exception in your application and deal with it any way you want, there are better ways to handle policy violations. By creating handlers (**IPolicyViolationHandler**) you get the benefit of handling violations in small, focused classes that can easily be tested. **You can have as many violation handlers as you want to or use a single handler for all violations**. All you need to do is to create them and let FluentSecurity know how you want violations to be handled. You do this using conventions (see "Conventions" section below).

## Built in policy violation handlers
* ExceptionPolicyViolationHandler - Throws a PolicyViolationException (Default).
* HttpUnauthorizedPolicyViolationHandler - Returns a standard HttpUnauthorizedResult (401 status code).

## Creating a policy violation handler
Create a class and implement the **IPolicyViolationHandler** interface. There's really not much you have to do. The only requirement is that you return an ActionResult of some kind. Any class inheriting from ActionResult can be returned. So HttpUnauthorizedResult, JsonResult, RedirectResult and ViewResult will all work! More about ActionResult's can be found here: http://msdn.microsoft.com/en-us/library/system.web.mvc.actionresult.aspx

### Example policy violation handler
```csharp
public class LocalOnlyPolicyViolationHandler : IPolicyViolationHandler
{
	public ActionResult Handle(PolicyViolationException exception)
	{
		return new HttpUnauthorizedResult(exception.Message);
	}
}
```

## Conventions - How violation handlers are selected
FluentSecurity uses conventions to select the appropriate violation handler when a policy violation occurs. It will loop through the applied conventions (*IPolicyViolationHandlerConvention*) returning the first ActionResult returned by a convetion. So if a convention returns null FluentSecurity moves on to the next convention. **By default the following two conventions are applied to all configurations**:

1. FindByPolicyNameConvention
2. FindDefaultPolicyViolationHandlerByNameConvention

### FindByPolicyNameConvention
This conventions inspects the name of policy violation handlers and tries to match it to the type name of the policy that was violated. To use this convention you name your handler according to this format: **\<PolicyName\>ViolationHandler.**

So if you want to create a handler for your "*LocalOnlyPolicy*" the name of the handler must be "*LocalOnlyPolicyViolationHandler*". If you want a handler for the "*DenyAnonymousAccessPolicy*" you must name it "*DenyAnonymousAccessPolicyViolationHandler*".

### FindDefaultPolicyViolationHandlerByNameConvention
This conventions inspects the name of policy violation handlers and tries to find a handler named "*DefaultPolicyViolationHandler*".

## Specifying a default violation handler
You can specify a default policy violation handler like this:

```C#
configuration.DefaultPolicyViolationHandlerIs<MyDefaultPolicyViolationHandler>();
```

This option will add a "*DefaultPolicyViolationHandlerIsOfTypeConvention*" and requires that the handler is registered in your IoC-container. If you are not using a container you can use this feature by also letting FluentSecurity know how to construct the handler.

```C#
configuration.DefaultPolicyViolationHandlerIs(() => new MyDefaultPolicyViolationHandler());
```

Using this syntax adds a "*DefaultPolicyViolationHandlerIsInstanceConvention*" to the configuration.

**Note that specifying a default policy violation handler will replace any conflicting conventions related to default policy violation handlers** (DefaultPolicyViolationHandlerIsInstanceConvention, DefaultPolicyViolationHandlerIsOfTypeConvention, FindDefaultPolicyViolationHandlerByNameConvention).

## Overriding conventions
The default conventions as described earlier are there to help you get started, but FluentSecurity allows you to define your own set of conventions for how violation handlers are selected.

```C#
configuration.Advanced.Violations(violations =>
{
	violations.Of<DenyAnonymousAccessPolicy>().IsHandledBy<DenyAnonymousAccessPolicyViolationHandler>();
	violations.Of<AdministratorsOnlyPolicy>().IsHandledBy(() => new AdministratorPolicyViolationHandler());
});
```

In the example above we specify that violations of a *DenyAnonymousAccessPolicy* is handled by *DenyAnonymousAccessPolicyViolationHandler*. We also specify that violations of our custom policy *AdministratorsOnlyPolicy* is handled by an instance of *AdministratorPolicyViolationHandler*.

In the following example we are using ```violations.Of(predicate)``` to specify a handler that should be used when the predicate is matched. This can be useful if you want to use the same handler for more multiple policy types.

```C#
configuration.Advanced.Violations(violations =>
{
	violations.Of(policyResult => policyResult.PolicyType.BaseType == typeof(AdministratorPolicyBase))
		.IsHandledBy<AdministratorPolicyViolationHandler>();
});
```

### IsHandledBy
If you want handlers to be resolved from your IoC-container you should always use the ```IsHandledBy<T>()``` option. If you are not using an IoC-container or your handler has no dependencies, you can just as easily use ```IsHandledBy(() => handlerInstance)```.

### A note about conventions and the order of execution

It is important to remember that FluentSecurity adds all conventions at the beginning of the conventions list. **In essence, the last convention added will be executed first.**

### Custom conventions
By using ```violations.AddConvention(instance)``` you can add your own conventions (IPolicyViolationHandlerConvention) to the mix. FluentSecurity will then use those conventions in the same way as the conventions provided by FluentSecurity. It is also possible to remove conventions using ```violations.RemoveConventions<TConvention>()``` and ```violations.RemoveConventions(predicate)```. If you need direct access to the conventions collection you can get to it using ```configuration.Advanced.Conventions```.

Below is a set of base classes provided by FluentSecurity to help you create your own conventions:

* PolicyViolationHandlerFilterConvention
* PolicyViolationHandlerTypeConvention
* LazyInstancePolicyViolationHandlerConvention
* LazyTypePolicyViolationHandlerConvention

## Registering your policy violation handlers in an IoC-container
To get FluentSecurity to use resolve violation handlers from a container you first need to register them. The following examples use Jeremy Miller's excellent [StructureMap](http://structuremap.net/structuremap/) but you can use any container you want. Here's the steps you need to take:

### 1. Register the violation handlers in your container
Below is an example of registering all violation handlers in the calling assembly using StructureMap.

```C#
public class WebRegistry : Registry
{
	public WebRegistry()
	{
		Scan(scan =>
		{
			scan.TheCallingAssembly();
			scan.AddAllTypesOf<IPolicyViolationHandler>();
		});
	}
}
```

### 2. Register your IoC-container in Fluent Security
You register your IoC-container by telling Fluent Security where to resolve instances from. Again, below is an example using StructureMap:

```C#
configuration.ResolveServicesUsing(type => ObjectFactory.GetAllInstances(type).Cast<object>());
```

That's it! Fluent Security can now resolve violation handlers from your container when a policy violation occurs.
Read more about [using Fluent Security with an IoC container](IoC-container-integration).

## It's not working as expected... What do I do?
If you don't like working with conventions you can create your very own policy violation handler selector by implementing the *IPolicyViolationHandlerSelector* interface and register it in your IoC-container. This will give you full control of what violation handler is selected and used when a violation occurs.

## Accessing ISecurityContext data
The PolicyViolationException that is passed to violation handlers contains a SecurityContext property. The [ISecurityContext object](SecurityContext) has a Data property where you can put data to be consumed in policies and violation handlers. By default it contains a route value dictionary that you can use to redirect the user to a controller action in the specific area where the violation occured. What you put in there and how you consume the data is up to you.

## Gotcha's
* FluentSecurity uses conventions to locate the correct policy violation handler. See "Conventions".
* Don't forget to bootstrap your IoC-container before trying to use it in FluentSecurity.