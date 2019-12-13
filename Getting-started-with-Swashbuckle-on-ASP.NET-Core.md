At a minimum, you'll need the following to get started...

**Within the project file:**
```xml
  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.App" />
    <PackageReference Include="Swashbuckle.AspNetCore" Version="5.0.0-rc4" />
  </ItemGroup>
```

**Within Startup.cs:**

In _public void ConfigureServices(IServiceCollection services)_:

    services.AddSwaggerGen();

In _public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)_:

     app.UseSwaggerUi();
     app.UseSwaggerGen();
