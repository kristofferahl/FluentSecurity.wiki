# Caching
*(This feature will be introduced in v.2.0)*

## Warning, advanced feature ahead
Caching is always dangerous water and it is really easy to get bitten by it. Make sure caching is something that you really need before you dip your toes in the water! Below is a checklist that can help you determine if you should take a swim or not.

**This feature is for you if you...**

1. ... are using custom policies that call external services (databases, web services etc.)
2. ... are doing database calls to check if a user is authenticed
3. ... are doing database calls to get the roles of a user
4. ... are using Fluent Security to hide content in your views (navigation links, sections of content etc.)
5. **... really know what you are doing!**

## How it works
The first time a policy is enforced it will produce a PolicyResult indicating failure or success. Using the new caching feature you can choose to cache that result for future use. To enable this you need to create a cache strategy (see the Configuration section for examples). FluentSecurity supports 3 cache lifecycles (DoNotCache, PerHttpRequest, PerHttpSession).

## Configuration
There are 3 ways of applying a cache strategy for a policy type. The 3 syntaxes below will give you the same result.

**Chainging on policy extension methods**
```C#
configuration.For<TController>().DenyAnonymousAccess().CachePerHttpRequest()
```

**Chainging on AddPolicy\<T\>()**
```C#
configuration.For<TController>().AddPolicy<TPolicy>().CachePerHttpRequest()
```

**Setting the cache strategy for a policy**
```C#
configuration.For<TController>().Cache<TPolicy>(Cache.PerHttpRequest)
```

## Cache lifecycles

### DoNotCache *(default)*
This is an easy one. When used, results will not be cached for that policy type.

### PerHttpRequest
When used, the policy result of a policy will be cached for the duration of the current **HTTP request**. When a new HTTP request is made the policy will be executed once again.

### PerHttpSession
When used, the policy result of a policy will be cached for the duration of the current **HTTP session**. When a new HTTP session starts the policy will be executed once again.

## Cache levels
You can optionally set the cache level to control at what level a result is cached. The cache level is used when FluentSecurity creates the cache key that is used to cache the result (read more about Cache keys in the section below). FluentSecurity supports 3 cache levels (ControllerAction, Controller and Policy)

### ControllerAction
```C#
configuration.For<TController>().DenyAnonymousAccess().CachePerHttpRequest(By.ControllerAction)
```
When used, the policy result of a policy will be cached using the controller, action and policy as the key.

Cache key format: ```PolicyResult_ControllerName_ActionName_PolicyName```

### Controller
```C#
configuration.For<TController>().DenyAnonymousAccess().CachePerHttpRequest(By.Controller)
```
When used, the policy result of a policy will be cached using the controller and policy as the key.

Cache key format: ```PolicyResult_ControllerName_*_PolicyName```

### Policy

```C#
configuration.For<TController>().DenyAnonymousAccess().CachePerHttpRequest(By.Policy)
```
When used, the policy result of a policy will be cached using the policy as the key.

Cache key format: ```PolicyResult_*_*_PolicyName```

## Cache keys
Cache keys are generated based on the following parameters:
* Controller name (including namespace)
* Action name
* Policy name (including namespace)
* Cache key providers (see below section)

The parameters that is used to create a cache key is controlled by the cache level (see Cache levels).

**Cache keys are unique / lifecycle.** This means that the same cache key can exist in all of them at the same time. It gives you full control over the lifecycle of a PolicyResult and how hard or loose you want to be with sharing that result with other controller actions.

## Cache key providers - Vary by parameter
If you have policy that you want to cache the result of but you need the result to vary by some parameter you can do this by implementing the ```ICacheKeyProvider``` interface found in the Caching namespace. ICacheKeyProvider has a single method named Get that returns a string. The string can be whatever you want but should represent the unique combination of the parameters your policy is working with.

## Defaults
It is possible to change the **default cache lifecycle** from **DoNotCache** to one of the other options (see "Cache lifecycles"). This is useful when you find yourself setting roughly the same cache lifecycle for all policies. This way you only need to specify the deviations from that default.

**Here's how you change the default cache lifecycle**
```C#
configuration.Advanced.SetDefaultResultsCacheLifecycle(Cache.PerHttpRequest);
```