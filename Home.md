Crud is a library that complements the Turner Mediator by providing default, configurable request handlers for commonly-used (CRUD) requests.

# Dependencies
Crud has the following dependencies:
- [Turner.Infrastructure.Mediator (1.0.19)](https://www.nuget.org/packages/Turner.Infrastructure.Mediator/1.0.19)
- [SimpleInjector (4.5.1)](https://www.nuget.org/packages/SimpleInjector/4.5.1)
- [AutoMapper (8.0.0)](https://www.nuget.org/packages/AutoMapper/8.0.0)

The following supplemental packages are also available:
- [Turner.Infrastructure.Crud.EntityFrameworkCore](https://www.nuget.org/packages/Turner.Infrastructure.Crud.EntityFrameworkCore/)
- [Turner.Infrastructure.Crud.FluentValidation](https://www.nuget.org/packages/Turner.Infrastructure.Crud.FluentValidation/)
- [Turner.Infrastructure.Crud.All](https://www.nuget.org/packages/Turner.Infrastructure.Crud.All/)

# Library Configuration

### Quick Start
1. Install the `Turner.Infrastructure.Crud.All` nuget package
2. Create a Crud initializer with the project's `SimpleInjector` container and any assemblies containing Crud requests, validators, or other Crud artifacts.  At very least, an interface to the [data context](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/data-context) must be configured.

``` C#
Crud.CreateInitializer(container, assemblies)
    .UseCommonInitialization()
    .Initialize();
```

> `UseCommonInitializer()` will configure an interface to an Entity Framework Core data context.

### Supplemental Packages
#### Turner.Infrastructure.Crud.EntityFrameworkCore
Adds the `UseEntityFramework()` configuration method to [Crud initializers](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/Initialization).<br />

This method will configure an interface to an Entity Framework Core [data context](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/data-context).

#### Turner.Infrastructure.Crud.FluentValidation
Adds the `UseFluentValidation()` configuration method to [Crud initializers](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/Initialization).<br />

This method will attach a default [validator](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/validation) (`IRequestValidator`) implementation to all Crud request handlers which will attempt to run a `FluentValidation` `IValidator` on request objects.<br />
These validators _will_ respect the Crud initialization's `ValidateAllRequests()` setting.<br />
See [the validation page](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/validation) for more information on request validation.

#### Turner.Infrastructure.Crud.All
Adds the `UseCommonInitialization()` configuration method to [Crud initializers](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/Initialization).<br />
This method is equivalent to calling `UseEntityFramework()` and `UseFluentValidation()` from the above packages.
