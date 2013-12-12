# Diagnostics 2.0
Since the very early versions of FluentSecurity it has had the ability to help you get a good overview of your configuration using the WhatDoIHave method on ISecurityConfiguration. We've also added a [Glimpse](http://getglimpse.com/) plugin that will give you a super awesome overview of your configuration. Here's how it all works.

## WhatDoIHave
`SecurityConfiguration.Current.WhatDoIHave()` will return a string representing the current configuration. You could write the result to a console or choose to print it as HTML. The choice is yours.

## Glimpse tab
FluentSecurity has a plugin/tab for Glimpse, the very popular, firebug-like framework, that lets you debug your server using a browser. The [FluentSecurity.Glimpse NuGet package](http://nuget.org/List/Packages/FluentSecurity.Glimpse) will provide a much more complete overview then the option mentioned above. Moving forward, all energy will go into extending this plugin rather then extending the WhatDoIHave method. The FluentSecurity tab also hooks in to the diagnostics pipeline to help you debug your application. You can read more about the diagnostics pipeline below. **This feature is not intended to be used in production as it might effect the performance of your application.**

**Here's how you get started using the plugin**:

* **Install FluentSecurity.Glimpse** from NuGet in your MVC project
* Compile and run it
* Navigte to glimpse.axd and make sure glimpse is turned on
* Go back to your main paige
* Click the little eye in your bottom right corner
* **Select the FluentSecurity tab** and there you go...

Below is a screenshot of what the Glimpse plugin looks like and show a little bit of what you can expect:
![FluentSecurity Glimpse diagnostics tab](http://www.fluentsecurity.net/Content/Images/FluentSecurity-Glimpse-Diagnostics.png)

## Diagnostics pipeline (SecurityDoctor)
If you need a little bit more control you can hook in to the FluentSecurity diagnostics pipeline. This will give you a stream of ISecurityEvent's that FluentSecurity publishes when, and only if, one or more listeners have been registered. The events contain information about how FluentSecurity was configured and about what happens inside FluentSecurity during runtime. **This feature is not intended to be used in production as it might effect the performance of your application.**

### Event types
There are 3 types of events being published. All of them implement the ISecurityEvent interface that has a CorrelationId property, a Message property and a nullable CompletedInMilliseconds property. All events  contain a message and a correlation id but only a select few contains timing results.

#### ConfigurationEvent
An event that occurs when FluentSecurity is being configured.

#### RuntimeEvent
An event that occurs during runtime execution of FluentSecurity.

#### RuntimePolicyEvent
An event that occurs during runtime execution of policies.

## Registering a listener
There are 2 ways you can hook in to the pipeline. The first is by simply passing an action to the Register method of SecurityDoctor.

	SecurityDoctor.Register(e =>
	{
		if (e is RuntimePolicyEvent)
		{
			// Do something with the event here
		}
	});

In the action you can choose what type of events you are interested in by checking the type of the event (see the section on event types). FluentSecurity will catch any exceptions thrown in the action but you should not abuse this feature as it will slow down your application.

### ISecurityEventListener
The second way you can hook in to the pipeline is by implementing the ISecurityEventListener interface.

	public class FluentSecurityGlimpseEventListener : ISecurityEventListener
	{
		public void Handle(ISecurityEvent securityEvent)
		{
			// Do something with the event here
		}
	}

If you choose this option, you are in charge of making sure your listeners do not produce any exceptions or slow down the application. You can choose to register the listener manually using `SecurityDoctor.Register(new FluentSecurityGlimpseEventListener());` or let FluentSecurity scan the application base directory for classes implementing the ISecurityEventListener interface using `SecurityDoctor.ScanForEventListeners();`.

### Disable/configure scanning of ISecurityEventListener's
FluentSecurity will by default scan for ISecurityEventListener's when calling `SecurityConfigurator.Configure(...)`. This behavior can be disabled or changed in your application and tests using one of the two following options.

**1) Disable scanning for ISecurityEventListener during config**   
If you haven't registered any event listeners for diagnostics purposes and you are not using the Glimpse package for FluentSecurity you can safely disable event listener scanning.
This is done by including the following line before your call to `SecurityConfigurator.Configure(...)`:

    SecurityDoctor.Current.ScanForEventListenersOnConfigure = false;

**2) Override the assembly scanner options**   
Before your call to `SecurityConfigurator.Configure(...)`, you can build up the assembly scanner used when scanning for event listeners. This could look something like this:

```
SecurityDoctor.Current.EventListenerScannerSetup = scan =>
{
	scan.ExcludeAssembly(file => Path.GetFileName(file).Equals("some_dll_toignore.dll"));
	scan.AssembliesFromApplicationBaseDirectory();
};
```

## Gotcha's
- If you are interested in listening for ConfigurationEvent's you need to make sure your event listener is registered before you call SecurityConfigurator.Configure.