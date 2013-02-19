*(Some of the features described in this document are part of FluentSecurity v.2.0 and are only available as pre-release nuget packages)*

# Diagnostics
Since the very early versions of Fluent Security it has had the ability to help you get a good overview of your configuration using the WhatDoIHave method on ISecurityConfiguration. We've also added a [Glimpse](http://getglimpse.com/) plugin that will give you a super awesome overview of your configuration. Here's how it all works.

## WhatDoIHave
`SecurityConfiguration.Current.WhatDoIHave()` will return a string representing the current configuration. You could write the result to a console or choose to print it as HTML. The choice is yours.

## Glimpse tab
Fluent Security has a plugin/tab for Glimpse, the very popular, firebug-like framework, that lets you debug your server using a browser. The [FluentSecurity.Glimpse NuGet package](http://nuget.org/List/Packages/FluentSecurity.Glimpse) will provide a much more complete overview then the option mentioned above. Moving forward, all energy will go into extending this plugin rather then extending the WhatDoIHave method.

**Here's how you get started using the plugin**:

* **Install FluentSecurity.Glimpse** from NuGet in your MVC project
* Compile and run it
* Navigte to glimpse.axd and make sure glimpse is turned on
* Go back to your main paige
* Click the little eye in your bottom right corner
* **Select the Fluent Security tab** and there you go...

Below is a screenshot of what the Glimpse plugin looks like and show a little bit of what you can expect:
![FluentSecurity Glimpse diagnostics tab](http://www.fluentsecurity.net/Content/Images/FluentSecurity-Glimpse-Diagnostics.png)

## Diagnostics pipeline
If you need a little bit more control you can hook in to the FluentSecurity diagnostics pipeline. This will give you a stream of ISecurityEvent's that FluentSecurity publishes when, and only if, one or more listeners have been registered.

### Event types
There are 3 types of events being published. All of them implement the ISecurityEvent interface that has a CorrelationId property, a Message property and a nullable CompletedInMilliseconds property. All events will have contain a message and a correlation id but only a select few contains timing results.

#### ConfigurationEvent

#### RuntimeEvent

#### RuntimePolicyEvent