# Custom policies
*(Some of the features described in this document will be introduced in v.2.0)*

If the [policies shipped with FluentSecurity](Policies) is not enough, you have the option of creating custom policies. This section will show you how to create and apply your own policies.

## Creating a custom policy
You create custom policies by implementing the interface ISecurityPolicy.

### LocalOnlyPolicy example
Here's an example of a policy that could be used to limit access to a controller to local requests.

```C#
public class LocalOnlyPolicy : ISecurityPolicy
{
	public PolicyResult Enforce(ISecurityContext context)
	{
		return HttpContext.Current.Request.IsLocal ?
			PolicyResult.CreateSuccessResult(this) :
			PolicyResult.CreateFailureResult(this, "Access denied!");
	}
}
```

## Adding a custom policy
Once your policy is created there are 2 ways that you can use to add it to the configuration.

### Using AddPolicy(policyInstance)
```
configuration.For<SomeController>().AddPolicy(new MyCustomPolicy());
```
If your policy has no constructor arguments this is probably the most efficient way of adding a custom policy.

### Using AddPolicy\<Policy\>()
```
configuration.For<SomeController>().AddPolicy<MyCustomPolicy>();
```
Instead of adding a specific instance of a policy you add a marker policy for that type. At runtime the policy will be created/resolved and then used to enforce security. If an IoC-container is configured, Fluent Security will ask the container for the policy. If no policy is returned from the container FluentSecurity will try to create it. This requires the policy to have an empty constructor. While it is possible to use this option for policies with no constructor arguments you should know that **there will be a performance hit** as Activator.CreateInstance is used to create the policy.

# Dependency injection for policies
As of version 2.0, FluentSecurity supports resolving policies from an IoC-container. In order to use this feature you need to [set up an IoC-container](IoC-container-integration) and add your policies using AddPolicy\<TPolicy\> (see the previous section).

## Gotcha's
In the standard scenario you can expect a single call per HTTP request. *If your policies do any type of heavy lifting (like calling a database) you should look into [using the caching mechanism](Caching) provided by FluentSecurity.*