*(Some of the features described in this document are part of FluentSecurity v.2.0 and are only available as pre-release nuget packages)*

## AssertAllActionsAreConfigured
The easiest way of making sure you have configured security for all your controller actions is to use the AssertAllActionsAreConfigured method that is part of the ISecurityConfiguration interface. It will scan through all your assemblies and identify the controller action you have yet to configure.

	var securityConfiguration = SecurityConfigurator.Configure(configuration =>
	{
		// Security configuration goes here
	});
	securityConfiguration.AssertAllActionsAreConfigured();

A better option to putting this directly in your code is to have it be part of your test suite. In NUnit it would look something like this:

	Assert.DoesNotThrow(() => configuration.AssertAllActionsAreConfigured());

There is also an overload where you can specify the assemblies you want to verify against.

## FluentSecurity.TestHelper
Having a security configuration is not of much use unless you can verify that it is correct. This is what FluentSecurity's test helpers are for. It enables you to **testdrive your applicaiton** like you would with any other part of your system. It can be used with any of the major testing frameworks (like **NUnit**, **MbUnit**, **xUnit.net** and **MS Test**). **"FluentSecurity.TestHelper"** is available as a separate nuget package.

### Verifying your configuration
Start by installing FluentSecurity.TestHelper in your test project. Make sure you have reference your favourite unit testing framework. Next you'll want to add a test fixture of some kind that can hold your expectations.

Before you can get to the current configuration you need to **make sure you have configured Fluent Security**. When that is out the way we can now get to the current configuration using **SecurityConfiguration.Current**.

Next we use the **Verify(expectations => {})** extensions method placing our expectations in the nested closure. Here's a short snippet of what that could look like using the Arrange, Act, Assert style:

```csharp
// Arrange
Bootstrapper.ConfigureSecurity();

// Act
var results = SecurityConfiguration.Current.Verify(expectations =>
{
	expectations.Expect<HomeController>().Has<IgnorePolicy>();
	expectations.Expect<AccountController>().Has<DenyAuthenticatedAccessPolicy>();
	expectations.Expect<AccountController>(x => x.LogOff())
		.Has<DenyAnonymousAccessPolicy>()
		.DoesNotHave<DenyAuthenticatedAccessPolicy>();
});

// Assert
... Put your assertions here ...
```

The Verify extension returns an IEnumerable<ExpectationResult> with an expectation result for each expectation. To find out if our expectations are met we use the extension method Valid(). The extension method ErrorMessages() will give you a string representation of any expectations that has not been met.

**Using your testing framework of choice you should assert that results.Valid() is true** and provide results.ErrorMessages() as the failure message for that assertion. You can find a full [NUnit example](http://www.fluentsecurity.net/getting-started) in the getting started guide.

### Recommendations
When testing your security configuration **you should be very specific about your configuration expectations**. That way you can with confidence apply your policies using methods like ForAllControllersInAssembly in your configuration without the risk of doing something stupid. So instead of using the `Expect<TController>()` extension **you should in most cases be using the overload that lets you specify a controller action `Expect<TController>(x => x.SomeAction())`**.

## Gotcha's
If you're testing an **ASP.NET MVC 4** application, make sure you have added the appropriate assembly binding redirects to the App.config of your test project or you will get a ```System.TypeLoadException```.

	<runtime>
		<assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
			<dependentAssembly>
				<assemblyIdentity name="System.Web.Mvc" publicKeyToken="31bf3856ad364e35" />
				<bindingRedirect oldVersion="0.0.0.0-4.0.0.0" newVersion="4.0.0.0" />
			</dependentAssembly>
		</assemblyBinding>
	</runtime>