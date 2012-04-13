# SecurityContext
*(This feature will be introduced in v.2.0)*

When a policy is enforced it is passed an instance of ISecurityContext. ISecurityContext contains information about the current state of things. Is the user authenticated? What are the roles of the current user? As of version 2.0, ISecurityContext also contains a Data property. The Data property is an ExpandoObject allowing you to add custom data that you can get to from your policies. By default it contains the RouteValueDictionary for the current request (context.Data.RouteValues). 