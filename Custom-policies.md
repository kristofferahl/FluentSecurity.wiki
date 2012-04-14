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
`configuration.For<SomeController>().AddPolicy(new MyCustomPolicy());`

### Using AddPolicy\<Policy\>()
`configuration.For<SomeController>().AddPolicy<MyCustomPolicy>();`

# Dependency injection for policies
TODO: Add documentation

## Gotcha's
In the standard scenario you can expect a single call per HTTP request. *If your policies do any type of heavy lifting (like calling a database) you should look into [using the caching mechanism](Caching) provided by FluentSecurity.*