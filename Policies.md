# Policies

Fluent Security provides a small set of policies that should be enough for the basic scenarios.

## Built in policies

### DenyAnonymousAccessPolicy
The user must be authenticated. Requires no specific role.

### DenyAuthenticatedAccessPolicy
The user must be anonymous.

### RequireRolePolicy
The user must be authenticated with one or more of the specified roles.

### RequireAllRolesPolicy _(v. 1.3.0+)_
The user must be authenticated with all of the specified roles.

### IgnorePolicy
All users are allowed.

### DelegatePolicy _(v. 1.3.0+)_
The specified predicate must evaluate to true.

Here's an example of how you could add a DelegatePolicy to SystemMonitorController that only allows local requests.

	configuration.For<SystemMonitorController>().DelegatePolicy("LocalOnlyPolicy",
		context => HttpContext.Current.Request.IsLocal
	);

## Custom policies
If needed, you can create your own policies by implementing the interface ISecurityPolicy. You can then add the policy to your configuration like this:
`configuration.For<SomeController>().AddPolicy(new MyCustomPolicy());`

### LocalOnlyPolicy example
Here's an example of a policy that could be used to limit access to a controller to local requests.

	public class LocalOnlyPolicy : ISecurityPolicy
	{
		public PolicyResult Enforce(ISecurityContext context)
		{
			return HttpContext.Current.Request.IsLocal ?
				PolicyResult.CreateSuccessResult(this) :
				PolicyResult.CreateFailureResult(this, "Access denied!");
		}
	}

## Gotcha's
At this point in time we won't cache policy results, meaning that you should be careful what you put in your policies. It is probably not a good idea to do lots of database calls in here. In the standard scenario you can expect a single call per request. Caching of results will be added in an upcoming release of Fluent Security.