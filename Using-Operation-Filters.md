**Work in Progress**

Operation filters in Swashbuckle.AspNetCore are very similar to how they're created in the previous version of Swashbuckle.

In order to create and use a filter, you first need to implement the `IOperationFilter` interface located `Swashbuckle.AspNetCore.SwaggerGen`. Below is an example of how you might make one.

```c#
using System.Collections.Generic;
using Swashbuckle.AspNetCore.Swagger;
using Swashbuckle.AspNetCore.SwaggerGen;

namespace My.Awesome.Api
{
    public class ApiKeyHeaderFilter : IOperationFilter
    {
        public void Apply(Operation operation, OperationFilterContext context)
        {
            if (operation.Parameters == null) operation.Parameters = new List<IParameter>();

            operation.Parameters.Add(new NonBodyParameter
            {
                In = "header",
                Name = "api-key",
                Required = true,
                Type = "string"
            });
        }
    }
}
```

_to be continued..._