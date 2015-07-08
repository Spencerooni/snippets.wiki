#asp.net mvc - time requests

## TimerModule.cs

    using System.Diagnostics;
    using System.Web;
    using log4net;

    public class TimerModule : IHttpModule
    {
        private const string StopwatchKey = "StopwatchKey";
        private static ILog logger = LogManager.GetLogger(typeof(TimerModule));

        public void Init(HttpApplication application)
        {
            application.BeginRequest += (source, e) =>
            {
                application.Context.Items[StopwatchKey] = Stopwatch.StartNew();
            };

            application.EndRequest += (source, e) =>
            {
                var stopwatch = (Stopwatch)application.Context.Items[StopwatchKey];
                stopwatch.Stop();

                logger.DebugFormat(
                    "uri: [{0}] - http response code: [{1}] - elapsed time: [{2} ms] - identity: [{3}]",
                    application.Context.Request.RawUrl,
                    application.Context.Response.StatusCode,
                    stopwatch.ElapsedMilliseconds,
                    application.User.Identity.IsAuthenticated ? application.User.Identity.Name : string.Empty);
            };
        }

        public void Dispose()
        {
        }
    }

## web.config
    <system.webServer>
        <modules>
            <add name="TimerModule" type="TimerModule" />
        </modules>
    </system.webServer>