# Testing - Verifying your configuration
Having a security configuration is not of much use unless you can verify that it is correct. That is what FluentSecurity's  test helpers are for. It enables you to **testdrive your applicaiton** like you would with any other part of your system. It can be used with any of the major testing frameworks (like **NUnit**, **MbUnit**, **xUnit.net** and **MS Test**). **"FluentSecurity.TestHelper"** is available as a separate nuget package.

## Getting started
Start by installing FluentSecurity.TestHelper in your test project. Make sure you have reference your favourite unit testing framework. Next you'll want to add a test fixture of some kind that can hold your expectations.

Before you can get to the current configuration you need to **make sure you have configured Fluent Security**. When that is out the way we can now get to the current configuration using **SecurityConfiguration.Current**.

Next we use the **Verify(expectations => {})** extensions method placing our expectations in the nested closure. Here's a short snippet of what that could look like: