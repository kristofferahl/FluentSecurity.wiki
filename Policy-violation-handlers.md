# Policy violation handlers
When a policy is violated, Fluent Security will throw a PolicyViolationException. The PolicyViolationException will have a Message as well as the type (PolicyType) of the policy that was violated . You can catch the exception in your application and deal with it any way you want. While this will get you started securing your controllers this is probably not what you want do in the long run. Instead you want to create and register an IPolicyViolationHandler for your policy.

## Creating a policy violation handler
Create a class and implement the IPolicyViolationHandler interface. There's really not much you have to do. The only requirement is that you return an ActionResult of some kind. Any class inheriting from ActionResult can be returned so HttpUnauthorizedResult, JsonResult, RedirectResult and ViewResult will all work. More about ActionResult's can be found here: http://msdn.microsoft.com/en-us/library/system.web.mvc.actionresult.aspx

### Example policy violation handler
	public class LocalOnlyPolicyViolationHandler : IPolicyViolationHandler
	{
		public ActionResult Handle(PolicyViolationException exception)
		{
			return new HttpUnauthorizedResult(exception.Message);
		}
	}