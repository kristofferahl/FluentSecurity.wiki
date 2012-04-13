# SecurityContext
*(This feature will be introduced in v.2.0)*

When a policy is enforced it is passed an instance of ISecurityContext. ISecurityContext contains information about the current state of things. Such as "Is the user authenticated?" and "What are the roles of the current user?".

## Adding custom data to ISecurityContext
As of version 2.0, ISecurityContext contains a Data property. The Data property is an [ExpandoObject](http://msdn.microsoft.com/en-us/library/system.dynamic.expandoobject.aspx) that allows you to add custom data to it.You can then get to it from within a policy when it is enforced.

**By default the Data property contains the RouteValueDictionary for the current request (x.Data.RouteValues)**. This allows you to write policies that use route data to determine if a policy is met or not.