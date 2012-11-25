# Profiles
*(This feature will be introduced in v.2.0)*

As of v.2.0 we have greatly improved support for using FluentSecurity in MVC applications using areas. You no longer need to reference areas from your main application in order to the secure controllers. You can now do this using profiles.

Profiles are simply a way for you to split your configuration in to multiple configurations and have them merged at runtime.

## SecurityProfile
This is the class you inherit from when creating a security profile. It requires you to implement a single method called Configure. In the Configure method you secure controllers and controller actions just like you're used to doing in the nested closure of SecurityConfigurator.Configure.

## Example profile
Below is an example of a profile for securing an Admin area:

```csharp
public class AdminAreaSecurityProfile : SecurityProfile
{
	public override void Configure()
	{
		For<UserAdminController>().RequireRole(UserRole.Administrator)
		For<BlogAdminController>().RequireRole(UserRole.Editor)
	}
}
``` 