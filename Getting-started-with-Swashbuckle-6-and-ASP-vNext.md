At a minimum, you'll need the following to get started...

**Within project.json (note this is just a picture of mine, the three Swashbuckle lines are definitely required):**

          "dependencies": {
            "Microsoft.AspNet.IISPlatformHandler": "1.0.0-rc1-final",
            "Microsoft.AspNet.Mvc": "6.0.0-rc1-final",
            "Microsoft.AspNet.Server.Kestrel": "1.0.0-rc1-final",
            "Microsoft.AspNet.StaticFiles": "1.0.0-rc1-final",
            "Microsoft.Extensions.Configuration.FileProviderExtensions": "1.0.0-rc1-final",
            "Microsoft.Extensions.Configuration.Json": "1.0.0-rc1-final",
            "Microsoft.Extensions.Logging": "1.0.0-rc1-final",
            "Microsoft.Extensions.Logging.Console": "1.0.0-rc1-final",
            "Microsoft.Extensions.Logging.Debug": "1.0.0-rc1-final",
            "Swashbuckle": "6.0.0-rc1-final",
            "Swashbuckle.SwaggerGen": "6.0.0-rc1-final",
            "Swashbuckle.SwaggerUi": "6.0.0-rc1-final"
          },

**Within Startup.cs:**

In _public void ConfigureServices(IServiceCollection services)_:

    services.AddSwaggerGen();

In _public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)_:

     app.UseSwaggerUi();
     app.UseSwaggerGen();
