## CRUD Library Initialization
Initialization of the CRUD library is performed via a simple fluent builder.<br /><br />
An instance of `CrudInitializer` can be obtained by calling the `Crud.CreateInitializer` method:<br />

  `public static CrudInitializer CreateInitializer(Container container, [Assembly[] assemblies])`<br />
  * `container` is the project's SimpleInjector `Container` on which CRUD will register all of its components.  This container must be the same container that was used to configure the Turner Mediator.
  * `assemblies` is an optional array of assemblies from which CRUD should search for profiles and other CRUD artifacts.  It is _not_ necessary to add the CRUD assembly itself.

### CrudInitializer
The following methods can be called on a builder instance:
* `CrudInitializer WithAssemblies(params Assembly[] assemblies)` - Adds additional assemblies from which CRUD should search for profiles and other CRUD artifacts
* `CrudInitializer ValidateAllRequests(bool validate = true)` - Specifies whether or not _all_ requests should require validation.  The default value is `false`.  See [the validation page](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/validation) for more information on request validation.
* `CrudInitializer AddInitializer(ICrudInitializationTask task)` - Adds an additional initialization task that should be performed when `Initialize()` is called.
* `void Initialize()` - Performs all initialization tasks and applies all options that have been configured.

Here's an example of a configuration that will initialize CRUD using common options (it assumes that the Turner.Infrastructure.Crud.All library is being used):

```
Crud.CreateInitializer(container)
    .UseCommonInitialization()
    .WithAssemblies(typeof(MyProjectAssembly).Assembly)
    .Initialize();
```