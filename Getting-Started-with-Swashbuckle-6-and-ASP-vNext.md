At a minimum, you'll need the following to get started...

Within project.json:

          "dependencies": {
            "Microsoft.ApplicationInsights.AspNet": "1.0.0-rc1-update2",
            "Microsoft.AspNet.IISPlatformHandler": "1.0.0-rc1-final",
            "Microsoft.AspNet.Mvc": "6.0.0-rc1-final",
            "Microsoft.AspNet.Server.Kestrel": "1.0.0-rc1-final",
            "Microsoft.AspNet.StaticFiles": "1.0.0-rc1-final",
            "Microsoft.Extensions.Configuration.FileProviderExtensions": "1.0.0-rc1-final",
            "Microsoft.Extensions.Configuration.Json": "1.0.0-rc1-final",
            "Microsoft.Extensions.Logging": "1.0.0-rc1-final",
            "Microsoft.Extensions.Logging.Console": "1.0.0-rc1-final",
            "Microsoft.Extensions.Logging.Debug": "1.0.0-rc1-final",
            "SDSForumDataAccess5": "1.0.0-*",
            "Swashbuckle": "6.0.0-rc1-final",
            "Swashbuckle.SwaggerGen": "6.0.0-rc1-final",
            "Swashbuckle.SwaggerUi": "6.0.0-rc1-final"
          },

Within Startup.cs:

In public void ConfigureServices(IServiceCollection services):

    **services.AddSwaggerGen();**

In public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)

**     app.UseSwaggerUi();**
     **app.UseSwaggerGen();**
