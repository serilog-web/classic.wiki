You may have noticed that exceptions thrown in WebApi do not result in a log at Error level. This is because WebApi's exceptions are not propagated by default to the HttpContext.Current.Errors

This can be fixed by the registering the following handler in your `Global.asax.cs`:

    protected void Application_Start()
    {
        // other registrations...
        GlobalConfiguration.Configure(SerilogWeb.Classic.WebApiExceptionLogger.Register);
    }

and adding the following

```
using System;
using System.Threading;
using System.Threading.Tasks;
using System.Web;
using System.Web.Http;
using System.Web.Http.ExceptionHandling;

namespace SerilogWeb.Classic
{
    /// <summary>
    /// Add the following line in Global.asax.cs
    /// to log WebApi faults
    /// <code>
    /// protected void Application_Start()
    ///   {
    ///       GlobalConfiguration.Configure(SerilogWeb.Classic.WebApiExceptionLogger.Register);
    ///   }
    /// </code>
    /// </summary>
    public class WebApiExceptionLogger : IExceptionLogger
    {

        /// <summary>
        /// 
        /// </summary>
        public static Action<HttpConfiguration> Register
            => c => c.Services.Add(typeof (IExceptionLogger),
                new WebApiExceptionLogger());

        /// <summary>
        /// 
        /// </summary>
        /// <param name="context"></param>
        /// <param name="cancellationToken"></param>
        /// <returns></returns>
        public Task LogAsync(ExceptionLoggerContext context, CancellationToken cancellationToken)
        {
            HttpContext.Current.AddError(context.Exception);
            
            return Task.FromResult(0);
        }
    }
}
```
