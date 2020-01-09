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
```cs
    services.AddSwaggerGen(c =>
    {
        c.SwaggerDoc("v1", new OpenApiInfo { Title = "My API", Version = "v1" });
    });
```

In _public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)_:
```cs
    app.UseSwagger();
    app.UseSwaggerUI(c =>
    {
        c.SwaggerEndpoint("/swagger/v1/swagger.json", "My API V1");
    });
```