# Using Fluent Security with an IoC container
Fluent Security supports dependency injection through an [Inversion of Control](http://martinfowler.com/articles/injection.html) (IoC)-container. By hooking in an IoC-container you get the access to even more useful features in Fluent Security. Some of the features include:

* Use of custom policy violation handlers.
* Overriding the naming convention used when locating policy violation handlers.
* Creating custom diagnostics output.

More features will be added over time, including support for dependency injection into your custom policies.

## Setting up IoC container integration
There's two options for registering your IoC-container with Fluent Security. You can choose to provide an instance that implements the ISecurityServiceLocator interface or simply pass in a `System.Func<Type,IEnumerable<object>>` to *ResolveServicesUsing*.

### Option 1 - Func\<Type,IEnumerable\<object>>
`ResolveServicesUsing(System.Func<Type,IEnumerable<object>> servicesLocator, [System.Func<Type,object> singleServiceLocator = null])`

### Option 2 - ISecurityServiceLocator
`ResolveServicesUsing(ISecurityServiceLocator servicesLocator)`